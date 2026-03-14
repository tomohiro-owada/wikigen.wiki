# CLI-Reference-and-Usage

本ページは wikigen のコマンドラインインターフェース（CLI）に関する完全なリファレンスである。すべてのフラグ・オプション・使用パターンを網羅しており、単一リポジトリの生成からバッチ処理、ドライランモード、リトライ機構、JSON 出力、モデル選択に至るまでの操作方法を説明する。wikigen の全体的な設計思想については [System Overview](System-Overview) を、インストール手順については [Installation and Setup](Installation-and-Setup) を参照のこと。また、設定ファイルおよび環境変数の詳細は [Configuration and Environment Variables](Configuration-Guide) で説明している。

wikigen は単一の Go バイナリとして提供され、すべての操作はコマンドラインフラグで制御される。フラグはコマンドライン引数として渡す方法と、環境変数（または `.env` ファイル）で設定する方法の 2 通りがある。コマンドラインフラグは環境変数より優先される。

## 基本的な使用方法

### コマンド構文

```
wikigen [flags] [owner/repo ...]
wikigen -f repos.txt [flags]
wikigen -retry [flags]
```

引数なしで実行した場合、または有効なリポジトリが指定されなかった場合は、使用方法が標準エラー出力に表示される。

Sources: [main.go:977-989]()

```
Usage: wikigen [flags] owner/repo [owner/repo2 ...]
       wikigen -f repos.txt

repos.txt format:
  owner/repo                    # standalone wiki
  project:owner/repo1           # grouped into one wiki
  project:owner/repo2

Prerequisites: git, claude CLI (authenticated)
```

### 基本的な実行例

```bash
# 単一リポジトリのウィキを生成する
./wikigen owner/repo

# 複数リポジトリを引数で指定する
./wikigen owner/repo1 owner/repo2

# ファイルからリポジトリリストを読み込む
./wikigen -f repos.txt
```

## フラグ一覧

### 全フラグの参照表

以下のフラグはすべて `main.go` の `main()` 関数内で `flag` パッケージを用いて定義されている。

Sources: [main.go:900-914]()

| フラグ | 型 | デフォルト値 | 対応環境変数 | 説明 |
|--------|-----|-------------|--------------|------|
| `-retry` | bool | `false` | なし | 既存の wiki-output 内の失敗ページのみを再生成する |
| `-dry-run` | bool | `false` | なし | 構造決定のみを行い、ページの本文を生成しない |
| `-json` | bool | `false` | なし | 結果を JSON 形式で標準出力に出力する |
| `-local` | string | `""` | なし | git clone をスキップし、ローカルディレクトリを使用する |
| `-f` | string | `""` | なし | リポジトリリストを含むファイルのパス（1 行 1 エントリ） |
| `-r` | string | `""` | なし | カンマ区切りのリポジトリリスト |
| `-token` | string | `$GITHUB_TOKEN` | `GITHUB_TOKEN` | GitHub PAT（空文字列の場合は SSH 認証） |
| `-model` | string | `""` | `CLAUDE_MODEL` | Claude モデル名（例: `haiku`, `sonnet`, `opus`） |
| `-lang` | string | `"ja"` | `WIKI_LANGUAGE` | 出力言語コード |
| `-o` | string | `"./wiki-output"` | `WIKI_OUTPUT_DIR` | 出力ディレクトリのパス |
| `-clone-dir` | string | `"./.repos"` | `WIKI_CLONE_DIR` | リポジトリのクローン先ディレクトリ |
| `-claude` | string | `"claude"` | なし | claude バイナリのパス |
| `-p` | int | `1` | `WIKI_PARALLEL` | プロジェクト（リポジトリ）単位の並列数 |
| `-pp` | int | `3` | `WIKI_PAGE_PARALLEL` | プロジェクト内のページ単位の並列数 |
| `-log` | string | `""` | なし | ログファイルのパス（省略時は標準エラー出力） |

### フラグの優先順位

```mermaid
flowchart TD
    A[コマンドライン引数] --> D[有効な設定値]
    B[環境変数] --> E{コマンドライン引数あり?}
    C[.envファイル] --> B
    E -->|Yes| A
    E -->|No| B
```

コマンドラインフラグが明示的に指定された場合、対応する環境変数の値より優先される。Sources: [main.go:906-913]()

## リポジトリ入力の指定方法

wikigen はリポジトリを 3 つの方法で受け取ることができる。複数の方法を同時に使用した場合、それらの結果は結合される。

### 1. 位置引数による指定

コマンドラインの末尾に `owner/repo` 形式で指定する。

```bash
./wikigen anthropics/claude-code golang/go
```

