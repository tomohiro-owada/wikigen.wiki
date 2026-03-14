# JSON-Output-and-Integration

wikigenは、通常の人間可読な進捗表示に加え、`-json`フラグを使用することで構造化されたJSON形式で結果を出力する機能を提供する。このJSON出力モードは、CI/CDパイプラインへの組み込み、シェルスクリプトによる自動処理、外部ツールとの連携など、プログラム的な統合を目的として設計されている。本ページでは、JSON出力の構造、各フィールドの意味、ステータスコードの種類、および実践的な利用例を詳述する。

JSON出力の動作は[CLIリファレンスと使用方法](CLI-Reference-and-Usage)で説明されるフラグ体系の一部であり、出力されるファイル構造については[出力フォーマットとファイル構造](Output-Format-and-Structure)を、エラー処理との関係については[エラー処理とリカバリー](Error-Handling-and-Recovery)を参照されたい。

## JSON出力の有効化

### `-json`フラグ

`-json`フラグを指定することでJSON出力モードが有効になる。このフラグはブール型であり、デフォルト値は`false`である。

```bash
./wikigen -json owner/repo
./wikigen -json -f repos.txt
./wikigen -json -p 3 -pp 5 owner/repo1 owner/repo2
```

Sources: [main.go:902]()

### 標準出力と標準エラー出力の分離

JSON出力モードでは、構造化データは**標準出力（stdout）**に書き込まれ、進捗表示やログメッセージは**標準エラー出力（stderr）**に書き込まれる。この設計により、JSONデータと診断メッセージを明確に分離できる。

```bash
# stderrを破棄してJSONのみを取得
./wikigen -json owner/repo 2>/dev/null

# stderrをファイルに保存してJSONをパイプ処理
./wikigen -json -f repos.txt 2>wikigen.log | jq '.[] | .status'
```

通常モード（`-json`なし）では、完了メッセージは標準エラー出力に出力される。

```go
if outputJSON {
    enc := json.NewEncoder(os.Stdout)
    enc.SetIndent("", "  ")
    enc.Encode(results)
} else {
    fmt.Fprintf(os.Stderr, "\n\n✨ Done in %s — %d/%d succeeded\n", elapsed, len(tasks)-len(failed), len(tasks))
    // ...
}
```

Sources: [main.go:1044-1054]()

## JSON出力の構造

### データフロー概要

```mermaid
flowchart TD
    A[wikigenコマンド実行] --> B[-jsonフラグ確認]
    B --> C[generateWiki関数]
    C --> D[WikiResult初期化\nstatus: running]
    D --> E[リポジトリクローン]
    E --> F[Wiki構造決定]
    F --> G[WikiPageResult追加\nstatus: pending]
    G --> H{dryRunフラグ}
    H -->|true| I[status: dry-run\n処理終了]
    H -->|false| J[ページ生成並列実行]
    J --> K[ファイルサイズ検証\n200バイト基準]
    K --> L[status: ok / failed]
    L --> M[Failed数集計]
    M --> N[status: completed]
    N --> O[Duration設定]
    O --> P[JSON出力\nstdout]
```

### トップレベル構造

JSON出力のルートは`WikiResult`オブジェクトの配列である。複数のプロジェクトを処理した場合、配列の要素数は処理したプロジェクト数と等しくなる。

```json
[
  {
    "project": "...",
    "repos": [...],
    "output_dir": "...",
    "pages": [...],
    "total_pages": 0,
    "failed": 0,
    "duration": "...",
    "status": "..."
  }
]
```

Sources: [main.go:96-105]()

## WikiResultオブジェクト

### フィールド定義

