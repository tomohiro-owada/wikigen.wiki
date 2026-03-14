# Architecture-and-Design

本ページでは、wikigenのシステムアーキテクチャを詳細に解説する。Wikiページ生成パイプラインの全体像、主要なデータフロー、コンポーネント間の関係性、および採用されている設計パターンを説明する。wikigenは単一のGoソースファイル（`main.go`）から構成されるシンプルなモノリシックアーキテクチャを採用しており、リポジトリのクローン、構造決定、ページ生成の各フェーズが順序立てて実行される。システムの全体像については [System Overview](System-Overview) を参照されたい。

wikigenは外部依存ライブラリを一切持たず、Go標準ライブラリのみを使用している。LLM処理はすべて `claude` CLIプロセスの外部呼び出しを通じて行われ、並列処理はGoネイティブの `sync.WaitGroup` とチャネルセマフォによって制御される。この設計により、デプロイが容易な単一バイナリが実現されている。

---

## 全体アーキテクチャ

### コンポーネント構成

wikigenは次の主要コンポーネントから構成される。

```mermaid
flowchart TD
    CLI["CLIエントリポイント\nmain()"]
    ENV["環境設定\nloadEnvFile()"]
    PARSE["リポジトリ一覧解析\nparseRepoList()"]
    SEMR["プロジェクト並列制御\nセマフォ (chan struct{})"]
    GW["Wikiジェネレータ\ngenerateWiki()"]
    CLONE["Gitクローン\ngitClone()"]
    STRUCT["構造決定\nclaudeCall(structurePrompt)"]
    XMLP["XML解析\nparsePages()"]
    HOME["Home/Sidebar生成\nwriteHomeAndSidebar()"]
    SEMP["ページ並列制御\nセマフォ (chan struct{})"]
    PAGEGEN["ページ生成\nclaudeCall(pagePrompt)"]
    RETRY["リトライ処理\nretryFailedPages()"]
    JSON["JSON出力\njson.NewEncoder"]
    PROG["進捗表示\nProgress.print()"]

    CLI --> ENV
    CLI --> PARSE
    PARSE --> SEMR
    SEMR --> GW
    GW --> CLONE
    GW --> STRUCT
    STRUCT --> XMLP
    XMLP --> HOME
    XMLP --> SEMP
    SEMP --> PAGEGEN
    PAGEGEN --> RETRY
    GW --> PROG
    CLI --> JSON
    CLI --> RETRY
```

Sources: [main.go:474-636]()

### モジュール構成

wikigenはGoモジュール `wikigen` として定義されており、外部パッケージへの依存はない。

```
main.go         // すべてのロジックを含む単一ソースファイル
go.mod          // モジュール定義 (go 1.25.7)
repos.txt       // バッチ処理用リポジトリ一覧（オプション）
.env / .env.local // 環境変数設定ファイル（オプション）
```

Sources: [go.mod:1-3](), [main.go:1-17]()

---

## データ構造

wikigenで使用される主要なデータ構造を以下に示す。

### クラス図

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
        +set(name, status)
        +done(name)
        +print()
    }

    WikiResult "1" --> "*" WikiPageResult : contains
    WikiPage --> WikiPageResult : maps to
