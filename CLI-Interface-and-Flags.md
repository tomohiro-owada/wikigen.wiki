# CLI-Interface-and-Flags

wikigen のコマンドラインインターフェース（CLI）は、単一リポジトリから複数リポジトリのバッチ処理まで、多様な使用シナリオに対応した豊富なフラグセットを提供する。本ページでは、全フラグの仕様、環境変数との対応関係、デフォルト値、および代表的な使用例を体系的に解説する。設定システムの詳細については [Configuration & Environment](Configuration-and-Environment) を、並列処理パラメータの内部動作については [Parallel Processing](Parallel-Processing) を参照されたい。

## 基本的な使用方法

```
wikigen [flags] [owner/repo ...]
```

リポジトリは位置引数、`-r` フラグ、または `-f` フラグで指定するファイルから読み込む。いずれも組み合わせて使用できる。

Sources: [main.go:917-923]()

## フラグ一覧

### 全フラグの参照表

| フラグ | 型 | デフォルト値 | 環境変数 | 説明 |
|--------|----|-------------|---------|------|
| `-retry` | bool | `false` | — | 失敗ページのみ再生成 |
| `-dry-run` | bool | `false` | — | 構造決定のみ実行（ページ生成なし） |
| `-json` | bool | `false` | — | 結果をJSONでstdoutに出力 |
| `-local` | string | `""` | — | ローカルディレクトリを使用（クローンをスキップ） |
| `-f` | string | `""` | — | リポジトリリストファイルのパス |
| `-r` | string | `""` | — | カンマ区切りリポジトリリスト |
| `-token` | string | `$GITHUB_TOKEN` | `GITHUB_TOKEN` | GitHub PAT（空=SSH認証） |
| `-model` | string | `$CLAUDE_MODEL` or `""` | `CLAUDE_MODEL` | Claudeモデル名 |
| `-lang` | string | `$WIKI_LANGUAGE` or `"ja"` | `WIKI_LANGUAGE` | 出力言語コード |
| `-o` | string | `$WIKI_OUTPUT_DIR` or `"./wiki-output"` | `WIKI_OUTPUT_DIR` | 出力ディレクトリ |
| `-clone-dir` | string | `$WIKI_CLONE_DIR` or `"./.repos"` | `WIKI_CLONE_DIR` | クローンディレクトリ |
| `-claude` | string | `"claude"` | — | claude バイナリのパス |
| `-p` | int | `$WIKI_PARALLEL` or `1` | `WIKI_PARALLEL` | 並列プロジェクト数 |
| `-pp` | int | `$WIKI_PAGE_PARALLEL` or `3` | `WIKI_PAGE_PARALLEL` | プロジェクトあたりの並列ページ数 |
| `-log` | string | `""` | — | ログファイルパス（デフォルト: stderr） |

Sources: [main.go:900-914]()

### フラグ定義のソースコード

```go
flag.BoolVar(&retryFailed, "retry", false, "retry only failed pages in existing wiki-output")
flag.BoolVar(&dryRun, "dry-run", false, "determine structure only, do not generate pages")
flag.BoolVar(&outputJSON, "json", false, "output results as JSON to stdout")
flag.StringVar(&localDir, "local", "", "use local directory instead of cloning (skip git clone)")
flag.StringVar(&reposFile, "f", "", "file containing repo list (one per line)")
flag.StringVar(&repos, "r", "", "comma-separated repo list (owner/repo or project:owner/repo)")
flag.StringVar(&token, "token", os.Getenv("GITHUB_TOKEN"), "GitHub PAT (default: $GITHUB_TOKEN, empty=SSH)")
flag.StringVar(&model, "model", envOrDefault("CLAUDE_MODEL", ""), "claude model (e.g., haiku, sonnet, opus)")
flag.StringVar(&language, "lang", envOrDefault("WIKI_LANGUAGE", "ja"), "output language")
flag.StringVar(&outputDir, "o", envOrDefault("WIKI_OUTPUT_DIR", "./wiki-output"), "output directory")
flag.StringVar(&cloneDir, "clone-dir", envOrDefault("WIKI_CLONE_DIR", "./.repos"), "clone directory")
flag.StringVar(&claudePath, "claude", "claude", "path to claude binary")
flag.IntVar(&parallel, "p", envOrDefaultInt("WIKI_PARALLEL", 1), "parallel projects/repos")
flag.IntVar(&pageParallel, "pp", envOrDefaultInt("WIKI_PAGE_PARALLEL", 3), "parallel pages per project")
flag.StringVar(&logFile, "log", "", "log file path (default: stderr)")
```