`WikiResult`構造体は`main.go`の96〜105行目で定義されている。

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
```

Sources: [main.go:96-105]()

### フィールド詳細

| フィールド名 | 型 | JSONキー | 説明 |
|---|---|---|---|
| `Project` | `string` | `project` | プロジェクト名。単一リポジトリの場合はリポジトリ名、グループの場合はグループ名 |
| `Repos` | `[]string` | `repos` | 処理対象リポジトリのスラッグ一覧（`owner/repo`形式） |
| `OutputDir` | `string` | `output_dir` | Wikiファイルの出力先ディレクトリの絶対パス |
| `Pages` | `[]WikiPageResult` | `pages` | 各Wikiページの生成結果一覧 |
| `TotalPages` | `int` | `total_pages` | 生成対象として計画されたページの総数 |
| `Failed` | `int` | `failed` | 生成に失敗したページの数 |
| `Duration` | `string` | `duration` | 全処理の所要時間（例: `"45s"`, `"2m30s"`） |
| `Status` | `string` | `status` | プロジェクト全体のステータスコード |

Sources: [main.go:96-105]()

### WikiResultのステータスコード

`Status`フィールドは以下のいずれかの値をとる。

| ステータス値 | 説明 | 設定タイミング |
|---|---|---|
| `"running"` | 処理中の初期状態 | `generateWiki`関数呼び出し時（行478） |
| `"dry-run"` | `-dry-run`フラグ有効時。構造決定のみ実行 | ページ生成をスキップした場合（行557） |
| `"completed"` | 全ページの生成処理が完了 | `pageWg.Wait()`後（行631） |
| `"error"` | Wikiの生成処理全体が失敗 | `generateWiki`がエラーを返した場合（行1027） |

Sources: [main.go:478](), [main.go:557](), [main.go:631](), [main.go:1027]()

## WikiPageResultオブジェクト

### フィールド定義

`WikiPageResult`構造体は`main.go`の107〜112行目で定義されている。

```go
type WikiPageResult struct {
    Title    string `json:"title"`
    Filename string `json:"filename"`
    Size     int    `json:"size"`
    Status   string `json:"status"`
}
```

Sources: [main.go:107-112]()

### フィールド詳細

| フィールド名 | 型 | JSONキー | 説明 |
|---|---|---|---|
| `Title` | `string` | `title` | Wikiページのタイトル（例: `"System Overview"`） |
| `Filename` | `string` | `filename` | 出力ファイル名（拡張子なし。例: `"System-Overview"`） |
| `Size` | `int` | `size` | 生成されたMarkdownファイルのバイトサイズ |
| `Status` | `string` | `status` | ページ個別のステータスコード |

Sources: [main.go:107-112]()

### WikiPageResultのステータスコード

`Status`フィールドは以下のいずれかの値をとる。

| ステータス値 | 説明 | 判定基準 |
|---|---|---|
| `"pending"` | 生成待機中の初期状態 | 構造決定直後に設定（行551） |
| `"ok"` | ページ生成成功 | ファイルサイズが200バイト以上の場合（行626） |
| `"failed"` | ページ生成失敗 | ファイルが存在しない、またはサイズが200バイト未満（行622） |

ページの成否判定はファイルサイズの閾値（200バイト）を基準としており、最大3回の再試行後に判定される。

```go
fileInfo, err := os.Stat(filepath.Join(wikiDir, p.Filename+".md"))
if err != nil || fileInfo.Size() < 200 {
    result.Pages[i].Status = "failed"
    result.Pages[i].Size = 0
    failedCount++
} else {
    result.Pages[i].Status = "ok"
    result.Pages[i].Size = int(fileInfo.Size())
}
```

Sources: [main.go:620-628]()

## WikiPageResultの状態遷移

```mermaid
flowchart TD
    A[WikiPageResult作成] --> B["status: pending\n（構造決定直後）"]
    B --> C{dryRunモード}
    C -->|true| D[状態変化なし\npending のまま]
    C -->|false| E[Claude APIによるページ生成\n最大3回リトライ]
    E --> F{ファイルサイズ検証}
    F -->|"200バイト以上"| G["status: ok\nSize = 実ファイルサイズ"]
    F -->|"200バイト未満\nまたはエラー"| H["status: failed\nSize = 0"]
