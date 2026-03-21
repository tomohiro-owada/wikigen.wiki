# Architecture-Design

wikigenのシステムアーキテクチャ全体を解説するページである。入力から出力までの処理パイプライン、構造決定フェーズとページ生成フェーズの二段階処理、Claude Codeの呼び出し方法、および主要なデータ構造について詳述する。本ページを理解することで、wikigenがどのようにリポジトリのソースコードを解析し、GitHub Wikiを生成するかの全体像を把握できる。

システムの概要については[System Overview](System-Overview)を、Claude Codeとの連携詳細については[Claude Code Integration](Claude-Code-Integration)を、二段階生成処理のプロンプト設計については[Wiki Generation Processing Flow](Wiki-Generation-Processing-Flow)を参照すること。

## システム概観

wikigenはGoで記述された単一ファイルのCLIツールである。外部ライブラリへの依存を持たず、Go標準ライブラリのみを使用して実装されている。アプリケーション全体が`main.go`（1113行）に収録されている。

Sources: [main.go:1-1113]()

### コンポーネント構成

```mermaid
flowchart TD
    CLI[CLIエントリーポイント\nmain関数]
    CONFIG[設定読み込み\n.env / CLIフラグ]
    VALIDATE[入力バリデーション\nvalidateRepo / validateLocalDir]
    PARSE[リポジトリリスト解析\nparseRepoList]
    TASK[タスク構築\ntask 配列]
    PROGRESS[進捗トラッカー\nProgress struct]
    GENWIKI[Wiki生成\ngenerateWiki]
    PHASE1[フェーズ1\n構造決定]
    PHASE2[フェーズ2\nページ生成]
    SUPPORT[補助ファイル生成\nHome.md / _Sidebar.md]
    OUTPUT[出力\nJSON / テキスト]

    CLI --> CONFIG
    CONFIG --> VALIDATE
    VALIDATE --> PARSE
    PARSE --> TASK
    TASK --> PROGRESS
    TASK --> GENWIKI
    GENWIKI --> PHASE1
    PHASE1 --> PHASE2
    PHASE2 --> SUPPORT
    SUPPORT --> OUTPUT
```

## 主要データ構造

### WikiPage

Wikiページ1件を表す構造体。フェーズ1でClaudeが決定した構造情報を保持し、フェーズ2でのコンテンツ生成に使用される。

```go
type WikiPage struct {
    ID          string
    Title       string
    Filename    string
    Description string
    Content     string
}
```

Sources: [main.go:62-68]()

### RepoEntry

リポジトリ1件のエントリを表す構造体。リモートリポジトリとローカルディレクトリの両方に対応する。

```go
type RepoEntry struct {
    Project  string
    Repo     string
    LocalDir string
}
```

Sources: [main.go:72-76]()

### WikiResult / WikiPageResult

生成処理の結果を格納する構造体。JSON出力モードや進捗表示に使用される。

```go
type WikiResult struct {
    Project    string
    Repos      []string
    OutputDir  string
    Pages      []WikiPageResult
    TotalPages int
    Failed     int
    Duration   string
    Status     string  // running|completed|error|dry-run
}

type WikiPageResult struct {
    Title    string
    Filename string
    Size     int
    Status   string  // ok|failed|pending
}
```

Sources: [main.go:117-133]()

### Progress

並行処理中のリアルタイム進捗状況を管理する構造体。アトミックカウンタとミューテックスを組み合わせて、スレッドセーフな進捗追跡を実現している。

```go
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32
    current    map[string]string
}
```

Sources: [main.go:21-26]()

### データ構造関係図