複数の引数がある場合、内部的にカンマ区切りの文字列として結合される。Sources: [main.go:917-919]()

### 2. `-r` フラグによるカンマ区切り指定

```bash
./wikigen -r "owner/repo1,owner/repo2,myproject:owner/repo3"
```

### 3. `-f` フラグによるファイル指定

1 行に 1 エントリ形式のテキストファイルを指定する。

```bash
./wikigen -f repos.txt
```

**repos.txt の書式:**

```
# コメント行（# で始まる行は無視される）

# スタンドアロンウィキ（リポジトリごとに個別のウィキを生成）
owner/repo1
owner/repo2

# グループ化されたウィキ（複数リポジトリを1つのウィキにまとめる）
myproject:owner/frontend-repo
myproject:owner/backend-repo
myproject:owner/shared-lib
```

Sources: [main.go:941-954]()

グループ化構文（`project:owner/repo`）の詳細については [Multi-Repository and Grouped Wiki Support](Multi-Repository-Support) を参照のこと。

## 入力バリデーション

wikigen はリポジトリ名に対して以下の検証を行い、パストラバーサルやシェルインジェクションを防止する。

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

| 検証ルール | 対象文字列 | エラー内容 |
|-----------|----------|-----------|
| フォーマット検証 | 英数字・`.`・`_`・`-` 以外 | `invalid repo format` |
| パストラバーサル | `..` を含む | `path traversal detected` |
| シェルインジェクション | `;&\|`$(){}[]!~` を含む | `invalid characters in repo` |

セキュリティ設計の詳細は [Authentication and Security](Authentication-and-Security) を参照のこと。

## ドライランモード（`-dry-run`）

`-dry-run` フラグを指定すると、ウィキの構造（ページリスト）の決定のみを行い、各ページの本文生成をスキップする。構造が正しく生成されるかを事前に確認する際に使用する。

```bash
./wikigen -dry-run -f repos.txt
```

```mermaid
flowchart TD
    A[起動] --> B[リポジトリ解析]
    B --> C[構造決定フェーズ]
    C --> D{dry-runモード?}
    D -->|Yes| E[ページ一覧を表示して終了]
    D -->|No| F[ページ本文の生成フェーズ]
    F --> G[ファイル書き出し]
```

Sources: [main.go:901](), [main.go:992-994]()

ドライランモード時のプログレス表示には `, dry-run` というラベルが付加される。

## リトライ機構（`-retry`）

`-retry` フラグを指定すると、通常の生成フローをスキップし、既存の出力ディレクトリ内で失敗したページのみを再生成する。

```bash
./wikigen -retry
./wikigen -retry -model sonnet -pp 5
```

```mermaid
flowchart TD
    A[wikigen -retry] --> B[出力ディレクトリをスキャン]
    B --> C{_errors.logを検索}
    C -->|発見| D[失敗ページを特定]
    C -->|なし| E[何もしない]
    D --> F[最大3回まで再試行]
    F --> G{成功?}
    G -->|Yes| H[ページファイル更新]
    G -->|No| I[エラー継続記録]
    H --> J[完了]
    I --> J
```

リトライモードでは、`-f`・`-r` などのリポジトリ指定フラグは使用されない。`-model`・`-lang`・`-o`・`-pp` などのフラグは引き続き有効である。

Sources: [main.go:900](), [main.go:936-939]()

エラーハンドリングとリトライの詳細については [Error Handling and Recovery](Error-Handling-and-Recovery) を参照のこと。

## JSON 出力モード（`-json`）

`-json` フラグを指定すると、ウィキ生成の結果を JSON 形式で標準出力に書き出す。スクリプトや CI/CD パイプラインからの機械的な結果取得に使用する。

```bash
./wikigen -json -f repos.txt
```

Sources: [main.go:1044-1047]()

### JSON 出力の構造

Sources: [main.go:96-112]()

```json
[
  {
    "project": "myproject",
    "repos": ["owner/repo1", "owner/repo2"],
    "output_dir": "./wiki-output/myproject",
    "pages": [
      {
        "title": "System Overview",
        "filename": "System-Overview.md",
        "size": 4096,
        "status": "success"
      }
    ],
    "total_pages": 12,
    "failed": 0,
    "duration": "3m42s",
    "status": "success"
  }
]
```

### WikiResult フィールド一覧

| フィールド | 型 | 説明 |
|-----------|-----|------|
| `project` | string | プロジェクト名（またはリポジトリ名） |
| `repos` | []string | 処理対象のリポジトリリスト |
| `output_dir` | string | 出力ディレクトリのパス |
| `pages` | []WikiPageResult | 各ページの結果 |
| `total_pages` | int | ページの総数 |
| `failed` | int | 失敗したページの数 |
| `duration` | string | 処理にかかった時間 |
| `status` | string | 全体ステータス（`success` / `error`） |

### WikiPageResult フィールド一覧

| フィールド | 型 | 説明 |
|-----------|-----|------|
| `title` | string | ページのタイトル |
| `filename` | string | 出力ファイル名 |
| `size` | int | ファイルサイズ（バイト） |
| `status` | string | ページのステータス（`success` / `failed` / `pending`） |

### jq による JSON 結果の活用例

```bash
# 失敗ページ数を確認する
./wikigen -json -f repos.txt | jq '.[].failed'

