# System-Overview

本ページでは、wikigen プロジェクトの概要を説明する。プロジェクトの目的、中核機能、技術スタック、ディレクトリ構造、および設計思想について記述する。wikigen が従来の RAG/埋め込みアプローチに代わり Claude Code の直接コード解析を活用する仕組みについても解説する。詳細な実装については [Architecture and Design](Architecture-and-Design)、操作手順については [CLI Reference and Usage](CLI-Reference-and-Usage) を参照のこと。

## プロジェクト概要

### 目的

wikigen は、ソースコードリポジトリから GitHub Wiki ドキュメントを自動生成する Go 製 CLI ツールである。Claude Code（`claude -p`）がリポジトリのコードを直接読み込み、Read・Grep・Glob・Bash ツールを通じてコードベースを分析し、GitHub Wiki 互換の Markdown ファイルを出力する。

従来のドキュメント自動生成ツールが採用する RAG（Retrieval-Augmented Generation）や埋め込みベクトル検索とは異なり、wikigen は Claude Code のネイティブなコード探索能力を利用する。Docker・Ollama・埋め込みモデルなどの追加インフラは一切不要であり、単一バイナリとして動作する。

Sources: [main.go:1-17]()

### 解決する課題

- コードの変更に追随できない設計ドキュメントの陳腐化
- 新規メンバーのオンボーディングコストの高さ
- 「コードを書いた人に聞かなければわからない」状態の解消

wikigen はコードから直接ドキュメントを生成することで、常に最新のソースコードに基づいた正確なドキュメントを提供する。

## 技術スタック

### 言語・ランタイム

| 項目 | 詳細 |
|------|------|
| 言語 | Go |
| モジュール名 | `wikigen` |
| 最小Go要件 | Go 1.22+ |
| 宣言Goバージョン | Go 1.25.7 |
| 外部依存ライブラリ | なし（ゼロ依存） |

Sources: [go.mod:1-3]()

### 外部ツール依存

| ツール | 用途 | 備考 |
|--------|------|------|
| `git` | リポジトリクローン・更新 | SSH鍵またはPATが必要 |
| `claude` CLI | コード解析・ドキュメント生成 | Anthropic Claude Code |

### 標準ライブラリのみ使用

wikigen は Go 標準ライブラリのみを使用し、外部パッケージへの依存を持たない。

```go
import (
    "bytes"
    "encoding/json"
    "flag"
    "fmt"
    "log"
    "os"
    "os/exec"
    "path/filepath"
    "regexp"
    "strings"
    "sync"
    "sync/atomic"
    "time"
)
```

Sources: [main.go:3-17]()

## アーキテクチャ概要

### 従来アプローチとの比較

```flowchart TD
    subgraph 従来アプローチ
        A1[ソースコード] --> B1[埋め込みモデル]
        B1 --> C1[ベクトルDB]
        C1 --> D1[RAG検索]
        D1 --> E1[LLM生成]
        E1 --> F1[ドキュメント]
    end

    subgraph wikigen
        A2[ソースコード] --> B2[Claude Code]
        B2 --> C2[Read/Grep/Glob/Bash]
        C2 --> D2[直接コード解析]
        D2 --> E2[Write ツール]
        E2 --> F2[ドキュメント]
    end
```

### システム全体フロー

```flowchart TD
    CLI[wikigen CLI] --> VALIDATE[入力検証]
    VALIDATE --> CLONE[リポジトリクローン]
    CLONE --> STRUCTURE[構造決定フェーズ]
    STRUCTURE --> |Claude Code XML解析| PAGES[ページ一覧生成]
    PAGES --> HOME[Home.md / _Sidebar.md 生成]
    PAGES --> PARALLEL[並列ページ生成]
    PARALLEL --> |セマフォ制御| GEN1[ページ1生成]
    PARALLEL --> |セマフォ制御| GEN2[ページ2生成]
    PARALLEL --> |セマフォ制御| GEN3[ページN生成]
    GEN1 --> RETRY{成功?}
    GEN2 --> RETRY
    GEN3 --> RETRY
    RETRY --> |失敗| REGEN[最大3回リトライ]
    RETRY --> |成功| OUTPUT[wiki-output/]
    REGEN --> OUTPUT
    OUTPUT --> ERRORLOG[_errors.log]
```

### Claude Code 統合アーキテクチャ

```flowchart TD
    wikigen[wikigen バイナリ] --> |exec.Command| Claude[claude -p]
    Claude --> |--add-dir| REPO[リポジトリディレクトリ]
    Claude --> |--output-format text| STDOUT[標準出力]
    Claude --> |--dangerously-skip-permissions| TOOLS[ツール実行]

    TOOLS --> READ[Read ツール]
    TOOLS --> GREP[Grep ツール]
    TOOLS --> GLOB[Glob ツール]
    TOOLS --> BASH[Bash ツール]
    TOOLS --> WRITE[Write ツール]

    READ --> |ソースファイル読込| CODE[コードベース]
    GREP --> |パターン検索| CODE
    GLOB --> |ファイル探索| CODE
    BASH --> |git log 等| CODE
    WRITE --> |Markdown出力| WIKIDIR[wiki-output/]
```

