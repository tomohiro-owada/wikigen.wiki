# CLI-Usage-Commands

本ページは wikigen の完全なコマンドリファレンスを提供する。利用可能なすべてのフラグ、環境変数、入力形式（`repos.txt`・カンマ区切り・位置引数）、単一リポジトリ処理とバッチ処理、ドライランモード、リトライ機能、JSON 出力について説明する。wikigen の全体的な動作については [System Overview](System-Overview) を、設定ファイルの詳細については [Configuration & Environment Variables](Configuration-Environment) を参照のこと。

## 基本的な使い方

wikigen はビルドされたシングルバイナリとして動作する。ソースリポジトリを指定する方法は複数あり、位置引数・`-r` フラグ・`-f` フラグの 3 種類をサポートしている。

Sources: [main.go:881-1004]()

### 実行形式

```
wikigen [フラグ] [owner/repo ...]
```

```bash
# 単一リポジトリ（位置引数）
./wikigen owner/repo

# 複数リポジトリ（位置引数・スペース区切り）
./wikigen owner/repo1 owner/repo2

# カンマ区切りリポジトリ（-r フラグ）
./wikigen -r "owner/repo1,owner/repo2"

# ファイルからバッチ指定（-f フラグ）
./wikigen -f repos.txt

# ローカルディレクトリを直接指定（クローン不要）
./wikigen -local ./my-project
```

## コマンドフラグ一覧

以下のフラグはすべて `main()` 関数内で `flag` パッケージを使って定義されている。CLIフラグは環境変数より優先される。

Sources: [main.go:884-917]()

| フラグ | 型 | デフォルト値 | 環境変数 | 説明 |
|---|---|---|---|---|
| `-f` | string | `""` | なし | リポジトリリストファイルのパス |
| `-r` | string | `""` | なし | カンマ区切りのリポジトリ指定 |
| `-token` | string | `$GITHUB_TOKEN` | `GITHUB_TOKEN` | GitHub PAT（未設定時は SSH を使用） |
| `-model` | string | `""` | `CLAUDE_MODEL` | Claude モデル名（例：`haiku`, `sonnet`, `opus`） |
| `-lang` | string | `ja` | `WIKI_LANGUAGE` | 出力言語コード |
| `-o` | string | `./wiki-output` | `WIKI_OUTPUT_DIR` | Wiki 出力先ディレクトリ |
| `-clone-dir` | string | `./.repos` | `WIKI_CLONE_DIR` | リポジトリのクローン先ディレクトリ |
| `-p` | int | `1` | `WIKI_PARALLEL` | リポジトリレベルの並列数 |
| `-pp` | int | `3` | `WIKI_PAGE_PARALLEL` | プロジェクトごとのページ並列数 |
| `-log` | string | `""` (stderr) | なし | ログファイルのパス |
| `-claude` | string | `claude` | なし | claude バイナリのパス |
| `-retry` | bool | `false` | なし | 失敗ページのみ再生成するモード |
| `-dry-run` | bool | `false` | なし | 構造決定のみ実行（ページ生成なし） |
| `-json` | bool | `false` | なし | 結果を JSON で stdout に出力 |
| `-local` | string | `""` | なし | クローンせずローカルディレクトリを使用 |

### フラグ定義コード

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
flag.IntVar(&parallel, "p", envOrDefaultInt("WIKI_PARALLEL", 1), "parallel projects/repos")
flag.IntVar(&pageParallel, "pp", envOrDefaultInt("WIKI_PAGE_PARALLEL", 3), "parallel pages per project")
```

## 環境変数と .env ファイル

wikigen は起動時に `.env` および `.env.local` ファイルを自動的に読み込む。

Sources: [main.go:719-739](), [.env.example:1-20]()

### .env ファイルの形式

```ini
# GitHub Personal Access Token（省略時はSSH認証を使用）
# GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Claude モデル（省略可: haiku, sonnet, opus）
# CLAUDE_MODEL=haiku

# 出力言語（デフォルト: ja）
# WIKI_LANGUAGE=ja

# リポジトリ並列数（デフォルト: 1）
# WIKI_PARALLEL=2

# ページ並列数（デフォルト: 3）
# WIKI_PAGE_PARALLEL=3

# 出力ディレクトリ（デフォルト: ./wiki-output）
# WIKI_OUTPUT_DIR=./wiki-output

