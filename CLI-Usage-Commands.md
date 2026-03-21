# CLI-Usage-Commands

wikigen のコマンドラインインターフェース（CLI）に関する完全なリファレンスページである。本ページでは、利用可能なすべてのフラグ・オプション・動作モードを詳細に説明し、代表的な使用例とパターンを提示する。設定ファイルや環境変数との関係については [Configuration & Environment](Configuration-Environment) を、入力形式の詳細については [Input Formats & Repository Configuration](Input-Formats-Repository-Configuration) を参照されたい。

wikigen は Go 言語で実装された単一バイナリのコマンドラインツールであり、標準ライブラリの `flag` パッケージを用いてオプションを解析する。すべてのフラグは環境変数または `.env` ファイルによるデフォルト値の上書きをサポートしており、柔軟な設定管理が可能である。

## 基本的な使い方

### シンタックス

```
wikigen [フラグ] owner/repo [owner/repo2 ...]
wikigen [フラグ] /path/to/local/repo
wikigen -f repos.txt [フラグ]
```

### 最小構成の例

```bash
# 単一リポジトリのWikiを生成
./wikigen owner/repo

# 複数リポジトリを同時に指定
./wikigen owner/repo1 owner/repo2

# ファイルからリポジトリ一覧を読み込む
./wikigen -f repos.txt
```

Sources: [main.go:1033-1046]()

## CLIフラグ一覧

### フラグ定義の実装

wikigen の全フラグは `main()` 関数内で Go 標準の `flag` パッケージを使用して定義されている。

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

Sources: [main.go:937-951]()

### フラグ参照表

| フラグ | 型 | デフォルト値 | 対応環境変数 | 説明 |
|--------|------|-------------|-------------|------|
| `-retry` | bool | false | なし | 既存の wiki-output 内の失敗ページのみ再生成 |
| `-dry-run` | bool | false | なし | 構造決定のみ実行し、ページ生成は行わない |
| `-json` | bool | false | なし | 結果を JSON 形式で stdout に出力 |
| `-local` | string | `""` | なし | クローン不要のローカルディレクトリを指定 |
| `-f` | string | `""` | なし | リポジトリ一覧ファイルのパス（1行1エントリ） |
| `-r` | string | `""` | なし | カンマ区切りのリポジトリ一覧 |
| `-token` | string | `$GITHUB_TOKEN` | `GITHUB_TOKEN` | GitHub Personal Access Token |
| `-model` | string | `""` | `CLAUDE_MODEL` | Claude モデル指定（haiku / sonnet / opus） |
| `-lang` | string | `"ja"` | `WIKI_LANGUAGE` | 出力言語 |
| `-o` | string | `"./wiki-output"` | `WIKI_OUTPUT_DIR` | 出力ディレクトリ |
| `-clone-dir` | string | `"./.repos"` | `WIKI_CLONE_DIR` | クローン先ディレクトリ |
| `-claude` | string | `"claude"` | なし | claude バイナリのパス |
| `-p` | int | 1 | `WIKI_PARALLEL` | プロジェクト/リポジトリの並列数 |
| `-pp` | int | 3 | `WIKI_PAGE_PARALLEL` | プロジェクト内のページ並列数 |
| `-log` | string | `""` (stderr) | なし | ログファイルのパス |

Sources: [main.go:937-951]()

### フラグと環境変数の優先順位

```mermaid
flowchart TD
    A[CLI フラグが指定された] --> B{フラグ値を使用}
    C[CLI フラグが未指定] --> D{環境変数が存在するか}
    D -->|Yes| E[環境変数値を使用]
    D -->|No| F{.env ファイルが存在するか}
    F -->|Yes| G[.env の値を使用]
    F -->|No| H[コード内デフォルト値を使用]
```

CLI フラグが最も高い優先度を持ち、次に環境変数、次に `.env` ファイル、最後にコード内のデフォルト値が適用される。詳細は [Configuration & Environment](Configuration-Environment) を参照。

## 入力モード

### 単一リポジトリモード（コマンドライン引数）

```bash
./wikigen owner/repo
./wikigen owner/repo1 owner/repo2 owner/repo3
```

### バッチモード（-f フラグ）

`-f` フラグでリポジトリ一覧ファイルを指定することで、複数リポジトリを一括処理できる。

```bash
./wikigen -f repos.txt
./wikigen -f repos.txt -p 2 -pp 5
```

**repos.txt の記述例：**

```
owner/repo                    # GitHubリポジトリ（クローン）
/path/to/local/repo           # ローカルディレクトリ（クローン不要）
./relative/path               # 相対パスのローカルディレクトリ
project:owner/repo1           # プロジェクトグループに含めるリポジトリ
project:/path/to/local        # プロジェクトグループ内のローカルディレクトリ
```