```mermaid
classDiagram
    class WikiPage {
        +string ID
        +string Title
        +string Filename
        +string Description
        +string Content
    }

    class RepoEntry {
        +string Project
        +string Repo
        +string LocalDir
    }

    class WikiResult {
        +string Project
        +[]string Repos
        +string OutputDir
        +[]WikiPageResult Pages
        +int TotalPages
        +int Failed
        +string Duration
        +string Status
    }

    class WikiPageResult {
        +string Title
        +string Filename
        +int Size
        +string Status
    }

    class Progress {
        -sync.Mutex mu
        -int totalItems
        -int32 doneItems
        -map current
    }

    WikiResult "1" --> "many" WikiPageResult
    WikiPage ..> WikiPageResult : 生成後に変換
```

## 処理パイプライン

### 全体フロー

```mermaid
flowchart TD
    INPUT_CLI[CLIフラグ / 引数]
    INPUT_ENV[.env ファイル]
    INPUT_FILE[repos.txt]

    LOAD_ENV[loadEnvFile\n設定読み込み]
    CHECK_CLAUDE[claude CLI\n存在確認]
    PARSE_LIST[parseRepoList\nリスト解析]
    BUILD_TASKS[タスク構築\nスタンドアロン / グループ]
    INIT_PROGRESS[Progress初期化]

    PARALLEL_LOOP[並行タスクループ\nセマフォ制御]
    GEN_WIKI[generateWiki\nWiki生成]

    PHASE1_CALL[claudeCall\n構造決定プロンプト]
    PARSE_XML[parsePages\nXMLパース]
    PHASE2_LOOP[ページ並行生成ループ]
    PAGE_CALL[claudeCall\nページ生成プロンプト]
    RETRY[リトライ処理\n最大3回]
    WRITE_SUPPORT[Home.md / _Sidebar.md\n生成]

    RESULT_JSON[JSON出力]
    RESULT_TEXT[テキストサマリー]

    INPUT_CLI --> LOAD_ENV
    INPUT_ENV --> LOAD_ENV
    INPUT_FILE --> PARSE_LIST
    LOAD_ENV --> CHECK_CLAUDE
    CHECK_CLAUDE --> PARSE_LIST
    PARSE_LIST --> BUILD_TASKS
    BUILD_TASKS --> INIT_PROGRESS
    INIT_PROGRESS --> PARALLEL_LOOP
    PARALLEL_LOOP --> GEN_WIKI
    GEN_WIKI --> PHASE1_CALL
    PHASE1_CALL --> PARSE_XML
    PARSE_XML --> PHASE2_LOOP
    PHASE2_LOOP --> PAGE_CALL
    PAGE_CALL --> RETRY
    RETRY --> WRITE_SUPPORT
    WRITE_SUPPORT --> RESULT_JSON
    WRITE_SUPPORT --> RESULT_TEXT
```

Sources: [main.go:916-1113]()

## 二段階生成アーキテクチャ

### フェーズ1: 構造決定

`generateWiki()`関数内でフェーズ1として実行される構造決定処理では、対象リポジトリのソースコードを解析し、生成すべきWikiページの一覧とその概要をXML形式で取得する。

Sources: [main.go:555-574]()

```mermaid
sequenceDiagram
    participant GW as generateWiki
    participant CC as claudeCall
    participant CL as Claude Code
    participant FS as ファイルシステム

    GW->>CC: structurePrompt + xmlSystemPrompt
    CC->>CL: claude -p --add-dir [repoDirs]
    CL->>FS: Read/Grep/Glob/Bash でコード解析
    FS-->>CL: ソースコード内容
    CL-->>CC: XML wiki_structure レスポンス
    CC-->>GW: XML文字列
    GW->>GW: cleanXMLResponse()
    GW->>GW: parsePages() → WikiPage[]
```

Claudeへのシステムプロンプトには、XMLフォーマットでの応答を強制する指示が含まれる。

```go
var xmlSystemPrompt = `You must respond with ONLY valid XML...
<wiki_structure>
  <title>...</title>
  <pages>
    <page id="...">
      <title>...</title>
      <filename>...</filename>
      ...
    </page>
  </pages>
</wiki_structure>`
```