# クローン先ディレクトリ（デフォルト: ./.repos）
# WIKI_CLONE_DIR=./.repos
```

### 優先順位

```
CLIフラグ > 環境変数（シェル） > .env ファイル > デフォルト値
```

環境変数が既に設定されている場合、`.env` の値は上書きされない（`os.Getenv(k) == ""` の場合のみ設定）。

Sources: [main.go:730-734]()

## 入力形式

### 位置引数（直接指定）

リポジトリを `owner/repo` 形式で直接引数として渡す。複数指定する場合はスペースで区切る。

Sources: [main.go:919-925]()

```bash
./wikigen owner/repo
./wikigen owner/repo1 owner/repo2 owner/repo3
```

`-r` フラグが未指定の場合、位置引数はカンマ結合されてリポジトリリストとして解釈される。

### カンマ区切り（-r フラグ）

```bash
./wikigen -r "owner/repo1,owner/repo2"
./wikigen -r "myproject:owner/frontend,myproject:owner/backend"
```

### repos.txt ファイル（-f フラグ）

バッチ処理には `-f` フラグでリポジトリリストファイルを指定する。

Sources: [main.go:947-954](), [main.go:674-690]()

#### スタンドアロン形式

各リポジトリが独立した Wiki として生成される。

```
# コメント行（# で始まる）は無視される
owner/repo1
owner/repo2
owner/repo3
```

#### グループ形式（マルチリポジトリ Wiki）

`project:owner/repo` 形式で指定すると、同じプロジェクト名のリポジトリが1つの Wiki に統合される。

```
# スタンドアロン Wiki（リポジトリごとに個別生成）
owner/repo1
owner/repo2

# マルチリポジトリ Wiki（複数リポジトリを1つの Wiki にまとめる）
myproject:owner/frontend-repo
myproject:owner/backend-repo
myproject:owner/shared-repo
```

#### リポジトリリスト解析のフロー

```mermaid
flowchart TD
    A[repos.txt 読み込み] --> B{行のパース}
    B --> C{コロンを含む?}
    C -- はい --> D{スラッシュを含まないプレフィックス?}
    D -- はい --> E[グループに追加\nproject → owner/repo]
    D -- いいえ --> F[スタンドアロンに追加]
    C -- いいえ --> F
    F --> G[スタンドアロン WikiTask]
    E --> H[グループ WikiTask]
```

Sources: [main.go:674-690]()

```go
func parseRepoList(lines []string) (standalone []RepoEntry, groups map[string][]string) {
    groups = make(map[string][]string)
    for _, line := range lines {
        line = strings.TrimSpace(line)
        if line == "" || strings.HasPrefix(line, "#") {
            continue
        }
        if before, after, ok := strings.Cut(line, ":"); ok && !strings.Contains(before, "/") {
            groups[before] = append(groups[before], after)
        } else {
            standalone = append(standalone, RepoEntry{Repo: line})
        }
    }
    return
}
```

### ローカルディレクトリモード（-local フラグ）

GitHub からクローンせずに、ローカルのディレクトリを直接指定して Wiki を生成する。CI 環境や既にソースが手元にある場合に有用。

Sources: [main.go:905](), [main.go:969-976]()

```bash
# ローカルディレクトリを指定（プロジェクト名はディレクトリ名から自動設定）
./wikigen -local ./my-project

# 位置引数でプロジェクト名を明示指定
./wikigen -local ./my-project MyProjectName
```

`-local` 指定時はリポジトリ検証もスキップされる。

Sources: [main.go:482-486]()

## 処理フローの概要

```mermaid
flowchart TD
    A[wikigen 起動] --> B[.env 読み込み]
    B --> C[フラグ解析]
    C --> D{-retry?}
    D -- はい --> E[retryFailedPages 実行]
    D -- いいえ --> F{入力源の決定}
    F --> G[-local モード?]
    G -- はい --> H[ローカルディレクトリタスク]
    G -- いいえ --> I[repos.txt / -r / 位置引数 解析]
    I --> J[タスクリスト構築]
    H --> J
    J --> K{タスクが空?}
    K -- はい --> L[使い方を表示して終了]
    K -- いいえ --> M[並列で generateWiki 実行]
    M --> N{-json?}
    N -- はい --> O[JSON を stdout に出力]
    N -- いいえ --> P[完了メッセージを stderr に出力]