ファイルの読み込みは以下のように実装されている：

```go
if reposFile != "" {
    data, err := os.ReadFile(reposFile)
    if err != nil {
        log.Fatalf("Failed to read repos file: %v", err)
    }
    lines = append(lines, strings.Split(string(data), "\n")...)
}
```

Sources: [main.go:984-990]()

### カンマ区切りモード（-r フラグ）

```bash
./wikigen -r "owner/repo1,owner/repo2,project:owner/repo3"
```

### ローカルディレクトリモード（-local フラグ）

GitHub からのクローンを行わず、ローカルディレクトリを対象として Wiki を生成する。

```bash
./wikigen -local /path/to/my/project
./wikigen -local ./my-project my-project-name
```

```go
if localDir != "" {
    projectName := filepath.Base(localDir)
    if flag.NArg() > 0 {
        projectName = flag.Arg(0)
    }
    tasks = append(tasks, task{name: projectName, repos: []string{projectName}})
}
```

Sources: [main.go:1006-1012]()

詳細は [Input Formats & Repository Configuration](Input-Formats-Repository-Configuration) を参照。

## 動作モード

### ドライランモード（-dry-run）

ドライランモードでは、Wiki の構造（ページ一覧・タイトル・説明）の決定のみ行い、実際のページ生成は実行しない。生成予定のページ数と出力先を確認するために使用する。

```bash
./wikigen -dry-run owner/repo
./wikigen -dry-run -f repos.txt
```

内部実装では、Phase 1（構造決定）完了後にステータスを `"dry-run"` に設定して処理を終了する：

```go
if dryRun {
    result.Status = "dry-run"
    fmt.Fprintf(os.Stderr, "\n[%s] Dry run: %d pages planned in %s/\n",
        projectName, len(allPages), wikiDir)
    progress.done(projectName)
    return result, nil
}
```

Sources: [main.go:587-592]()

```mermaid
flowchart TD
    A[開始] --> B[リポジトリのクローン/検証]
    B --> C[Phase 1: 構造決定]
    C --> D{dry-run フラグ?}
    D -->|Yes| E[ページ数を表示して終了]
    D -->|No| F[Phase 2: ページ生成]
    F --> G[Wiki 出力完了]
```

### JSON出力モード（-json）

`-json` フラグを指定すると、処理結果を構造化された JSON 形式で stdout に出力する。スクリプトや CI/CD パイプラインでの自動化に適している。通常のログ出力は stderr に継続して出力されるため、リダイレクトで分離できる。

```bash
./wikigen -json owner/repo
./wikigen -json -f repos.txt
./wikigen -json owner/repo 2>/dev/null | jq '.[] | .project, .total_pages, .status'
```

出力される JSON のデータ構造は以下の通り：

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

Sources: [main.go:117-133]()

JSON の書き出し処理：

```go
if outputJSON {
    enc := json.NewEncoder(os.Stdout)
    enc.SetIndent("", "  ")
    enc.Encode(results)
}
```

Sources: [main.go:1102-1105]()

**JSON 出力例：**

```json
[
  {
    "project": "owner/repo",
    "repos": ["owner/repo"],
    "output_dir": "./wiki-output/owner_repo",
    "pages": [
      {
        "title": "System Overview",
        "filename": "System-Overview.md",
        "size": 4821,
        "status": "success"
      }
    ],
    "total_pages": 12,
    "failed": 0,
    "duration": "3m24s",
    "status": "success"
  }
]
```

詳細は [Progress Tracking & Output Modes](Progress-Tracking-Output-Modes) を参照。

### リトライモード（-retry）

`-retry` フラグを指定すると、既存の `wiki-output` ディレクトリ内で生成に失敗したページを検出し、それらのみを再生成する。失敗ページの判定は、コンテンツに `"Content generation failed"` が含まれているか、ファイルサイズが 200 バイト未満であるかどうかで行われる。

```bash
./wikigen -retry
./wikigen -retry -pp 5
```

失敗ページの検出ロジック：

```go
if strings.Contains(string(content), "Content generation failed") || len(content) < 200 {
    title := strings.TrimSuffix(f.Name(), ".md")
    failedFiles = append(failedFiles, struct {
        projectDir string
        filename   string
        title      string
    }{projectDir, strings.TrimSuffix(f.Name(), ".md"), title})
}
```

Sources: [main.go:808-815]()

リトライモードの起動：

```go
if retryFailed {
    retryFailedPages(claudePath, model, language, outputDir, cloneDir, pageParallel)
    return
}
```

Sources: [main.go:977-980]()

詳細は [Error Handling & Retry Mechanism](Error-Handling-Retry-Mechanism) を参照。