```

### 各構造体の役割

| 構造体 | 役割 | 定義箇所 |
|--------|------|----------|
| `WikiPage` | 個別Wikiページのメタデータと内容を保持 | main.go:62-68 |
| `RepoEntry` | リポジトリエントリ（グループ名と所有者/リポジトリ名） | main.go:72-75 |
| `WikiResult` | プロジェクト単位の生成結果（JSON出力に使用） | main.go:96-105 |
| `WikiPageResult` | 個別ページの生成結果（サイズ・ステータス） | main.go:107-112 |
| `Progress` | リアルタイム進捗表示（スレッドセーフ） | main.go:21-26 |

Sources: [main.go:21-112]()

---

## Wikiジェネレーションパイプライン

`generateWiki()` 関数がWiki生成の中核処理を担う。以下のシーケンス図に全体のフローを示す。

```mermaid
sequenceDiagram
    participant Main as main()
    participant GW as generateWiki()
    participant Git as gitClone()
    participant Claude as claude CLI
    participant XML as parsePages()
    participant FS as ファイルシステム

    Main->>GW: generateWiki(repos, ...)
    GW->>GW: validateRepo() 入力検証
    GW->>Git: gitClone(repoURL, token, destDir)
    Git-->>GW: repoDirs (クローン先パス)
    GW->>FS: os.MkdirAll(wikiDir)
    GW->>Claude: claudeCall(structurePrompt)
    Claude-->>GW: XML形式の構造データ
    GW->>XML: parsePages(xmlContent)
    XML-->>GW: []WikiPage
    GW->>FS: writeHomeAndSidebar()
    loop 並列ページ生成
        GW->>Claude: claudeCall(pagePrompt)
        Claude->>FS: Write(page.md)
        FS-->>GW: ファイル確認
    end
    GW-->>Main: *WikiResult
```

Sources: [main.go:474-636]()

### Step 0: リポジトリ取得

リポジトリのソースコードを取得するフェーズ。`-local` フラグが指定されている場合はクローンをスキップし、ローカルディレクトリを直接使用する。

```go
// main.go:488-515
var repoDirs []string
if localDir != "" {
    absLocal, _ := filepath.Abs(localDir)
    repoDirs = append(repoDirs, absLocal)
} else {
    for _, repo := range repos {
        repoURL := fmt.Sprintf("https://github.com/%s", repo)
        repoDir, _ := filepath.Abs(filepath.Join(cloneDir, fmt.Sprintf("%s_%s", owner, repoName)))
        if err := gitClone(repoURL, token, repoDir); err != nil { ... }
        repoDirs = append(repoDirs, repoDir)
    }
}
```

`gitClone()` 関数は既存クローンが存在する場合は `git pull --ff-only` を実行し、存在しない場合は `--depth=1 --single-branch` でシャロークローンを行う。認証方式はGitHub PATが設定されている場合はHTTPS、未設定の場合はSSHが使用される。

Sources: [main.go:147-171](), [main.go:488-515]()

### Step 1: 構造決定フェーズ

Claude CLIに対して `structurePrompt()` で生成したXML形式のプロンプトを送信し、Wikiの全体構造を決定する。

```go
// main.go:524-533
structureContent, err := claudeCall(claudePath, model, repoDirs, xmlSystemPrompt,
    structurePrompt(projectName, repos, language), wikiDir)
structureContent = cleanXMLResponse(structureContent)
pages := parsePages(structureContent)
```

Claude CLIは `--add-dir` フラグによってリポジトリディレクトリへのアクセス権を与えられており、`Read`、`Grep`、`Glob`、`Bash` ツールを使用してソースコードを直接解析する。

Claudeが返すXML形式のレスポンスは `cleanXMLResponse()` でマークダウンコードフェンスなどの余分な装飾を除去した後、`parsePages()` でパースされる。

Sources: [main.go:174-272](), [main.go:380-434]()

### Step 2: ページ生成フェーズ（並列実行）

構造決定後、各Wikiページを並列に生成する。並列度はチャネルセマフォ（`pageSem`）によって制御される。

```go
// main.go:563-614
pageSem := make(chan struct{}, pageParallel)
var pageWg sync.WaitGroup