```

Sources: [main.go:940-1068]()

## 単一リポジトリ処理

### 最小構成での実行

```bash
./wikigen owner/repo
```

デフォルト設定（日本語出力、並列数1、ページ並列数3）でWikiを生成する。

### モデルと言語の指定

```bash
# Haiku モデルで英語 Wiki を生成
./wikigen -model haiku -lang en owner/repo

# Sonnet モデルで日本語 Wiki（デフォルト）
./wikigen -model sonnet owner/repo
```

### 出力ディレクトリの変更

```bash
./wikigen -o ./my-wiki-output owner/repo
```

生成結果は `{outputDir}/{project}/` 以下に格納される。

## バッチ処理

### repos.txt を使ったバッチ実行

```bash
# 直列処理（デフォルト）
./wikigen -f repos.txt

# リポジトリを2並列で処理
./wikigen -f repos.txt -p 2

# リポジトリ2並列・ページ5並列
./wikigen -f repos.txt -p 2 -pp 5
```

### 並列処理の制御

```mermaid
flowchart TD
    A[バッチタスク群] --> B[セマフォ: -p フラグ]
    B --> C1[プロジェクト1]
    B --> C2[プロジェクト2]
    C1 --> D1[ページセマフォ: -pp フラグ]
    C2 --> D2[ページセマフォ: -pp フラグ]
    D1 --> E1[ページ生成 goroutine群]
    D2 --> E2[ページ生成 goroutine群]
```

Sources: [main.go:565-617](), [main.go:1019-1050]()

並列数の設定目安：

| 環境 | `-p`（リポジトリ並列） | `-pp`（ページ並列） |
|---|---|---|
| ローカル開発 | `1`（デフォルト） | `3`（デフォルト） |
| CI（低負荷） | `1` | `3–5` |
| CI（高性能マシン） | `2–3` | `5–8` |

## ドライランモード（-dry-run）

`-dry-run` フラグを指定すると、Wiki の構造（ページ一覧）を決定するところまで実行し、実際のページ生成は行わない。生成されるページ数やタイトルを事前に確認したい場合に有用。

Sources: [main.go:557-563]()

```bash
# 単一リポジトリのドライラン
./wikigen -dry-run owner/repo

# ファイル指定でのドライラン
./wikigen -dry-run -f repos.txt
```

実行例：

```
🚀 Processing 1 wikis (parallel: 1, pages: 3, model: default, dry-run)

[wikigen] Dry run: 18 pages planned in ./wiki-output/wikigen/
```

`-dry-run` 時の動作：
1. リポジトリのクローン（またはローカルディレクトリの使用）
2. Claude による構造決定（Phase 1）の実行
3. `Home.md` と `_Sidebar.md` の生成
4. ページ数を出力して終了

Sources: [main.go:557-563]()

```go
if dryRun {
    result.Status = "dry-run"
    fmt.Fprintf(os.Stderr, "\n[%s] Dry run: %d pages planned in %s/\n", projectName, len(allPages), wikiDir)
    progress.done(projectName)
    return result, nil
}
```

## リトライモード（-retry）

`-retry` フラグを指定すると、既存の出力ディレクトリをスキャンして失敗したページのみを再生成する。「Content generation failed」を含むファイルや 200 バイト未満のファイルが失敗とみなされる。

Sources: [main.go:743-877]()

```bash
# 失敗ページのみ再生成
./wikigen -retry

# 出力ディレクトリと言語を指定してリトライ
./wikigen -retry -o ./my-wiki-output -lang en
```

### リトライの動作フロー

```mermaid
flowchart TD
    A[-retry 実行] --> B[outputDir を ReadDir]
    B --> C{各プロジェクトディレクトリ}
    C --> D{各 .md ファイル}
    D --> E{失敗判定}
    E -- 200 バイト未満 --> F[失敗リストに追加]
    E -- Content generation failed 含む --> F
    E -- 正常 --> G[スキップ]
    F --> H[Home.md から説明を取得]
    H --> I[claudeCall でページ再生成]
    I --> J{生成成功?}
    J -- はい --> K[ファイル保存・成功メッセージ]
    J -- いいえ --> L[エラーログ出力]
```

Sources: [main.go:743-877]()

### 自動リトライ（通常生成時）

通常の生成中も、各ページは最大 3 回まで自動リトライされる。

Sources: [main.go:583-607]()

```go
maxRetries := 3
var success bool

