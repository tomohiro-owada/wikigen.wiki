# Architecture-and-Design

本ページでは、wikigen のシステム全体のアーキテクチャを解説する。三フェーズ処理モデル（リポジトリ取得・構造決定・並列ページ生成）、コアデータ構造（`Progress`、`WikiPage`、`WikiResult`、`RepoEntry`）、および全体を貫く設計パターンを扱う。実装は単一の Go ファイル `main.go` に集約されており、標準ライブラリのみを依存として構成されている。関連情報については [System Overview](System-Overview) および [Wiki Generation Pipeline](Wiki-Generation-Pipeline) を参照されたい。

## システム構成の概観

wikigen は単一バイナリの Go アプリケーションである。外部の AI エンジンとして Claude Code CLI を呼び出し、ソースコードの読み取りと Markdown ドキュメントの生成を委譲する。ツール本体が担う責務は、入力の受付・リポジトリの取得・Claude の起動・出力ファイルの検証・並列実行の調整に限定される。

```
┌─────────────────────────────────────────────┐
│                   wikigen                    │
│   (Go single binary — main.go のみ)          │
│                                              │
│  CLI Parsing → Task Build → generateWiki()  │
│                    ↓                         │
│            Claude Code CLI                   │
│         (外部プロセス, exec.Command)          │
│                    ↓                         │
│          Markdown ファイル出力                │
└─────────────────────────────────────────────┘
```

Sources: [main.go:1-17]()

## 三フェーズ処理モデル

`generateWiki` 関数（`main.go:474`）がプロジェクト単位の処理を担い、内部を三つの連続するフェーズで構成する。

```mermaid
flowchart TD
    A[generateWiki 呼び出し] --> B[フェーズ0: リポジトリ取得]
    B --> C{localDir 指定?}
    C -- Yes --> D[ローカルディレクトリを使用]
    C -- No --> E[git clone / git pull]
    D --> F[フェーズ1: 構造決定]
    E --> F
    F --> G[claudeCall - structurePrompt]
    G --> H[XML レスポンス受信]
    H --> I[parsePages で WikiPage 一覧生成]
    I --> J[Home.md & _Sidebar.md 書き込み]
    J --> K{dryRun?}
    K -- Yes --> L[完了 dry-run]
    K -- No --> M[フェーズ2: 並列ページ生成]
    M --> N[セマフォ制御 pageSem]
    N --> O[goroutine per page]
    O --> P[claudeCall - pagePrompt]
    P --> Q{ファイル検証 >100B}
    Q -- OK --> R[成功]
    Q -- NG --> S{3回未満?}
    S -- Yes --> P
    S -- No --> T[_errors.log に記録]
    R --> U[結果集計 WikiResult]
    T --> U
```

Sources: [main.go:474-636]()

### フェーズ 0 — リポジトリ取得

`-local` フラグが指定された場合はクローン処理をスキップし、指定されたローカルディレクトリを直接参照する。それ以外の場合は `gitClone` 関数（`main.go:147`）を呼び出す。すでに `.git` が存在する場合は `git pull --ff-only` で更新し、存在しない場合は `--depth=1 --single-branch` による浅いクローンを行う。

```go
// main.go:148-153
if _, err := os.Stat(filepath.Join(destDir, ".git")); err == nil {
    cmd := exec.Command("git", "-C", destDir, "pull", "--ff-only")
    cmd.Stdout = os.Stderr
    cmd.Stderr = os.Stderr
    return cmd.Run()
}
```

Sources: [main.go:147-171]()

### フェーズ 1 — 構造決定

`structurePrompt`（`main.go:183`）を使って Claude Code CLI を呼び出し、XML 形式のウィキ構造を取得する。受け取った XML は `cleanXMLResponse`（`main.go:380`）でサニタイズした後、`parsePages`（`main.go:399`）でページ一覧を抽出する。このフェーズは逐次実行であり、後続のページ生成前に `Home.md` および `_Sidebar.md` を即時書き込む。

### フェーズ 2 — 並列ページ生成

チャネルベースのセマフォ `pageSem`（`main.go:565`）と `sync.WaitGroup` によって並列度を制御しながら、ページごとに goroutine を起動する。各 goroutine は最大 3 回のリトライを行い、生成されたファイルが 100 バイト以上であることを確認する。失敗した場合は `appendError`（`main.go:462`）で `_errors.log` に記録する。

```go
// main.go:565-566
pageSem := make(chan struct{}, pageParallel)
var pageWg sync.WaitGroup
```

Sources: [main.go:563-615]()

## コアデータ構造

```mermaid
classDiagram
    class Progress {
        +sync.Mutex mu
        +int totalItems
        +int32 doneItems
        +map current
        +set(name, status)
        +done(name)
        +print()
    }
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
    WikiResult "1" --> "*" WikiPageResult : contains
```

### Progress

`Progress`（`main.go:21-26`）は並列処理中のリアルタイム進捗表示を管理する。`mu` (`sync.Mutex`) でマップへの排他アクセスを保証し、`doneItems` は `sync/atomic` パッケージによるアトミック操作で更新する。これにより、goroutine 間でのロック競合を最小化しつつ正確な完了数を維持する。