Sources: [main.go:196-202]()

### フェーズ2: ページ生成

構造決定フェーズで得られたページ一覧をもとに、各ページのMarkdownコンテンツをClaudeが生成する。複数ページをセマフォによって制御しながら並行処理する。

Sources: [main.go:594-646]()

```mermaid
sequenceDiagram
    participant GW as generateWiki
    participant SEM as ページセマフォ
    participant CC as claudeCall
    participant CL as Claude Code
    participant FS as ファイルシステム

    loop 各WikiPage
        GW->>SEM: セマフォ取得
        SEM-->>GW: 許可
        GW->>CC: pagePrompt (ページ仕様 + 全ページリスト)
        CC->>CL: claude -p --add-dir [repoDirs]
        CL->>FS: ソースコードを Read
        CL->>FS: [Filename].md を Write
        FS-->>CL: 書き込み完了
        CC-->>GW: 出力テキスト
        GW->>FS: ファイルサイズ検証 (>100 bytes)
        alt 失敗の場合
            GW->>CC: リトライ (最大3回)
        end
        GW->>SEM: セマフォ解放
    end
```

### ドライランモード

`-dry-run`フラグが指定された場合、フェーズ1（構造決定）のみを実行し、フェーズ2（ページ生成）は行わない。生成予定ページ数と構造のみを確認できる。

Sources: [main.go:587-592]()

## Claude Code呼び出し機構

### `claudeCall()`関数

Claude CLIを`exec.Command`で起動するコア関数。標準入力にプロンプトを渡し、標準出力から生成結果を取得する。

```go
func claudeCall(claudePath, model string, repoDirs []string,
                systemPrompt, prompt, workDir string) (string, error) {
    args := []string{"-p", "--output-format", "text",
                     "--dangerously-skip-permissions"}

    if model != "" {
        args = append(args, "--model", model)
    }

    for _, dir := range repoDirs {
        args = append(args, "--add-dir", dir)
    }

    if systemPrompt != "" {
        args = append(args, "--system-prompt", systemPrompt)
    }

    cmd := exec.Command(claudePath, args...)
    cmd.Stdin = strings.NewReader(prompt)
    // stdout/stderrキャプチャ、実行、出力返却
}
```

Sources: [main.go:137-164]()

### 使用CLIフラグ一覧

| フラグ | 用途 |
|--------|------|
| `-p` | プリントモード（ツール使用可能） |
| `--output-format text` | プレーンテキスト出力 |
| `--dangerously-skip-permissions` | ファイル操作許可 |
| `--add-dir <path>` | リポジトリディレクトリをコンテキストに追加 |
| `--model <name>` | 使用するClaudeモデルの指定 |
| `--system-prompt <text>` | システムプロンプトの指定 |

### Claudeが使用するツール

フェーズ1およびフェーズ2において、Claude Codeは以下のネイティブツールを使用してリポジトリを解析し、Markdownファイルを生成する。

```mermaid
flowchart TD
    CLAUDE[Claude Code プロセス]
    READ[Read ツール\nファイル読み込み]
    GREP[Grep ツール\n内容検索]
    GLOB[Glob ツール\nファイル探索]
    BASH[Bash ツール\nシェル実行]
    WRITE[Write ツール\nファイル書き込み]

    CLAUDE --> READ
    CLAUDE --> GREP
    CLAUDE --> GLOB
    CLAUDE --> BASH
    CLAUDE --> WRITE
```

詳細については[Claude Code Integration](Claude-Code-Integration)を参照すること。

## 並行処理アーキテクチャ

wikigenは二層のセマフォ構造で並行処理を制御する。

### プロジェクトレベル並行処理

```go
sem := make(chan struct{}, parallel)  // -p フラグ値

for _, t := range tasks {
    wg.Add(1)
    sem <- struct{}{}
    go func(t task) {
        defer wg.Done()
        defer func() { <-sem }()
        generateWiki(...)
    }(t)
}
wg.Wait()
```