Sources: [main.go:900-914]()

## 環境変数と設定の優先順位

### 環境変数サポート

一部のフラグは環境変数から既定値を読み込む。優先順位は次のとおりである。

```
明示的なフラグ指定  >  環境変数  >  コード内ハードコードデフォルト
```

### 環境変数ヘルパー関数

```go
func envOrDefault(key, fallback string) string {
    if v := os.Getenv(key); v != "" {
        return v
    }
    return fallback
}

func envOrDefaultInt(key string, fallback int) int {
    if v := os.Getenv(key); v != "" {
        var i int
        fmt.Sscan(v, &i)
        if i > 0 {
            return i
        }
    }
    return fallback
}
```

Sources: [main.go:692-708]()

### .env ファイルのサポート

wikigen は起動時に `.env` および `.env.local` を自動読み込みする。既に環境変数が設定されている場合は上書きしない。

```go
func loadEnvFile() {
    for _, path := range []string{".env", ".env.local"} {
        data, err := os.ReadFile(path)
        if err != nil {
            continue
        }
        for _, line := range strings.Split(string(data), "\n") {
            // コメント行・空行をスキップ
            if k, v, ok := strings.Cut(line, "="); ok {
                if os.Getenv(k) == "" {
                    os.Setenv(k, v)
                }
            }
        }
    }
}
```

Sources: [main.go:717-737]()

### 設定優先順位フロー

```mermaid
flowchart TD
    A[CLI フラグ指定] --> Z{値が存在?}
    Z -- Yes --> OUT[その値を使用]
    Z -- No --> B[環境変数確認]
    B --> C{変数が存在?}
    C -- Yes --> OUT
    C -- No --> D[.env/.env.local 読込]
    D --> E{ファイルに定義?}
    E -- Yes --> OUT
    E -- No --> F[コードデフォルト値使用]
    F --> OUT
```

## リポジトリ指定方法

### 指定方式の比較

| 方式 | 例 | 用途 |
|------|----|------|
| 位置引数（単一） | `wikigen owner/repo` | 単一リポジトリ |
| 位置引数（複数） | `wikigen owner/repo1 owner/repo2` | 複数リポジトリ |
| `-r` フラグ | `wikigen -r owner/repo1,owner/repo2` | コンマ区切りリスト |
| `-f` フラグ | `wikigen -f repos.txt` | ファイルからの一括読込 |
| グループ形式 | `project:owner/repo`（ファイル内） | 複数リポジトリを1wikiに統合 |
| `-local` フラグ | `wikigen -local /path/to/repo` | ローカルディレクトリ使用 |

### 位置引数の処理

```go
if flag.NArg() > 0 && repos == "" {
    if localDir != "" {
        // -local 使用時は位置引数をプロジェクト名として解釈
    } else {
        repos = strings.Join(flag.Args(), ",")
    }
}
```

Sources: [main.go:917-923]()

### リポジトリ指定フロー

```mermaid
flowchart TD
    A[引数解析] --> B{-local 指定?}
    B -- Yes --> C[位置引数をプロジェクト名として使用]
    C --> D[ローカルディレクトリで処理]
    B -- No --> E{-f 指定?}
    E -- Yes --> F[ファイルを読込]
    F --> G[行ごとにリポジトリ解析]
    E -- No --> H{-r 指定?}
    H -- Yes --> I[カンマ区切りで分割]
    H -- No --> J{位置引数あり?}
    J -- Yes --> K[位置引数をreposに結合]
    J -- No --> L[エラー終了]
    G --> M[タスクリスト構築]
    I --> M
    K --> M
    D --> M
```