# 全ページのファイル名を一覧表示する
./wikigen -json -f repos.txt | jq -r '.[].pages[].filename'

# ステータスが failed のページのみ抽出する
./wikigen -json -f repos.txt | jq '[.[].pages[] | select(.status == "failed")]'
```

JSON 出力の詳細は [JSON Output and Integration](JSON-Output-and-Integration) を参照のこと。

## モデル選択（`-model`）

`-model` フラグで使用する Claude モデルを指定する。省略した場合は Claude CLI のデフォルトモデルが使用される。

```bash
# Haiku モデルを使用する（高速・低コスト）
./wikigen -model haiku -f repos.txt

# Sonnet モデルを使用する
./wikigen -model sonnet -f repos.txt

# Opus モデルを使用する（高精度）
./wikigen -model opus -f repos.txt
```

Sources: [main.go:907]()

内部的には claude CLI の `--model` フラグに渡される。Sources: [main.go:116-119]()

```go
func claudeCall(claudePath, model string, ...) (string, error) {
    args := []string{"-p", "--output-format", "text", "--dangerously-skip-permissions"}
    if model != "" {
        args = append(args, "--model", model)
    }
    ...
}
```

## 言語設定（`-lang`）

`-lang` フラグで出力ウィキの言語を指定する。デフォルトは `ja`（日本語）である。

Sources: [main.go:364-376]()

| 言語コード | 言語名 |
|-----------|--------|
| `ja` | Japanese（日本語）※デフォルト |
| `en` | English |
| `zh` | Mandarin Chinese（中文） |
| `zh-tw` | Traditional Chinese（繁體中文） |
| `es` | Spanish（Español） |
| `kr` | Korean（한국어） |
| `vi` | Vietnamese（Tiếng Việt） |
| `pt-br` | Brazilian Portuguese（Português Brasileiro） |
| `fr` | Français（French） |
| `ru` | Русский（Russian） |

```bash
# 英語でウィキを生成する
./wikigen -lang en -f repos.txt

# 中国語（簡体字）でウィキを生成する
./wikigen -lang zh owner/repo
```

## 並列処理オプション（`-p`・`-pp`）

wikigen はリポジトリレベルとページレベルの 2 段階の並列処理をサポートする。

Sources: [main.go:912-913](), [main.go:1005-1007]()

```bash
# 最大 3 プロジェクトを同時処理し、各プロジェクトで最大 5 ページを同時生成する
./wikigen -p 3 -pp 5 -f repos.txt
```

```mermaid
flowchart TD
    A[タスクリスト] --> B[セマフォ -p]
    B --> C[プロジェクト1処理]
    B --> D[プロジェクト2処理]
    B --> E[プロジェクト3処理]
    C --> F[ページセマフォ -pp]
    D --> G[ページセマフォ -pp]
    E --> H[ページセマフォ -pp]
    F --> I[ページ1]
    F --> J[ページ2]
    F --> K[ページ3]
```

| フラグ | 推奨値 | 注意事項 |
|--------|--------|---------|
| `-p` | 1〜5 | Claude API のレート制限に注意 |
| `-pp` | 3〜10 | 大きくするほど生成速度が向上するが API 負荷も増大 |

並列処理の詳細については [Parallelism and Performance](Parallelism-and-Performance) を参照のこと。

## ローカルディレクトリの使用（`-local`）

`-local` フラグを指定すると、git clone をスキップし、指定したローカルディレクトリをリポジトリとして使用する。

```bash
# ローカルディレクトリを指定してウィキを生成する
./wikigen -local /path/to/local/repo owner/repo
```

Sources: [main.go:903]()

このフラグはリポジトリが既にローカルに存在する場合や、プライベートな環境でテストを行う場合に有用である。

## 出力ディレクトリの設定（`-o`・`-clone-dir`）

```bash
# カスタム出力ディレクトリを指定する
./wikigen -o /var/wikis -f repos.txt

# カスタムクローンディレクトリを指定する
./wikigen -clone-dir /tmp/repos -f repos.txt