Sources: [main.go:116-143]()

## 中核コンポーネント

### データ構造

wikigen が使用する主要なデータ構造を以下に示す。

```go
// WikiPage: 個別Wikiページの定義
type WikiPage struct {
    ID          string  // ページの一意識別子
    Title       string  // 表示タイトル
    Filename    string  // ファイル名（ハイフン区切り）
    Description string  // ページの説明
    Content     string  // 生成されたMarkdownコンテンツ
}

// RepoEntry: リポジトリエントリ（単体またはグループ）
type RepoEntry struct {
    Project string  // グループ名（空=単体）
    Repo    string  // owner/repo 形式
}

// Progress: リアルタイム進捗表示
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32
    current    map[string]string
}
```

Sources: [main.go:62-68, 72-75, 21-26]()

### JSON出力構造

```go
// WikiResult: JSON出力の最上位構造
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

// WikiPageResult: 個別ページの結果
type WikiPageResult struct {
    Title    string `json:"title"`
    Filename string `json:"filename"`
    Size     int    `json:"size"`
    Status   string `json:"status"`  // "ok", "failed", "pending"
}
```

Sources: [main.go:96-112]()

### 主要関数一覧

| 関数名 | 役割 | 行番号 |
|--------|------|--------|
| `main()` | エントリポイント、フラグ解析、並列実行制御 | 879-1055 |
| `generateWiki()` | 1プロジェクトのWiki生成オーケストレーション | 474-636 |
| `claudeCall()` | Claude CLIの実行ラッパー | 116-143 |
| `gitClone()` | リポジトリのクローン/更新 | 147-171 |
| `structurePrompt()` | 構造決定フェーズのプロンプト生成 | 183-273 |
| `pagePrompt()` | 個別ページ生成プロンプト生成 | 275-362 |
| `parsePages()` | XML構造レスポンスの解析 | 399-434 |
| `writeHomeAndSidebar()` | ナビゲーションファイル生成 | 638-665 |
| `retryFailedPages()` | 失敗ページの再生成 | 741-875 |
| `validateRepo()` | 入力バリデーション | 81-92 |

## ディレクトリ構造

### リポジトリ構成

```
wikigen/
├── main.go                          # アプリケーション本体（単一ファイル）
├── go.mod                           # Goモジュール定義（外部依存なし）
├── .env.example                     # 設定テンプレート
├── README.md                        # ユーザードキュメント（日英バイリンガル）
├── article.md                       # 技術解説記事（日本語）
├── repos.txt                        # バッチ処理用リポジトリリスト例
├── .claude/
│   └── skills/
│       └── wikigen/
│           └── SKILL.md             # Claude Codeスキル定義
└── .github/
    └── workflows/
        ├── wiki.yml                 # Wiki自動更新ワークフロー
        ├── release.yml              # リリースワークフロー
        ├── claude.yml               # Claude Codeレビューワークフロー
        └── claude-code-review.yml   # コードレビュー設定
```

### 出力ディレクトリ構造

wikigen が生成するファイルの配置を以下に示す。

```
wiki-output/
└── {project-name}/
    ├── Home.md              # ランディングページ（目次付き）
    ├── _Sidebar.md          # ナビゲーションサイドバー
    ├── System-Overview.md   # 個別Wikiページ
    ├── Architecture.md
    ├── API-Specification.md
    ├── ...（その他生成ページ）
    └── _errors.log          # エラーログ（エラー発生時のみ）
```

Sources: [main.go:638-665]()

## 主要機能

### ウィキ生成の2段階プロセス

```flowchart TD
    PHASE1[フェーズ1: 構造決定] --> ANALYZE[Claude Codeがコードベースを解析]
    ANALYZE --> XML[XML形式でページ構造を出力]
    XML --> PARSE[parsePages でXML解析]
    PARSE --> PAGELIST[WikiPage スライス生成]

    PHASE2[フェーズ2: コンテンツ生成] --> PAGELIST
    PAGELIST --> PARALLEL[並列ページ生成]
    PARALLEL --> CLAUDE[各ページに対してClaude Code実行]
    CLAUDE --> WRITE[Write ツールでMD直接出力]
```

### 入力バリデーション

セキュリティ上の理由から、リポジトリ名には厳密なバリデーションが適用される。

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

パストラバーサルおよびシェルインジェクションを防止するため、`..` とシェルメタ文字を明示的に拒否する。

Sources: [main.go:79-92]()

### 認証方式

```flowchart TD
    AUTH{認証方式} --> |GITHUB_TOKEN 設定あり| HTTPS[HTTPS + PAT]
    AUTH --> |GITHUB_TOKEN 設定なし| SSH[SSH認証]

    HTTPS --> |https://token@github.com/| CLONE1[git clone]
    SSH --> |git@github.com:owner/repo.git| CLONE2[git clone]

    CLONE1 --> SHALLOW[--depth=1 シャロークローン]
    CLONE2 --> SHALLOW
```

Sources: [main.go:147-171]()

### 並列処理

wikigen は2段階の並列処理を実装している。