```go
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32
    current    map[string]string
}
```

`print` メソッドは ANSI エスケープシーケンス `\r\033[K` を用いて標準エラー出力の同一行を上書きし、処理中のページ名と進捗パーセントを表示する（`main.go:57`）。

Sources: [main.go:21-58]()

### WikiPage

`WikiPage`（`main.go:62-68`）は構造決定フェーズで生成される各ページのメタデータを保持する。`ID` は XML の `id` 属性から取得し、`Filename` は `titleToFilename` 関数（`main.go:451`）によってスペースや記号をハイフンへ変換した文字列となる。`Content` フィールドはページ生成後に書き込まれたファイルの内容を格納する。

Sources: [main.go:62-68]()

### RepoEntry

`RepoEntry`（`main.go:72-75`）はリポジトリ一覧の各行を表す。`Project` フィールドが空の場合はスタンドアロンウィキ、値が設定されている場合は複数リポジトリをまとめたグループウィキとして扱われる。`parseRepoList` 関数（`main.go:672`）が `repos.txt` の各行を解析してこの構造に変換する。

```go
type RepoEntry struct {
    Project string // group name (empty = standalone)
    Repo    string // owner/repo
}
```

Sources: [main.go:72-75, 672-688]()

### WikiResult / WikiPageResult

`WikiResult`（`main.go:96-105`）および `WikiPageResult`（`main.go:107-112`）は `-json` フラグ使用時に標準出力へ書き出される JSON 構造体である。`Status` フィールドは `"running"` → `"completed"` または `"error"` の遷移を取り、`WikiPageResult.Status` は `"pending"` → `"ok"` または `"failed"` の遷移を取る。

| フィールド | 型 | 説明 |
|---|---|---|
| `WikiResult.Project` | string | プロジェクト名 |
| `WikiResult.Repos` | []string | 対象リポジトリ一覧 |
| `WikiResult.OutputDir` | string | 出力ディレクトリの絶対パス |
| `WikiResult.TotalPages` | int | 計画ページ数 |
| `WikiResult.Failed` | int | 失敗ページ数 |
| `WikiResult.Duration` | string | 処理時間（例: `"1m23s"`） |
| `WikiResult.Status` | string | `running` / `completed` / `error` / `dry-run` |
| `WikiPageResult.Size` | int | ファイルサイズ（バイト） |
| `WikiPageResult.Status` | string | `pending` / `ok` / `failed` |

Sources: [main.go:96-112]()

## 並列実行モデル

wikigen は二層の並列実行構造を持つ。

```mermaid
flowchart TD
    A[main: tasks ループ] --> B[sem チャネル, 容量 = -p]
    B --> C[goroutine: generateWiki]
    C --> D[pageSem チャネル, 容量 = -pp]
    D --> E[goroutine: page 生成 #1]
    D --> F[goroutine: page 生成 #2]
    D --> G[goroutine: page 生成 #N]
    E --> H[claudeCall]
    F --> H
    G --> H
```

| 層 | 制御機構 | フラグ | デフォルト |
|---|---|---|---|
| プロジェクト（リポジトリ）レベル | `sem` チャネル + `sync.WaitGroup` | `-p` | 1 |
| ページレベル | `pageSem` チャネル + `sync.WaitGroup` | `-pp` | 3 |

セマフォはバッファ付きチャネルで実装されており、goroutine 開始前に `sem <- struct{}{}` で取得し、`defer func() { <-sem }()` で解放する（`main.go:1026-1029`）。

Sources: [main.go:1017-1049, 563-615]()

## Claude Code との統合

`claudeCall` 関数（`main.go:116-143`）は Claude Code CLI を子プロセスとして起動する。プロンプトは標準入力経由で渡し、出力は標準出力から取得する。

```go
// main.go:117-118
args := []string{"-p", "--output-format", "text", "--dangerously-skip-permissions"}
```

| 呼び出し用途 | システムプロンプト | ユーザープロンプト生成関数 |
|---|---|---|
| 構造決定 | `xmlSystemPrompt` (XML 出力指示) | `structurePrompt()` |
| ページ生成 | なし | `pagePrompt()` |

構造決定では `xmlSystemPrompt`（`main.go:175-181`）でマークダウンコードフェンスを出力しないよう指示し、`cleanXMLResponse`（`main.go:380-397`）でバックティックや `think` タグの残留物を除去する。

Sources: [main.go:116-143, 175-181, 380-397]()

## 入力検証と設計上のセキュリティ考慮

`validateRepo`（`main.go:81-92`）はリポジトリ名の形式を正規表現 `^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$` で検査し、パストラバーサル（`..`）およびシェルメタ文字（`;`, `&`, `|`, `` ` ``, `$` など）の混入を拒否する。詳細は [Input Validation & Security](Input-Validation-and-Security) を参照されたい。

```go
// main.go:79-92
var validRepoPattern = regexp.MustCompile(`^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$`)