Sources: [main.go:945-974]()

## 動作モード

### 1. 通常モード

リポジトリをクローンし、構造決定からページ生成まで全工程を実行する標準モード。

```bash
# 単一リポジトリ
wikigen owner/repo

# 複数リポジトリ
wikigen owner/repo1 owner/repo2 -p 2
```

### 2. ドライランモード（`-dry-run`）

Wiki の構造（ページタイトル・ファイル名一覧）のみを決定し、実際のページ生成は行わない。生成コストを最小化して構造を事前確認する場合に有効。

```go
// Dry run: stop after structure
if dryRun {
    result.Status = "dry-run"
    fmt.Fprintf(os.Stderr, "\n[%s] Dry run: %d pages planned in %s/\n",
        projectName, len(allPages), wikiDir)
    progress.done(projectName)
    return result, nil
}
```

Sources: [main.go:555-561]()

```bash
wikigen owner/repo -dry-run
```

ドライランの処理フロー:

```mermaid
flowchart TD
    A[wikigen 起動] --> B[リポジトリクローン]
    B --> C[構造決定プロンプト実行]
    C --> D[ページリスト生成]
    D --> E{-dry-run?}
    E -- Yes --> F[status=dry-run 設定]
    F --> G[計画ページ数を stderr に出力]
    G --> H[処理終了]
    E -- No --> I[ページ生成フェーズへ]
```

### 3. リトライモード（`-retry`）

既存の `wiki-output` ディレクトリを走査し、失敗したページのみを再生成する。失敗判定条件は「Content generation failed」テキストの存在、またはファイルサイズが 200 バイト未満であること。

```go
// Retry mode: find and regenerate failed pages
if retryFailed {
    retryFailedPages(claudePath, model, language, outputDir, cloneDir, pageParallel)
    return
}
```

Sources: [main.go:939-943]()

```bash
wikigen -retry
wikigen -retry -o ./wiki-output -pp 5
```

リトライモードの動作:

```mermaid
flowchart TD
    A[-retry フラグ] --> B[retryFailedPages 呼出]
    B --> C[wiki-output ディレクトリ走査]
    C --> D[各プロジェクトディレクトリを確認]
    D --> E[各 .md ファイルを検査]
    E --> F{失敗ページ判定}
    F -- サイズ<200B または失敗テキスト含む --> G[失敗リストに追加]
    F -- 正常 --> H[スキップ]
    G --> I[ページ再生成実行]
    I --> J{成功?}
    J -- Yes --> K[ファイル更新]
    J -- No --> L[最大3回リトライ]
```

Sources: [main.go:741-875]()

詳細については [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) を参照。

### 4. JSON出力モード（`-json`）

生成結果を構造化JSONとしてstdoutに出力する。スクリプトや CI/CD パイプラインとの統合に使用する。

```go
if outputJSON {
    enc := json.NewEncoder(os.Stdout)
    enc.SetIndent("", "  ")
    enc.Encode(results)
}
```

Sources: [main.go:1056-1059]()

```bash
wikigen owner/repo -json | jq '.[] | {project, failed}'
```

出力されるJSONの構造:

```go
type WikiResult struct {
    Project    string           `json:"project"`
    Repos      []string         `json:"repos"`
    OutputDir  string           `json:"output_dir"`
    Pages      []WikiPageResult `json:"pages"`
    TotalPages int              `json:"total_pages"`
    Failed     int              `json:"failed"`
    Duration   string           `json:"duration"`
    Status     string           `json:"status"`
}

type WikiPageResult struct {
    Title    string `json:"title"`
    Filename string `json:"filename"`
    Size     int    `json:"size"`
    Status   string `json:"status"`
}
```

Sources: [main.go:96-112]()

詳細については [JSON Output & Structured Results](JSON-Output-and-Structured-Results) を参照。

### 5. ローカルディレクトリモード（`-local`）

GitHub クローンをスキップし、ローカルのディレクトリを直接 Wiki 生成対象とする。