## モデル選択（-model）

`-model` フラグで使用する Claude モデルを指定する。未指定の場合、Claude CLI のデフォルトモデルが使用される。

```bash
./wikigen -model haiku owner/repo      # 高速・低コスト
./wikigen -model sonnet owner/repo     # バランス型
./wikigen -model opus owner/repo       # 高精度
```

指定されたモデルは `claude` コマンドの `--model` オプションとして渡される：

```go
func claudeCall(claudePath, model string, repoDirs []string, systemPrompt, prompt, workDir string) (string, error) {
    args := []string{"-p", "--output-format", "text", "--dangerously-skip-permissions"}
    if model != "" {
        args = append(args, "--model", model)
    }
    // ...
}
```

Sources: [main.go:137-145]()

## 言語選択（-lang）

生成される Wiki の出力言語を指定する。デフォルトは日本語（`ja`）である。

```bash
./wikigen -lang en owner/repo    # 英語で生成
./wikigen -lang ja owner/repo    # 日本語で生成（デフォルト）
./wikigen -lang zh owner/repo    # 中国語で生成
```

環境変数 `WIKI_LANGUAGE` でデフォルト値を変更できる。

## 並列処理フラグ（-p / -pp）

### プロジェクト並列数（-p）

`-p` フラグはプロジェクト（リポジトリグループ）の並列処理数を指定する。デフォルト値は 1（逐次処理）。

```bash
./wikigen -f repos.txt -p 3    # 最大3プロジェクトを同時処理
```

### ページ並列数（-pp）

`-pp` フラグはプロジェクト内のページ生成並列数を指定する。デフォルト値は 3。

```bash
./wikigen owner/repo -pp 5    # 最大5ページを同時生成
```

### 並列処理の実装

セマフォパターンを用いて並列数を制御する：

```go
progress := newProgress(len(tasks))
sem := make(chan struct{}, parallel)
var wg sync.WaitGroup

for _, t := range tasks {
    wg.Add(1)
    sem <- struct{}{}
    go func(t task) {
        defer wg.Done()
        defer func() { <-sem }()
        result, err := generateWiki(claudePath, model, t.name, t.repos, token,
            language, outputDir, cloneDir, pageParallel, dryRun, localDir, progress)
        // ...
    }(t)
}
wg.Wait()
```

Sources: [main.go:1064-1078]()

```mermaid
flowchart TD
    A[タスク一覧] --> B[セマフォ初期化]
    B --> C{空きスロットあり?}
    C -->|Yes| D[goroutine 起動]
    C -->|No| E[スロット空きを待機]
    E --> D
    D --> F[Wiki 生成処理]
    F --> G[スロット解放]
    G --> H{残タスクあり?}
    H -->|Yes| C
    H -->|No| I[WaitGroup 完了待ち]
    I --> J[終了]
```

詳細は [Parallel Processing & Performance](Parallel-Processing-Performance) を参照。

## 出力・ロギングフラグ

### 出力ディレクトリ（-o）

```bash
./wikigen -o /path/to/output owner/repo
```

デフォルト: `./wiki-output`（環境変数 `WIKI_OUTPUT_DIR` で変更可能）

### クローンディレクトリ（-clone-dir）

```bash
./wikigen -clone-dir /tmp/repos owner/repo
```

デフォルト: `./.repos`（環境変数 `WIKI_CLONE_DIR` で変更可能）

### ログファイル（-log）

```bash
./wikigen -log /var/log/wikigen.log owner/repo
```

未指定の場合、ログは stderr に出力される。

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

Sources: [main.go:962-969]()

### Claude バイナリパス（-claude）

```bash
./wikigen -claude /usr/local/bin/claude owner/repo
```

デフォルト: `claude`（PATH 上に存在することを前提とする）

## 認証フラグ（-token）

```bash
./wikigen -token ghp_xxxxxxxxxxxx owner/repo
```

未指定の場合、環境変数 `GITHUB_TOKEN` の値が使用される。いずれも未設定の場合は SSH 認証が使用される。詳細は [Authentication & Git Integration](Authentication-Git-Integration) を参照。

## 環境変数と .env ファイルのサポート

### 環境変数解決ロジック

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

Sources: [main.go:729-752]()

### .env ファイルの読み込み

`.env` および `.env.local` ファイルを自動的に検出・読み込む。環境変数として既に設定されている値は上書きされない。

```go
func loadEnvFile() {
    for _, path := range []string{".env", ".env.local"} {
        data, err := os.ReadFile(path)
        if err != nil {
            continue
        }
        for _, line := range strings.Split(string(data), "\n") {
            line = strings.TrimSpace(line)
            if line == "" || strings.HasPrefix(line, "#") {
                continue
            }
            if k, v, ok := strings.Cut(line, "="); ok {
                k = strings.TrimSpace(k)
                v = strings.TrimSpace(v)
                if os.Getenv(k) == "" {
                    os.Setenv(k, v)
                }
            }
        }
    }
}
```