Sources: [main.go:1063-1095]()

### ページレベル並行処理

```go
pageSem := make(chan struct{}, pageParallel)  // -pp フラグ値
var pageWg sync.WaitGroup

for i := range allPages {
    pageWg.Add(1)
    pageSem <- struct{}{}
    go func(idx int) {
        defer pageWg.Done()
        defer func() { <-pageSem }()
        claudeCall(...)
    }(i)
}
pageWg.Wait()
```

Sources: [main.go:595-646]()

### 並行処理構造図

```mermaid
flowchart TD
    MAIN[main 関数]
    SEM_P[プロジェクトセマフォ\nデフォルト: 1]
    GW1[generateWiki\nプロジェクトA]
    GW2[generateWiki\nプロジェクトB]
    SEM_PP1[ページセマフォ\nデフォルト: 3]
    SEM_PP2[ページセマフォ\nデフォルト: 3]
    P1[ページ生成\ngoroutine 1]
    P2[ページ生成\ngoroutine 2]
    P3[ページ生成\ngoroutine 3]
    P4[ページ生成\ngoroutine 1]
    P5[ページ生成\ngoroutine 2]

    MAIN --> SEM_P
    SEM_P --> GW1
    SEM_P --> GW2
    GW1 --> SEM_PP1
    GW2 --> SEM_PP2
    SEM_PP1 --> P1
    SEM_PP1 --> P2
    SEM_PP1 --> P3
    SEM_PP2 --> P4
    SEM_PP2 --> P5
```

並行処理の詳細については[Parallel Processing & Performance](Parallel-Processing-Performance)を参照すること。

## エラーハンドリングアーキテクチャ

### バリデーション層

```go
validRepoPattern := regexp.MustCompile(`^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$`)
```

`validateRepo()`はリポジトリ形式の正規表現チェック、パストラバーサル検出（`..`）、シェルインジェクション文字のブロック（`;&|`$(){}[]!~`）を行う。

Sources: [main.go:79-113]()

### ページ生成エラー処理

```mermaid
flowchart TD
    CALL[claudeCall 実行]
    ERR{エラー?}
    LOG_ERR[appendError\n_errors.logに追記]
    RETRY{リトライ回数\n< 3?}
    VALIDATE[ファイルサイズ検証\n> 100 bytes?}
    SUCCESS[status = ok]
    PLACEHOLDER[プレースホルダー書き込み\nstatus = failed]

    CALL --> ERR
    ERR -- はい --> LOG_ERR
    LOG_ERR --> RETRY
    RETRY -- はい --> CALL
    RETRY -- いいえ --> PLACEHOLDER
    ERR -- いいえ --> VALIDATE
    VALIDATE -- OK --> SUCCESS
    VALIDATE -- NG --> LOG_ERR