```

Sources: [main.go:549-628]()

## JSON出力例

### 単一リポジトリの正常完了例

```json
[
  {
    "project": "wikigen",
    "repos": [
      "tomohiro-owada/wikigen"
    ],
    "output_dir": "/home/user/wiki-output/wikigen",
    "pages": [
      {
        "title": "System Overview",
        "filename": "System-Overview",
        "size": 4821,
        "status": "ok"
      },
      {
        "title": "Installation and Setup",
        "filename": "Installation-and-Setup",
        "size": 3245,
        "status": "ok"
      },
      {
        "title": "CLI Reference and Usage",
        "filename": "CLI-Reference-and-Usage",
        "size": 0,
        "status": "failed"
      }
    ],
    "total_pages": 3,
    "failed": 1,
    "duration": "45s",
    "status": "completed"
  }
]
```

### ドライランモードの例

```json
[
  {
    "project": "myproject",
    "repos": ["owner/myproject"],
    "output_dir": "/home/user/wiki-output/myproject",
    "pages": [
      {
        "title": "Overview",
        "filename": "Overview",
        "size": 0,
        "status": "pending"
      }
    ],
    "total_pages": 5,
    "failed": 0,
    "duration": "10s",
    "status": "dry-run"
  }
]
```

### エラー状態の例

```json
[
  {
    "project": "invalid-repo",
    "repos": ["owner/invalid-repo"],
    "output_dir": "",
    "pages": null,
    "total_pages": 0,
    "failed": 0,
    "duration": "5s",
    "status": "error"
  }
]
```

## jqを使用したクエリ例

`jq`コマンドを使用してJSON出力を処理する実践的なクエリ例を示す。

### 基本的なクエリ

```bash
# プロジェクト名、総ページ数、ステータスを表示
./wikigen -json owner/repo 2>/dev/null | jq '.[] | .project, .total_pages, .status'

# 全プロジェクトのステータス一覧を取得
./wikigen -json -f repos.txt 2>/dev/null | jq '.[].status'

# 出力ディレクトリを一覧表示
./wikigen -json -f repos.txt 2>/dev/null | jq '.[].output_dir'
```

Sources: [README.md:190-191]()

### ページレベルのクエリ

```bash
# 失敗したページのタイトルを一覧表示
./wikigen -json owner/repo 2>/dev/null | \
  jq '.[] | .pages[] | select(.status == "failed") | .title'

# 正常生成されたページのファイル名を一覧表示
./wikigen -json owner/repo 2>/dev/null | \
  jq '.[] | .pages[] | select(.status == "ok") | .filename'

# ページサイズでソート（降順）
./wikigen -json owner/repo 2>/dev/null | \
  jq '.[] | .pages | sort_by(-.size)[] | {title, size}'
```

### 集計クエリ

```bash
# 成功・失敗の統計サマリー
./wikigen -json -f repos.txt 2>/dev/null | jq '
  .[] | {
    project: .project,
    succeeded: (.total_pages - .failed),
    failed: .failed,
    total: .total_pages,
    duration: .duration
  }'

# 失敗ページが存在するプロジェクトのみ抽出
./wikigen -json -f repos.txt 2>/dev/null | \
  jq '.[] | select(.failed > 0) | {project, failed, total_pages}'

# 全プロジェクトの失敗ページ合計数
./wikigen -json -f repos.txt 2>/dev/null | \
  jq '[.[].failed] | add'
```

### CI/CDでの終了コード制御

```bash
# 失敗ページが存在する場合にCI失敗とする
./wikigen -json owner/repo 2>/dev/null | \
  jq -e 'all(.[]; .failed == 0)' > /dev/null
echo "Exit code: $?"  # 失敗があれば1、全成功なら0
```

## CI/CDパイプラインへの統合

### データフロー

```mermaid
sequenceDiagram
    participant CI as CI/CDランナー
    participant WG as wikigen
    participant CL as Claude CLI
    participant GH as GitHub Wiki

    CI->>WG: wikigen -json -f repos.txt 2>ci.log
    WG->>CL: Claude API呼び出し（構造決定）
    CL-->>WG: Wiki構造（XML）
    WG->>CL: Claude API呼び出し（ページ生成）
    CL-->>WG: Markdownコンテンツ
    WG-->>CI: JSON結果（stdout）
    CI->>CI: jqで結果解析
    CI->>CI: 失敗ページ数を確認
    CI->>GH: wiki push（成功時のみ）
```

### GitHub Actionsでの使用例

```yaml
- name: Generate Wiki
  id: wikigen
  run: |
    RESULT=$(./wikigen -json owner/repo 2>wikigen.log)
    echo "result=$RESULT" >> $GITHUB_OUTPUT
    FAILED=$(echo "$RESULT" | jq '[.[].failed] | add')
    echo "failed_count=$FAILED" >> $GITHUB_OUTPUT

- name: Check Result
  run: |
    FAILED=${{ steps.wikigen.outputs.failed_count }}
    if [ "$FAILED" -gt 0 ]; then
      echo "::warning::$FAILED page(s) failed to generate"
    fi