Sources: [main.go:754-774]()

**`.env.example` の内容：**

```bash
# GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
# CLAUDE_MODEL=haiku
# WIKI_LANGUAGE=ja
# WIKI_PARALLEL=2
# WIKI_PAGE_PARALLEL=3
# WIKI_OUTPUT_DIR=./wiki-output
# WIKI_CLONE_DIR=./.repos
```

## 使用例とパターン

### 基本的なワークフロー

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant CLI as wikigen CLI
    participant G as GitHub
    participant C as Claude CLI

    U->>CLI: wikigen -dry-run owner/repo
    CLI->>G: リポジトリをクローン
    CLI->>C: Phase 1: 構造決定プロンプト
    C-->>CLI: ページ一覧 (XML)
    CLI-->>U: 計画ページ数を表示して終了

    U->>CLI: wikigen owner/repo
    CLI->>G: リポジトリをクローン
    CLI->>C: Phase 1: 構造決定
    C-->>CLI: ページ一覧
    CLI->>C: Phase 2: 各ページ生成 (並列)
    C-->>CLI: ページコンテンツ
    CLI-->>U: Wiki 生成完了
```

### 代表的な使用パターン

```bash
# 1. 小規模プロジェクト（シンプル）
./wikigen owner/repo

# 2. 構造確認（コスト最小化）
./wikigen -dry-run owner/repo

# 3. 高速生成（haiku モデル使用）
./wikigen -model haiku -pp 5 owner/repo

# 4. 大規模バッチ処理
./wikigen -f repos.txt -p 3 -pp 5 -model haiku

# 5. 英語 Wiki の生成
./wikigen -lang en owner/repo

# 6. CI/CD での JSON 取得
./wikigen -json -f repos.txt 2>/dev/null | jq '.'

# 7. 失敗ページのみ再生成
./wikigen -retry -pp 5

# 8. ローカルディレクトリから生成
./wikigen -local ./my-project

# 9. 出力先とログを指定
./wikigen -o /var/wiki -log /var/log/wikigen.log -f repos.txt

# 10. GitHub Actions での使用
./wikigen -token "$GITHUB_TOKEN" -json -f repos.txt
```

### フラグの組み合わせ

```mermaid
flowchart TD
    A[wikigen 起動] --> B{入力ソース}
    B -->|"-f ファイル"| C[ファイルからリポジトリ読込]
    B -->|"-r リスト"| D[カンマ区切りリスト解析]
    B -->|"-local パス"| E[ローカルディレクトリ使用]
    B -->|"引数"| F[コマンドライン引数解析]
    C & D & E & F --> G{動作モード}
    G -->|"-dry-run"| H[構造決定のみ]
    G -->|"-retry"| I[失敗ページ再生成]
    G -->|"通常"| J[フル生成]
    J --> K{出力形式}
    K -->|"-json"| L[JSON を stdout に出力]
    K -->|"通常"| M[進捗表示 + ファイル出力]
```

## 前提条件

wikigen を使用するには以下のツールが必要である：

| ツール | 用途 | 確認コマンド |
|--------|------|------------|
| `git` | リポジトリのクローン | `git --version` |
| `claude` CLI | Wiki コンテンツの生成 | `claude --version` |

`claude` CLI は事前に認証済みである必要がある。詳細は [Claude Code Integration](Claude-Code-Integration) を参照。

## Related Pages

- [System Overview](System-Overview) — wikigen の概要、目的、技術スタック
- [Architecture & Design](Architecture-Design) — システム設計、処理パイプライン
- [Configuration & Environment](Configuration-Environment) — 環境変数・.env ファイルの完全リファレンス
- [Input Formats & Repository Configuration](Input-Formats-Repository-Configuration) — repos.txt 形式とリポジトリ指定方法
- [Authentication & Git Integration](Authentication-Git-Integration) — GitHub 認証と git クローン設定
- [Output Format & Wiki Structure](Output-Format-Wiki-Structure) — 出力ディレクトリ構造とファイル形式
- [Error Handling & Retry Mechanism](Error-Handling-Retry-Mechanism) — エラー処理とリトライ戦略
- [Parallel Processing & Performance](Parallel-Processing-Performance) — 並列処理の詳細とチューニング
- [Progress Tracking & Output Modes](Progress-Tracking-Output-Modes) — 進捗表示と JSON 出力モード
- [Build & Deployment](Build-Deployment) — ビルド方法と CI/CD 設定