```bash
# ディレクトリ名をプロジェクト名として使用
wikigen -local /path/to/myproject

# プロジェクト名を明示指定
wikigen -local /path/to/myproject myproject-wiki
```

`-local` 指定時は位置引数がプロジェクト名として解釈される:

```go
if localDir != "" {
    // Local mode: project name from positional arg or directory name
    projectName := filepath.Base(localDir)
    if flag.NArg() > 0 {
        projectName = flag.Arg(0)
    }
    tasks = append(tasks, task{name: projectName, repos: []string{projectName}})
}
```

Sources: [main.go:967-973]()

## バッチ処理（`-f` フラグ）

ファイルから複数リポジトリを一括処理する。`repos.txt` の各行にリポジトリを記述する。

```
# スタンドアロン形式（個別 Wiki）
owner/repo1
owner/repo2

# グループ形式（1つの Wiki に統合）
myproject:owner/frontend
myproject:owner/backend
myproject:owner/shared-lib
```

```bash
wikigen -f repos.txt -p 4 -pp 5
```

グループ形式の解析ロジック:

```go
func parseRepoList(lines []string) (standalone []RepoEntry, groups map[string][]string) {
    groups = make(map[string][]string)
    for _, line := range lines {
        if before, after, ok := strings.Cut(line, ":"); ok && !strings.Contains(before, "/") {
            // project:owner/repo 形式
            groups[before] = append(groups[before], after)
        } else {
            // standalone owner/repo 形式
            standalone = append(standalone, RepoEntry{Repo: line})
        }
    }
    return
}
```

Sources: [main.go:672-688]()

詳細については [Multi-Repository Wikis](Multi-Repository-Wikis) を参照。

## 並列処理フラグ

### `-p` と `-pp` の役割

```mermaid
flowchart TD
    A[wikigen 実行] --> B[プロジェクトセマフォ\n-p で制御]
    B --> C1[プロジェクト1処理]
    B --> C2[プロジェクト2処理]
    C1 --> D1[ページセマフォ\n-pp で制御]
    C2 --> D2[ページセマフォ\n-pp で制御]
    D1 --> E1[ページA生成]
    D1 --> E2[ページB生成]
    D1 --> E3[ページC生成]
    D2 --> F1[ページX生成]
    D2 --> F2[ページY生成]
```

| フラグ | 制御対象 | 推奨値 |
|--------|---------|--------|
| `-p` | 同時処理プロジェクト数 | リポジトリ数に応じて調整（デフォルト: 1） |
| `-pp` | プロジェクトあたりの同時ページ生成数 | 3〜10（デフォルト: 3） |

Sources: [main.go:912-913](), [main.go:565]()

詳細については [Parallel Processing](Parallel-Processing) を参照。

## 認証フラグ

### `-token`（GitHub PAT）

```bash
# 環境変数から自動読込
export GITHUB_TOKEN=ghp_xxx
wikigen owner/repo

# フラグで明示指定
wikigen owner/repo -token ghp_xxx

# SSH 認証（トークンなし）
wikigen owner/repo -token ""
```

`-token` が空文字列の場合、SSH クローンが試行される。詳細については [Repository Management & Cloning](Repository-Management-and-Cloning) を参照。

### `-claude`（Claude バイナリパス）

```bash
# カスタムパスを指定
wikigen owner/repo -claude /usr/local/bin/claude

# PATH 上にある場合はデフォルト "claude" を使用
wikigen owner/repo
```

起動時に claude バイナリの存在確認が行われる:

```go
if _, err := exec.LookPath(claudePath); err != nil {
    fmt.Fprintf(os.Stderr, "Error: claude CLI not found. Install from https://claude.ai/claude-code\n")
    os.Exit(1)
}
```

Sources: [main.go:934-937]()

## モデルと言語フラグ

### `-model`

Claude モデルの選択。空文字の場合は Claude CLI のデフォルトモデルが使用される。

```bash
wikigen owner/repo -model claude-haiku-4-5
wikigen owner/repo -model claude-sonnet-4-6
wikigen owner/repo -model claude-opus-4-6
```