```

Sources: [main.go:623-641]()

### エラーログ

```go
func appendError(dir, msg string) {
    errFile := filepath.Join(dir, "_errors.log")
    f, _ := os.OpenFile(errFile, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
    defer f.Close()
    fmt.Fprintf(f, "[%s] %s\n", time.Now().Format("15:04:05"), msg)
}
```

Sources: [main.go:483-491]()

エラーハンドリングとリトライ機構の詳細については[Error Handling & Retry Mechanism](Error-Handling-Retry-Mechanism)を参照すること。

## 主要関数一覧

| 関数名 | 行番号 | 役割 |
|--------|--------|------|
| `main()` | 916–1113 | CLIエントリーポイント、設定・タスク管理 |
| `generateWiki()` | 495–667 | 1プロジェクト分のWiki生成オーケストレーション |
| `claudeCall()` | 137–164 | Claude CLI実行ブリッジ |
| `parseRepoList()` | 699–725 | リポジトリリスト文字列の解析 |
| `structurePrompt()` | （プロンプト構築） | フェーズ1用プロンプト生成 |
| `pagePrompt()` | （プロンプト構築） | フェーズ2用プロンプト生成 |
| `parsePages()` | 401–479 | XMLレスポンスから`WikiPage`配列を生成 |
| `cleanXMLResponse()` | （XMLヘルパー） | Markdownフェンス除去 |
| `appendError()` | 483–491 | `_errors.log`へのエラー追記 |
| `retryFailedPages()` | 778–912 | 失敗ページの再生成 |
| `loadEnvFile()` | 729–774 | `.env`ファイルの読み込み |
| `validateRepo()` | 79–113 | リモートリポジトリの入力検証 |
| `validateLocalDir()` | （バリデーション） | ローカルディレクトリの検証 |
| `gitClone()` | 168–192 | リポジトリのクローン / pull |

Sources: [main.go:495-912]()

## 補助ファイル生成

フェーズ2完了後、`generateWiki()`はGitHub Wiki互換のナビゲーションファイルを生成する。

```mermaid
flowchart TD
    PHASE2_DONE[フェーズ2完了]
    HOME[Home.md\nプロジェクト概要 + ページ一覧]
    SIDEBAR[_Sidebar.md\nナビゲーションメニュー]
    ERRORS[_errors.log\n失敗があった場合のみ]

    PHASE2_DONE --> HOME
    PHASE2_DONE --> SIDEBAR
    PHASE2_DONE --> ERRORS
```

Sources: [main.go:669-696]()

出力ファイル構造の詳細については[Output Format & Wiki Structure](Output-Format-Wiki-Structure)を参照すること。

## 設定と入力処理

### 設定優先順位

CLIフラグは環境変数・`.env`ファイルよりも優先される。

```mermaid
flowchart TD
    ENV_FILE[.env ファイル]
    ENV_VAR[環境変数]
    CLI_FLAG[CLIフラグ]
    FINAL[最終設定値]

    ENV_FILE --> FINAL
    ENV_VAR --> FINAL
    CLI_FLAG --> FINAL

    CLI_FLAG -. 最優先 .-> FINAL
```

Sources: [main.go:917-969]()

### リポジトリ入力形式

| 形式 | 例 | 説明 |
|------|-----|------|
| リモートリポジトリ | `owner/repo` | GitHubリポジトリ |
| ローカルディレクトリ | `/path/to/dir` | 絶対パス |
| ローカルディレクトリ | `./path/to/dir` | 相対パス |
| グループ化（リモート） | `project:owner/repo` | 複数リポジトリをまとめる |
| グループ化（ローカル） | `project:/path/to/dir` | ローカルディレクトリのグループ |

入力形式の詳細については[Input Formats & Repository Configuration](Input-Formats-Repository-Configuration)を参照すること。

## Related Pages

- [System Overview](System-Overview) — プロジェクトの目的とwikigenの概要
- [Claude Code Integration](Claude-Code-Integration) — Claude Codeの呼び出し方法とツール連携の詳細
- [Wiki Generation Processing Flow](Wiki-Generation-Processing-Flow) — 二段階生成処理のプロンプト設計とXMLパース
- [Parallel Processing & Performance](Parallel-Processing-Performance) — 並行処理設定とパフォーマンスチューニング
- [Error Handling & Retry Mechanism](Error-Handling-Retry-Mechanism) — エラーハンドリングとリトライ機構の詳細
- [Output Format & Wiki Structure](Output-Format-Wiki-Structure) — 出力ディレクトリ構造とファイル形式
- [Input Formats & Repository Configuration](Input-Formats-Repository-Configuration) — リポジトリ入力形式とrepos.txtの構文
- [Configuration & Environment](Configuration-Environment) — 環境変数とCLIフラグの設定方法
- [Progress Tracking & Output Modes](Progress-Tracking-Output-Modes) — 進捗表示とJSON出力モード