func validateRepo(repo string) error {
    if !validRepoPattern.MatchString(repo) { ... }
    if strings.Contains(repo, "..") { ... }
    if strings.ContainsAny(repo, ";&|`$(){}[]!~") { ... }
    return nil
}
```

Sources: [main.go:79-92]()

## 設定と環境変数の解決順序

`main` 関数（`main.go:879`）の起動時に `loadEnvFile`（`main.go:717`）を最初に呼び出し、`.env` および `.env.local` を読み込む。各フラグのデフォルト値は `envOrDefault*` ヘルパー（`main.go:692-715`）を通じて環境変数から解決される。優先順位は次のとおりである。

```mermaid
flowchart TD
    A[コマンドラインフラグ] --> B{指定あり?}
    B -- Yes --> C[フラグ値を使用]
    B -- No --> D[環境変数]
    D --> E{設定あり?}
    E -- Yes --> F[環境変数値を使用]
    E -- No --> G[デフォルト値]
```

Sources: [main.go:692-737, 879-915]()

## エラー処理と retry 設計

各ページ生成の goroutine は最大 3 回のリトライを内包する（`main.go:583`）。全試行が失敗した場合、`appendError`（`main.go:462-470`）が `_errors.log` にタイムスタンプ付きのエラー行を追記し、プレースホルダーファイルを書き込む（`main.go:609`）。

フェーズ 2 完了後、各ファイルのサイズが 200 バイト未満の場合は `"failed"` と判定される（`main.go:621`）。

`-retry` フラグを指定して再実行すると `retryFailedPages`（`main.go:741`）が起動し、既存の出力ディレクトリを走査して「Content generation failed」を含むファイルまたは 200 バイト未満のファイルを検出し、`Home.md` から取得したページメタデータを使って再生成を試みる。

詳細は [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) を参照されたい。

Sources: [main.go:462-470, 583-610, 619-629, 741-875]()

## マルチリポジトリ対応の設計

`parseRepoList`（`main.go:672`）は `repos.txt` の各行を解析し、`project:owner/repo` 形式を検出した場合は同一プロジェクトグループとして `groups` マップへ蓄積する。`main` 関数でタスクリストを構築する際（`main.go:975-987`）、グループ内の複数リポジトリは一つの `generateWiki` 呼び出しにまとめられ、Claude Code CLI の `--add-dir` フラグで複数のクローン済みディレクトリを同時に参照させる。

```mermaid
sequenceDiagram
    participant M as main
    participant P as parseRepoList
    participant G as generateWiki
    participant C as Claude Code CLI

    M->>P: repos.txt 解析
    P-->>M: standalone[], groups{}
    M->>G: task{name, repos[repo1, repo2]}
    G->>C: --add-dir repo1_dir --add-dir repo2_dir
    C-->>G: 複数リポジトリを横断した XML 構造
    G-->>M: WikiResult
```

Sources: [main.go:672-688, 960-987, 116-143]()

## ファイル名変換

`titleToFilename`（`main.go:451-458`）はページタイトルを GitHub Wiki 互換のファイル名に変換する。スペース・スラッシュ・バックスラッシュ・コロン・全角括弧・中点・全角スペースをハイフンまたは空文字へ置換する。

```go
func titleToFilename(title string) string {
    replacer := strings.NewReplacer(
        " ", "-", "/", "-", "\\", "-", ":", "-", "*", "", "?", "",
        "\"", "", "<", "", ">", "", "|", "", "（", "-", "）", "",
        "・", "-", "　", "-",
    )
    return replacer.Replace(title)
}
```

Sources: [main.go:451-458]()

## モジュール構成

wikigen は Go 標準ライブラリのみで構成された依存なしのシングルファイルプログラムである。

| パッケージ | 用途 |
|---|---|
| `bytes` | コマンド出力のバッファリング |
| `encoding/json` | JSON 出力のエンコード |
| `flag` | CLI フラグ解析 |
| `os/exec` | Claude CLI / git の子プロセス起動 |
| `sync` | `Mutex`, `WaitGroup` による並列制御 |
| `sync/atomic` | 進捗カウンタのアトミック更新 |
| `regexp` | リポジトリ名の検証 |
| `strings` | XML 解析・テキスト処理 |
| `time` | タイムスタンプ・経過時間計測 |

Sources: [main.go:3-17](), [go.mod:1-3]()

## Related Pages

- [System Overview](System-Overview) — wikigen の目的と全体像
- [Wiki Generation Pipeline](Wiki-Generation-Pipeline) — 生成パイプラインの詳細
- [Parallel Processing](Parallel-Processing) — 並列処理モデルの詳細
- [Claude Code Integration](Claude-Code-Integration) — Claude Code との統合詳細
- [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) — エラー処理とリトライ戦略
- [JSON Output & Structured Results](JSON-Output-and-Structured-Results) — WikiResult 構造体と JSON 出力
- [Input Validation & Security](Input-Validation-and-Security) — 入力検証とセキュリティ
- [Multi-Repository Wikis](Multi-Repository-Wikis) — マルチリポジトリ対応
- [CLI Interface & Flags](CLI-Interface-and-Flags) — コマンドラインインターフェース仕様
- [Configuration & Environment](Configuration-and-Environment) — 環境変数と設定