for i := range allPages {
    pageWg.Add(1)
    pageSem <- struct{}{}
    go func(idx int) {
        defer pageWg.Done()
        defer func() { <-pageSem }()
        // ページ生成処理 (最大3回リトライ)
        for attempt := 1; attempt <= maxRetries; attempt++ {
            _, err := claudeCall(claudePath, model, repoDirs, "",
                pagePrompt(*page, allPages, projectName, repos, language), wikiDir)
            written, readErr := os.ReadFile(filename)
            if readErr == nil && len(written) > 100 {
                success = true; break
            }
        }
    }(i)
}
pageWg.Wait()
```

Sources: [main.go:563-615]()

---

## Claude CLIとの統合

### `claudeCall()` 関数

すべてのLLM呼び出しは `claudeCall()` 関数を通じて行われる。

```go
// main.go:116-143
func claudeCall(claudePath, model string, repoDirs []string, systemPrompt, prompt, workDir string) (string, error) {
    args := []string{"-p", "--output-format", "text", "--dangerously-skip-permissions"}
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
    ...
}
```

| パラメータ | 用途 |
|-----------|------|
| `-p` | 非対話モード（プロンプトをstdinから読み込み） |
| `--output-format text` | テキスト形式で出力 |
| `--dangerously-skip-permissions` | ファイルアクセス権限チェックをスキップ |
| `--add-dir` | リポジトリディレクトリをアクセス可能なパスとして追加 |
| `--system-prompt` | システムプロンプトの指定 |
| `--model` | モデルの選択（省略可） |

Sources: [main.go:116-143]()

### 2段階プロンプト設計

wikigenは2種類のプロンプトを使用する。

```mermaid
flowchart TD
    SP["structurePrompt()\n構造決定プロンプト"]
    PP["pagePrompt()\nページ生成プロンプト"]
    SYS["xmlSystemPrompt\nXML出力専用\nシステムプロンプト"]
    OUT1["XML形式の\nWiki構造定義"]
    OUT2["Markdownページ\nコンテンツ"]

    SYS --> SP
    SP --> OUT1
    PP --> OUT2
```

**structurePrompt**: リポジトリを解析させ、必要なページ一覧をXML形式で返させる。`xmlSystemPrompt` を組み合わせることで、余分なMarkdownフェンスなしの純粋なXMLを返すよう強制する。

**pagePrompt**: 個々のページの内容を生成させる。他のWikiページへのクロスリンク情報、出力言語、執筆スタイルガイドを含む。

Sources: [main.go:174-362]()

---

## XML解析パイプライン

構造決定フェーズで返されたXMLを解析するパイプラインを以下に示す。

```mermaid
flowchart TD
    RAW["Claude CLIの\n生出力 (string)"]
    CLEAN["cleanXMLResponse()\nコードフェンス除去\n/think タグ除去"]
    PARSE["parsePages()\n<page> タグを順次解析"]
    EXTRACT["extractTag()\n各タグの値抽出"]
    FN["titleToFilename()\nファイル名変換"]
    PAGES["[]WikiPage\n解析結果"]

    RAW --> CLEAN
    CLEAN --> PARSE
    PARSE --> EXTRACT
    EXTRACT --> FN
    FN --> PAGES
```

`parsePages()` は正規表現ではなく文字列操作による軽量パーサーで実装されており、`<page id="...">` タグを逐次的にスキャンする。

```go
// main.go:399-434
func parsePages(xml string) []WikiPage {
    var pages []WikiPage
    remaining := xml
    for {
        pageStart := strings.Index(remaining, "<page id=\"")
        if pageStart == -1 { break }
        // id, title, filename, description を抽出
        pages = append(pages, WikiPage{ID: id, Title: title, Filename: filename, Description: desc})
        remaining = remaining[pageEnd+7:]
    }
    return pages
}
```

`titleToFilename()` はページタイトルをGitHub Wiki互換のファイル名に変換する。スペース・スラッシュ・全角括弧・中黒などはハイフンに変換される。

Sources: [main.go:380-458]()

---

## 並列処理アーキテクチャ

wikigenは2段階の並列処理を実装している。

```mermaid
flowchart TD
    TASKS["タスク一覧\n[]task"]
    PSEM["プロジェクト並列\nsem = make(chan struct{}, parallel)"]
    G1["goroutine: project A\ngenerateWiki()"]
    G2["goroutine: project B\ngenerateWiki()"]
    PGSEM_A["ページ並列 (A)\npageSem = make(chan struct{}, pageParallel)"]
    PGSEM_B["ページ並列 (B)\npageSem = make(chan struct{}, pageParallel)"]
    P1["page 1"]
    P2["page 2"]
    P3["page 3"]
    P4["page 1"]
    P5["page 2"]

    TASKS --> PSEM
    PSEM --> G1
    PSEM --> G2
    G1 --> PGSEM_A
    G2 --> PGSEM_B
    PGSEM_A --> P1
    PGSEM_A --> P2
    PGSEM_A --> P3
    PGSEM_B --> P4
    PGSEM_B --> P5