```flowchart TD
    INPUT[リポジトリ一覧] --> REPOSEM[リポジトリセマフォ -p]
    REPOSEM --> |並列度N| WIKI1[Wiki生成1]
    REPOSEM --> |並列度N| WIKI2[Wiki生成2]
    REPOSEM --> |並列度N| WIKIN[Wiki生成N]

    WIKI1 --> PAGESEM[ページセマフォ -pp]
    PAGESEM --> |並列度M| PAGE1[ページ生成1]
    PAGESEM --> |並列度M| PAGE2[ページ生成2]
    PAGESEM --> |並列度M| PAGEN[ページ生成M]
```

Sources: [main.go:563-615]()

## 設定・環境変数

主要な設定項目を以下に示す。詳細は [Configuration and Environment Variables](Configuration-Guide) を参照のこと。

| CLIフラグ | 環境変数 | デフォルト | 説明 |
|-----------|----------|------------|------|
| `-f` | — | — | リポジトリリストファイルパス |
| `-token` | `GITHUB_TOKEN` | （空） | GitHub PAT（空の場合はSSH） |
| `-model` | `CLAUDE_MODEL` | （デフォルト） | Claudeモデル名 |
| `-o` | `WIKI_OUTPUT_DIR` | `./wiki-output` | 出力ディレクトリ |
| `-clone-dir` | `WIKI_CLONE_DIR` | `./.repos` | クローン先ディレクトリ |
| `-p` | `WIKI_PARALLEL` | 1 | リポジトリ並列数 |
| `-pp` | `WIKI_PAGE_PARALLEL` | 3 | ページ並列数 |
| `-lang` | `WIKI_LANGUAGE` | `ja` | 出力言語 |
| `-retry` | — | false | 失敗ページのみ再生成 |
| `-dry-run` | — | false | 構造決定のみ（生成スキップ） |
| `-json` | — | false | JSON形式で結果出力 |
| `-local` | — | — | ローカルディレクトリを使用 |

Sources: [main.go:879-950](), [.env.example:1-20]()

## 対応言語

wikigen は以下の言語でドキュメントを生成できる。

| コード | 言語 |
|--------|------|
| `ja` | 日本語（デフォルト） |
| `en` | English |
| `zh` | 簡体字中国語 |
| `zh-tw` | 繁体字中国語 |
| `es` | Español |
| `kr` | 한국어 |
| `vi` | Tiếng Việt |
| `pt-br` | Português (Brasil) |
| `fr` | Français |
| `ru` | Русский |

Sources: [main.go:183-273]()

## ドキュメント生成ポリシー

wikigen が生成するドキュメントには明確な方針が定められている。詳細は [Documentation Generation Policy](Documentation-Generation-Policy) を参照のこと。

```flowchart TD
    EVIDENCE{コード証拠の有無}
    EVIDENCE --> |コードから直接導出| FACTUAL[コードベース事実として生成]
    EVIDENCE --> |コードパターンから高確度推論| INFERRED[推論として生成]
    EVIDENCE --> |証拠なし| OMIT[生成しない]

    FACTUAL --> DOC[ドキュメント]
    INFERRED --> DOC
    OMIT --> SILENT[言及もしない]
```

| カテゴリ | 例 | 方針 |
|----------|-----|------|
| コードベース事実 | APIエンドポイント、DBスキーマ | 必ず生成 |
| 高確度推論 | 処理フロー、セキュリティ設計 | 生成 |
| 純粋な推測 | ビジネス要件、リスク評価 | 生成しない |

Sources: [main.go:183-244]()

## 関連ページ

- [Installation and Setup](Installation-and-Setup) — 前提条件、ビルド手順、設定ファイルのセットアップ
- [CLI Reference and Usage](CLI-Reference-and-Usage) — 全CLIフラグの詳細リファレンスと使用例
- [Architecture and Design](Architecture-and-Design) — システムアーキテクチャの詳細設計
- [Repository Analysis Process](Repository-Analysis-Process) — リポジトリクローンとコード解析の詳細
- [Wiki Generation Pipeline and Claude Integration](Wiki-Generation-Pipeline) — Claude Codeとの統合パイプライン詳細
- [Multi-Repository and Grouped Wiki Support](Multi-Repository-Support) — 複数リポジトリの統合Wiki生成
- [GitHub Wiki Integration and Deployment](GitHub-Wiki-Integration) — GitHub Wikiへの公開と自動化
- [Configuration and Environment Variables](Configuration-Guide) — 全設定オプションのリファレンス
- [Error Handling and Recovery](Error-Handling-and-Recovery) — エラーハンドリングと復旧手順
- [Authentication and Security](Authentication-and-Security) — 認証方式とセキュリティ設計
- [Output Format and File Structure](Output-Format-and-Structure) — 生成ファイルの構造と形式
- [Parallelism and Performance](Parallelism-and-Performance) — 並列処理アーキテクチャとパフォーマンス
- [JSON Output and Integration](JSON-Output-and-Integration) — JSON出力とCI/CD連携
- [Documentation Generation Policy](Documentation-Generation-Policy) — ドキュメント生成の哲学と方針