for attempt := 1; attempt <= maxRetries; attempt++ {
    if attempt > 1 {
        progress.set(projectName, fmt.Sprintf("🔄 %d/%d %s (retry %d)", idx+1, len(allPages), page.Title, attempt))
    }
    os.Remove(filename)
    _, err := claudeCall(claudePath, model, repoDirs, "", pagePrompt(...), wikiDir)
    if err != nil {
        continue
    }
    written, readErr := os.ReadFile(filename)
    if readErr == nil && len(written) > 100 {
        success = true
        break
    }
}
```

## JSON 出力モード（-json）

`-json` フラグを指定すると、生成結果を JSON 形式で stdout に出力する。stderr には通常の進捗表示が出力されるため、`2>/dev/null` で分離できる。

Sources: [main.go:1058-1062]()

```bash
# JSON 出力（進捗は stderr に出力）
./wikigen -json owner/repo

# stderr を捨てて JSON のみ取得
./wikigen -json owner/repo 2>/dev/null

# jq で特定フィールドを抽出
./wikigen -json owner/repo 2>/dev/null | jq '.[] | .project, .total_pages, .status'

# 失敗ページがあるかチェック
./wikigen -json -f repos.txt 2>/dev/null | jq '.[] | select(.failed > 0)'
```

### JSON 出力スキーマ

`WikiResult` 型の配列として出力される。

Sources: [main.go:96-112]()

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

### JSON 出力例

```json
[
  {
    "project": "wikigen",
    "repos": ["owner/wikigen"],
    "output_dir": "/path/to/wiki-output/wikigen",
    "pages": [
      {
        "title": "System Overview",
        "filename": "System-Overview",
        "size": 8423,
        "status": "ok"
      },
      {
        "title": "Architecture & Design",
        "filename": "Architecture-Design",
        "size": 0,
        "status": "failed"
      }
    ],
    "total_pages": 18,
    "failed": 1,
    "duration": "4m32s",
    "status": "completed"
  }
]
```

`status` フィールドの値：

| 値 | 説明 |
|---|---|
| `running` | 生成中（中間状態） |
| `completed` | 正常完了 |
| `dry-run` | ドライランモードで完了 |
| `error` | エラーが発生 |

ページ単位の `status` フィールドの値：

| 値 | 説明 |
|---|---|
| `pending` | 生成待ち（中間状態） |
| `ok` | 正常生成（200 バイト以上） |
| `failed` | 生成失敗 |

Sources: [main.go:619-633]()

## 進捗表示

生成中は stderr にリアルタイム進捗が表示される。進捗は `\r` を使って同一行に上書き更新される。

Sources: [main.go:47-58]()

```
🚀 Processing 2 wikis (parallel: 2, pages: 3, model: haiku)

[1/2 50%] dala-delivery 📝 5/20 (25%) API-Specification | myproject 📥 cloning...
```

## 入力バリデーション

wikigen は全リポジトリ入力を検証してから処理を開始する。

Sources: [main.go:79-92]()

```go
var validRepoPattern = regexp.MustCompile(`^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$`)

func validateRepo(repo string) error {
    if !validRepoPattern.MatchString(repo) {
        return fmt.Errorf("invalid repo format: %q (expected owner/repo)", repo)
    }
    if strings.Contains(repo, "..") {
        return fmt.Errorf("path traversal detected in repo: %q", repo)
    }
    if strings.ContainsAny(repo, ";&|`$(){}[]!~") {
        return fmt.Errorf("invalid characters in repo: %q", repo)
    }
    return nil
}
```

- `owner/repo` 形式のみ受け付ける（英数字・`.`・`_`・`-` のみ許可）
- パストラバーサル（`..`）を拒否
- シェルインジェクション文字（`;`, `&`, `|` など）を拒否

`-local` モード使用時はバリデーションをスキップする。

## 実世界での使用例

### 例1：基本的なWiki生成

```bash
./wikigen owner/myproject
```

### 例2：英語でWikiを生成

```bash
./wikigen -lang en -model sonnet owner/myproject
```

### 例3：複数リポジトリをまとめて1つのWikiに

```bash
# repos.txt を使用
cat > repos.txt << 'EOF'
myapp:owner/frontend
myapp:owner/backend
myapp:owner/infra
EOF