### `-lang`

出力言語を指定する。デフォルトは `ja`（日本語）。

```bash
wikigen owner/repo -lang en   # 英語
wikigen owner/repo -lang ja   # 日本語
wikigen owner/repo -lang zh   # 中国語（簡体字）
```

対応言語の一覧については [Language Support](Language-Support) を参照。

## ログ出力フラグ

### `-log`

デフォルトでは stderr に出力されるログをファイルに書き込む。

```bash
wikigen owner/repo -log ./wikigen.log
```

```go
if logFile != "" {
    f, err := os.OpenFile(logFile, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
    if err != nil {
        log.Fatalf("Failed to open log file: %v", err)
    }
    defer f.Close()
    log.SetOutput(f)
}
```

Sources: [main.go:925-932]()

## 使用例集

### 基本的な使用例

```bash
# 単一リポジトリ（日本語、デフォルト設定）
wikigen owner/repo

# 英語で出力
wikigen owner/repo -lang en

# 出力先を変更
wikigen owner/repo -o ./my-wiki
```

### 大規模バッチ処理

```bash
# repos.txt から 4プロジェクト並列、各プロジェクト 8ページ並列
wikigen -f repos.txt -p 4 -pp 8 -o ./wikis

# JSON 出力で結果を確認
wikigen -f repos.txt -json > results.json
cat results.json | jq '.[] | select(.failed > 0)'
```

### CI/CD 環境での使用

```bash
# GitHub Actions 環境
wikigen owner/repo \
  -token "$GITHUB_TOKEN" \
  -model claude-sonnet-4-6 \
  -lang ja \
  -o ./wiki-output \
  -pp 5 \
  -json > wiki-results.json

# 失敗ページのリトライ
wikigen -retry -o ./wiki-output -pp 3
```

### ドライランで構造を確認

```bash
# ページ生成せずに構造のみ確認
wikigen owner/repo -dry-run

# JSON 出力と組み合わせて構造を取得
wikigen owner/repo -dry-run -json
```

### ローカル開発での使用

```bash
# カレントディレクトリの Wiki を生成
wikigen -local . my-project

# 特定パスを指定
wikigen -local /home/user/myproject myproject-docs -lang en
```

## 動作モードの比較

```mermaid
flowchart TD
    A[wikigen 起動] --> B{動作モード判定}
    B -- -retry --> C[失敗ページスキャン\n再生成実行]
    B -- 通常 --> D{-local?}
    D -- Yes --> E[ローカルディレクトリ\n処理]
    D -- No --> F[リポジトリ\nクローン]
    E --> G[構造決定]
    F --> G
    G --> H{-dry-run?}
    H -- Yes --> I[構造情報出力\n終了]
    H -- No --> J[ページ生成\n-p/-pp 並列制御]
    J --> K{-json?}
    K -- Yes --> L[JSON を stdout に出力]
    K -- No --> M[進捗を stderr に出力]
```

## 関連ページ

- [Configuration & Environment](Configuration-and-Environment) — `.env` ファイル解析、環境変数サポート、フラグ優先順位規則の詳細
- [Parallel Processing](Parallel-Processing) — `-p` および `-pp` フラグの内部実装とセマフォ制御
- [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) — `-retry` フラグの詳細動作、失敗ページ検出ロジック
- [JSON Output & Structured Results](JSON-Output-and-Structured-Results) — `-json` フラグ出力のデータ構造詳細
- [Multi-Repository Wikis](Multi-Repository-Wikis) — `-f` フラグとグループ形式リポジトリ指定
- [Repository Management & Cloning](Repository-Management-and-Cloning) — `-token`、`-clone-dir` フラグとクローン処理
- [Language Support](Language-Support) — `-lang` フラグの対応言語一覧
- [GitHub Actions Integration](GitHub-Actions-Integration) — CI/CD 環境でのフラグ活用パターン
- [Input Validation & Security](Input-Validation-and-Security) — リポジトリ入力バリデーションとセキュリティ制約