# 両方を指定する
./wikigen -o /var/wikis -clone-dir /tmp/repos -f repos.txt
```

Sources: [main.go:909-910]()

出力ファイルの構造については [Output Format and File Structure](Output-Format-and-Structure) を参照のこと。

## ログ設定（`-log`）

`-log` フラグでログの出力先ファイルを指定する。省略した場合は標準エラー出力に書き出される。

```bash
./wikigen -log /var/log/wikigen.log -f repos.txt
```

Sources: [main.go:914](), [main.go:921-928]()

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

ログファイルは追記モード（`O_APPEND`）で開かれるため、既存のログを上書きせずに追記する。

## Claude バイナリのパス（`-claude`）

`-claude` フラグで claude CLI バイナリのカスタムパスを指定する。デフォルトでは `PATH` 上の `claude` を使用する。

```bash
./wikigen -claude /usr/local/bin/claude -f repos.txt
```

起動時に `exec.LookPath` で claude バイナリの存在を確認し、見つからない場合はエラーを表示して終了する。Sources: [main.go:930-933]()

## 実用的な使用例

### シナリオ 1: 初めて単一リポジトリのウィキを生成する

```bash
./wikigen owner/my-project
```

### シナリオ 2: 複数のマイクロサービスを 1 つのウィキにまとめる

```
# repos.txt
myapp:owner/frontend
myapp:owner/backend
myapp:owner/infrastructure
```

```bash
./wikigen -f repos.txt -p 1 -pp 5 -lang en
```

### シナリオ 3: CI/CD パイプラインでの自動生成

```bash
./wikigen -json -f repos.txt -model haiku | tee wiki-result.json
# 失敗数を確認する
FAILED=$(jq '[.[].failed] | add' wiki-result.json)
if [ "$FAILED" -gt 0 ]; then
  echo "Warning: $FAILED pages failed"
  exit 1
fi
```

### シナリオ 4: 構造の事前確認

```bash
# まず dry-run で構造を確認する
./wikigen -dry-run -f repos.txt

# 問題なければ本番生成を実行する
./wikigen -f repos.txt
```

### シナリオ 5: 失敗ページのリカバリ

```bash
# 最初の生成が完了した後、失敗ページのみを再試行する
./wikigen -retry -model opus -pp 3
```

### シナリオ 6: 大規模バッチ処理

```bash
./wikigen -f repos.txt \
  -p 3 \
  -pp 8 \
  -model haiku \
  -lang ja \
  -o ./output \
  -clone-dir ./repos \
  -log wikigen.log \
  -json > results.json
```

## 全体的な処理フロー

```mermaid
flowchart TD
    A[起動] --> B[.envファイル読み込み]
    B --> C[CLIフラグ解析]
    C --> D{retryフラグ?}
    D -->|Yes| E[retryFailedPages実行]
    E --> Z[終了]
    D -->|No| F[リポジトリリスト収集]
    F --> G[parseRepoListでタスク生成]
    G --> H{タスクあり?}
    H -->|No| I[使用方法表示して終了]
    H -->|Yes| J[プログレス初期化]
    J --> K[セマフォで並列実行]
    K --> L[generateWiki呼び出し]
    L --> M{dry-runモード?}
    M -->|Yes| N[構造決定のみ]
    M -->|No| O[ページ生成]
    N --> P[結果集計]
    O --> P
    P --> Q{jsonフラグ?}
    Q -->|Yes| R[JSON出力]
    Q -->|No| S[サマリー表示]
    R --> Z
    S --> Z
```

Sources: [main.go:879-1055]()

## 関連ページ

- [System Overview](System-Overview) — wikigen の全体像と設計思想
- [Installation and Setup](Installation-and-Setup) — インストールとセットアップ手順
- [Configuration and Environment Variables](Configuration-Guide) — 環境変数と設定ファイルの詳細
- [Repository Analysis Process](Repository-Analysis-Process) — リポジトリ解析プロセスの詳細
- [Multi-Repository and Grouped Wiki Support](Multi-Repository-Support) — マルチリポジトリ対応の詳細
- [Error Handling and Recovery](Error-Handling-and-Recovery) — エラー処理とリカバリ手順
- [JSON Output and Integration](JSON-Output-and-Integration) — JSON 出力の詳細と活用方法
- [Parallelism and Performance](Parallelism-and-Performance) — 並列処理とパフォーマンス
- [Authentication and Security](Authentication-and-Security) — 認証とセキュリティ設計
- [GitHub Wiki Integration and Deployment](GitHub-Wiki-Integration) — GitHub Wiki へのデプロイ方法