- name: Deploy Wiki
  if: ${{ steps.wikigen.outputs.failed_count == '0' }}
  run: |
    # Wikiリポジトリへのプッシュ処理
    cd wiki-output/owner-repo
    git push origin main
```

GitHub Actionsワークフローの詳細については[GitHub Wiki統合とデプロイ](GitHub-Wiki-Integration)を参照されたい。

### シェルスクリプトでの統合例

```bash
#!/bin/bash
set -euo pipefail

# wikigenを実行してJSON結果を取得
RESULT=$(./wikigen -json -f repos.txt 2>/dev/null)

# 各プロジェクトの結果を確認
echo "$RESULT" | jq -r '.[] | "\(.project): \(.total_pages - .failed)/\(.total_pages) pages OK (\(.status))"'

# 失敗ページのリストを生成
FAILED_PAGES=$(echo "$RESULT" | jq -r '
  .[] |
  .project as $proj |
  .pages[] |
  select(.status == "failed") |
  "\($proj)/\(.filename)"
')

if [ -n "$FAILED_PAGES" ]; then
  echo "Failed pages:"
  echo "$FAILED_PAGES"
  exit 1
fi

echo "All pages generated successfully"
```

## 出力エンコーディングの詳細

### JSON整形

wikigenはJSON出力に2スペースインデントを適用する。これは`json.NewEncoder`の`SetIndent`メソッドにより実現される。

```go
enc := json.NewEncoder(os.Stdout)
enc.SetIndent("", "  ")
enc.Encode(results)
```

Sources: [main.go:1045-1047]()

### Durationフィールドの形式

`duration`フィールドはGo標準の`time.Duration.String()`形式で出力される。全プロジェクトの処理完了後、`time.Since(start).Round(time.Second)`で計算された値が全`WikiResult`に設定される。

```go
elapsed := time.Since(start).Round(time.Second)
for _, r := range results {
    r.Duration = elapsed.String()
}
```

一般的な値の例: `"30s"`, `"2m15s"`, `"1h5m30s"`

Sources: [main.go:1039-1042]()

### nullフィールドの扱い

`pages`フィールドは、エラーにより`generateWiki`が早期リターンした場合に`null`となる可能性がある。`jq`でこれを安全に処理するには以下のようにする。

```bash
# nullを空配列として扱う
./wikigen -json -f repos.txt 2>/dev/null | \
  jq '.[] | (.pages // []) | length'
```

## `-json`と他のフラグの組み合わせ

### 互換性のあるフラグ組み合わせ

```mermaid
flowchart TD
    A[-jsonフラグ] --> B[他のフラグと併用可能]
    B --> C[-f repos.txt\nバッチ処理]
    B --> D[-p N\nリポジトリ並列数]
    B --> E[-pp N\nページ並列数]
    B --> F[-dry-run\n構造確認のみ]
    B --> G[-retry\n失敗ページ再生成]
    B --> H[-lang\n言語指定]
    B --> I[-model\nモデル指定]
```

| フラグ組み合わせ | 動作 |
|---|---|
| `-json -dry-run` | ページ生成なし。`status: "dry-run"`、`pages[].status: "pending"` |
| `-json -retry` | 失敗ページのみ再生成。JSON出力は通常と同形式 |
| `-json -f repos.txt` | 複数プロジェクトを配列で出力 |
| `-json -p 3` | 並列処理。結果配列の順序は処理完了順 |

並列処理の詳細については[並列処理とパフォーマンス](Parallelism-and-Performance)を、リトライ機能については[エラー処理とリカバリー](Error-Handling-and-Recovery)を参照されたい。

## 関連ページ

- [CLIリファレンスと使用方法](CLI-Reference-and-Usage) — `-json`フラグを含む全コマンドラインオプションの詳細
- [エラー処理とリカバリー](Error-Handling-and-Recovery) — `status: "failed"`や`status: "error"`の発生条件と対処法
- [出力フォーマットとファイル構造](Output-Format-and-Structure) — JSON出力が参照するファイルやディレクトリの構造
- [GitHub Wiki統合とデプロイ](GitHub-Wiki-Integration) — JSON出力を活用したCI/CDワークフローの実装
- [並列処理とパフォーマンス](Parallelism-and-Performance) — JSON出力に影響する並列処理の仕組み
- [マルチリポジトリとグループWikiのサポート](Multi-Repository-Support) — 複数リポジトリ処理時のJSON配列構造