```

| 制御パラメータ | フラグ | 環境変数 | デフォルト値 | 対象 |
|--------------|--------|----------|------------|------|
| `parallel` | `-p` | `WIKI_PARALLEL` | 1 | 同時処理プロジェクト数 |
| `pageParallel` | `-pp` | `WIKI_PAGE_PARALLEL` | 3 | プロジェクトあたりの同時ページ数 |

セマフォはGoチャネルで実装されており、`sem <- struct{}{}` で取得し、`defer func() { <-sem }()` で解放する。これにより最大並列数を超えたgoroutineは `send` でブロックされる。

Sources: [main.go:1006-1035](), [main.go:563-615]()

---

## 進捗表示の設計

`Progress` 構造体はスレッドセーフなリアルタイム進捗表示を提供する。

```go
// main.go:21-58
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32
    current    map[string]string
}
```

- `doneItems` は `sync/atomic` で管理され、ロックなしで読み書きが可能
- `current` マップはプロジェクト名をキーとして現在の処理状態を保持
- `print()` はANSIエスケープシーケンス `\r\033[K` で同一行を上書き更新する

```go
// main.go:57
fmt.Fprintf(os.Stderr, "\r\033[K[%d/%d %d%%] %s", done, p.totalItems, pct, strings.Join(parts, " | "))
```

Sources: [main.go:21-58]()

---

## リポジトリ一覧の解析

`parseRepoList()` は `repos.txt` から2種類の形式を解析する。

```go
// main.go:672-688
func parseRepoList(lines []string) (standalone []RepoEntry, groups map[string][]string) {
    groups = make(map[string][]string)
    for _, line := range lines {
        if before, after, ok := strings.Cut(line, ":"); ok && !strings.Contains(before, "/") {
            // project:owner/repo 形式 → グループWiki
            groups[before] = append(groups[before], after)
        } else {
            // owner/repo 形式 → スタンドアロンWiki
            standalone = append(standalone, RepoEntry{Repo: line})
        }
    }
    return
}
```

| 入力形式 | 意味 | 出力 |
|---------|------|------|
| `owner/repo` | スタンドアロンWiki | `standalone` スライス |
| `project:owner/repo` | グループWiki | `groups` マップ |

Sources: [main.go:672-688]()

---

## エラーハンドリングと入力検証

### 入力バリデーション

リポジトリ名は正規表現 `^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$` による検証を受ける。パストラバーサル（`..`）やシェルインジェクション（`;`, `&`, `|` 等）を含む入力は拒否される。

```go
// main.go:79-92
var validRepoPattern = regexp.MustCompile(`^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$`)

func validateRepo(repo string) error {
    if !validRepoPattern.MatchString(repo) { return fmt.Errorf(...) }
    if strings.Contains(repo, "..") { return fmt.Errorf(...) }
    if strings.ContainsAny(repo, ";&|`$(){}[]!~") { return fmt.Errorf(...) }
    return nil
}
```

### ページ生成のリトライ

各ページは最大3回まで生成を試みる。成功条件はファイルが存在し、かつ100バイト以上の内容を持つことである。失敗したページは `_errors.log` に記録され、フォールバックコンテンツが書き込まれる。

```mermaid
flowchart TD
    START["ページ生成開始"]
    CALL["claudeCall(pagePrompt)"]
    CHECK["ファイル確認\n>100 bytes?"]
    SUCCESS["成功"]
    RETRY{"リトライ\n< 3回?"}
    FAIL["_errors.log に記録\nフォールバックコンテンツ書込み"]

    START --> CALL
    CALL --> CHECK
    CHECK -->|"Yes"| SUCCESS
    CHECK -->|"No"| RETRY
    RETRY -->|"Yes"| CALL
    RETRY -->|"No"| FAIL
```

Sources: [main.go:580-612](), [main.go:462-470]()

---

## 設定と環境変数の解決順序

設定値の優先順位は「CLIフラグ > 環境変数 > .envファイル > デフォルト値」の順となる。

```mermaid
flowchart TD
    CLI2["CLIフラグ\n(最高優先度)"]
    ENV2["環境変数\n($WIKI_PARALLEL 等)"]
    DOT[".env / .env.local\n(loadEnvFile)"]
    DEF["デフォルト値\n(コード内定数)"]

    CLI2 --> ENV2 --> DOT --> DEF
```

`loadEnvFile()` は `.env` および `.env.local` を読み込み、既存の環境変数を上書きしない（`os.Getenv(k) == ""` の場合のみ設定）。

Sources: [main.go:717-737](), [main.go:882-915]()

---

## 出力ファイル構造

生成されるファイルの構造を以下に示す。

```
wiki-output/
└── {projectName}/
    ├── Home.md           # トップページ（全ページ一覧）
    ├── _Sidebar.md       # サイドバーナビゲーション
    ├── {Page-Title}.md   # 個別Wikiページ
    └── _errors.log       # エラーログ（失敗時のみ）
```

`writeHomeAndSidebar()` は構造決定フェーズ完了直後（ページ生成開始前）に呼び出され、Home.mdと_Sidebar.mdを即座に書き込む。

Sources: [main.go:638-665]()

---

## メインエントリポイントのフロー

```mermaid
flowchart TD
    START["main() 開始"]
    LOAD["loadEnvFile()"]
    FLAGS["flag.Parse()"]
    CHECK_CLAUDE["claude CLI\n存在確認"]
    RETRY_MODE{"-retry フラグ?"}
    RETRY_FN["retryFailedPages()"]
    PARSE_REPOS["parseRepoList()"]
    BUILD_TASKS["タスク一覧構築"]
    PARALLEL["並列実行\n(WaitGroup + semaphore)"]
    GEN["generateWiki() ×N"]
    JSON_OUT{"-json フラグ?"}
    JSON_WRITE["JSON出力\n(stdout)"]
    STDERR_OUT["完了サマリ\n(stderr)"]

    START --> LOAD
    LOAD --> FLAGS
    FLAGS --> CHECK_CLAUDE
    CHECK_CLAUDE --> RETRY_MODE
    RETRY_MODE -->|"Yes"| RETRY_FN
    RETRY_MODE -->|"No"| PARSE_REPOS
    PARSE_REPOS --> BUILD_TASKS
    BUILD_TASKS --> PARALLEL
    PARALLEL --> GEN
    GEN --> JSON_OUT
    JSON_OUT -->|"Yes"| JSON_WRITE
    JSON_OUT -->|"No"| STDERR_OUT
```

Sources: [main.go:879-1055]()

---

## 関連ページ

- [System Overview](System-Overview) — システム全体の概要とプロジェクトの目的
- [Wiki Generation Pipeline and Claude Integration](Wiki-Generation-Pipeline) — ClaudeとのプロンプトベースWiki生成パイプラインの詳細
- [Repository Analysis Process](Repository-Analysis-Process) — リポジトリのクローンと解析プロセスの詳細
- [Parallelism and Performance](Parallelism-and-Performance) — 並列処理アーキテクチャの詳細
- [Multi-Repository and Grouped Wiki Support](Multi-Repository-Support) — マルチリポジトリ対応の詳細
- [Error Handling and Recovery](Error-Handling-and-Recovery) — エラー処理とリトライ機構の詳細
- [Authentication and Security](Authentication-and-Security) — 認証とセキュリティ設計の詳細
- [Configuration and Environment Variables](Configuration-Guide) — 設定オプションの完全リファレンス
- [Output Format and File Structure](Output-Format-and-Structure) — 出力ファイル形式の詳細
- [JSON Output and Integration](JSON-Output-and-Integration) — JSON出力モードとCI/CD連携