./wikigen -f repos.txt
```

### 例4：並列処理で高速生成

```bash
./wikigen -f repos.txt -p 3 -pp 5 -model haiku
```

### 例5：ドライランで構造を確認してから生成

```bash
# まず構造を確認
./wikigen -dry-run owner/myproject

# 問題なければ本番実行
./wikigen owner/myproject
```

### 例6：GitHub Actions との統合

Sources: [.github/workflows/wiki.yml:1-68]()

```yaml
name: Generate Wiki

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - '*.go'
      - 'go.mod'

permissions:
  contents: write

jobs:
  wiki:
    runs-on: ubuntu-latest
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - name: Build wikigen
        run: go build -o wikigen .
      - name: Install Claude CLI
        run: npm install -g @anthropic-ai/claude-code
      - name: Generate wiki
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" owner/repo
      - name: Retry failed pages
        if: always()
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -retry
```

### 例7：JSON 出力を使ったスクリプト連携

```bash
# 失敗数を確認
./wikigen -json owner/repo 2>/dev/null | jq '[.[].failed] | add'

# 全ページのファイル名と状態を一覧
./wikigen -json owner/repo 2>/dev/null | jq -r '.[] | .pages[] | "\(.status)\t\(.filename)"'
```

### 例8：ログファイルへの出力

```bash
./wikigen -log ./wikigen.log -f repos.txt
```

## コマンド間の関係図

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant CLI as wikigen
    participant FS as ファイルシステム
    participant Git as git
    participant Claude as claude CLI

    User->>CLI: wikigen -f repos.txt -p 2 -pp 5
    CLI->>FS: .env / .env.local 読み込み
    CLI->>FS: repos.txt 読み込み
    CLI->>CLI: タスクリスト構築
    par リポジトリ並列処理
        CLI->>Git: git clone (SSH/PAT)
        Git-->>CLI: クローン完了
        CLI->>Claude: 構造決定プロンプト送信
        Claude-->>CLI: XML 構造返却
        CLI->>FS: Home.md, _Sidebar.md 書き込み
        par ページ並列処理
            CLI->>Claude: ページ生成プロンプト送信
            Claude->>FS: {PageName}.md 書き込み
        end
    end
    CLI->>User: 完了メッセージ (stderr)
    CLI->>User: JSON 結果 (stdout, -json 時)
```

## 引数がない場合のヘルプ表示

Sources: [main.go:992-1003]()

引数・フラグが何も指定されていない場合、使い方を表示して終了する。

```
Usage: wikigen [flags] owner/repo [owner/repo2 ...]
       wikigen -f repos.txt

repos.txt format:
  owner/repo                    # standalone wiki
  project:owner/repo1           # grouped into one wiki
  project:owner/repo2

Prerequisites: git, claude CLI (authenticated)

  -clone-dir string
        clone directory (default "./.repos")
  -dry-run
        determine structure only, do not generate pages
  -f string
        file containing repo list (one per line)
  ...
```

## Related Pages

- [System Overview](System-Overview) — プロジェクトの目的・コア機能・技術スタック
- [Installation & Setup](Installation-Setup) — 前提条件・ビルド手順・初期設定
- [Configuration & Environment Variables](Configuration-Environment) — 設定ファイルと環境変数の詳細リファレンス
- [Architecture & Design](Architecture-Design) — 2フェーズ処理フローとシステム設計
- [Dry-Run Mode & Structure Preview](Dry-Run-Mode-Structure-Preview) — ドライランモードの詳細
- [Error Handling & Retry Mechanism](Error-Handling-Retry) — 自動リトライとエラーログの仕組み
- [JSON Output & Structured Results](JSON-Output-Structured-Results) — JSON 出力フォーマットの詳細
- [Parallel Processing & Concurrency](Parallel-Processing-Concurrency) — 並列処理アーキテクチャの詳細
- [Multi-Repository Wiki Generation](Multi-Repository-Wiki-Generation) — マルチリポジトリWikiの生成方法
- [Input Validation & Security](Input-Validation-Security) — 入力バリデーションとセキュリティ保証
- [GitHub Actions Integration](GitHub-Actions-Integration) — GitHub Actionsによる自動Wiki生成
- [Language Support & Localization](Language-Support-Localization) — 多言語出力のサポート詳細
- [Repository Access & Authentication](Repository-Access-Authentication) — SSH・PAT認証の詳細
