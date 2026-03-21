# Progress-Tracking-Output-Modes

wikigenは、複数リポジトリのwiki生成を並列で処理する際、リアルタイムの進捗表示と多様な出力モードを提供する。本ページでは、`Progress`構造体の実装、ターミナルへのインライン進捗表示、JSONによる機械可読出力、ログファイル出力のそれぞれの仕組みを解説する。

進捗追跡は[並列処理・パフォーマンス](Parallel-Processing-Performance)の並列実行基盤と密接に連携し、JSON出力モードは[CLIの使い方・コマンド](CLI-Usage-Commands)の`-json`フラグによって有効化される。エラーログの詳細については[エラー処理・リトライ機構](Error-Handling-Retry-Mechanism)を参照のこと。

## Progress構造体

### 定義とフィールド

`Progress`構造体はプロジェクト単位の処理状況を集約し、スレッドセーフな方法でターミナルへ表示する。

```go
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32
    current    map[string]string
}
```

Sources: [main.go:21-26]()

| フィールド | 型 | 役割 |
|---|---|---|
| `mu` | `sync.Mutex` | `current`マップへの排他制御 |
| `totalItems` | `int` | 処理対象プロジェクトの総数（初期化時に確定） |
| `doneItems` | `int32` | 完了済みプロジェクトの件数（アトミック操作で更新） |
| `current` | `map[string]string` | プロジェクト名 → 現在の状態テキストのマッピング |

`doneItems`が`int32`でありアトミック操作を用いる理由は、ロックなしに高頻度で読み書きするためである。一方、`current`マップは構造体変更が伴うため`sync.Mutex`で保護する。

### 初期化

```go
func newProgress(total int) *Progress {
    return &Progress{totalItems: total, current: make(map[string]string)}
}
```

Sources: [main.go:28-30]()

`total`にはタスクスライスの要素数（全プロジェクト数）が渡される。

```go
progress := newProgress(len(tasks))
```

Sources: [main.go:1063]()

### メソッド一覧

```go
func (p *Progress) set(name, status string)
func (p *Progress) done(name string)
func (p *Progress) print()
```

Sources: [main.go:32-58]()

#### set

```go
func (p *Progress) set(name, status string) {
    p.mu.Lock()
    defer p.mu.Unlock()
    p.current[name] = status
    p.print()
}
```

Sources: [main.go:32-37]()

プロジェクト`name`の現在状態を`status`文字列に更新し、即座に`print()`を呼び出してターミナル表示を更新する。

#### done

```go
func (p *Progress) done(name string) {
    atomic.AddInt32(&p.doneItems, 1)
    p.mu.Lock()
    defer p.mu.Unlock()
    delete(p.current, name)
    p.print()
}
```

Sources: [main.go:39-45]()

プロジェクトの完了を記録する。アトミックにカウンタをインクリメントした後、`current`マップからエントリを削除して表示を更新する。

#### print

```go
func (p *Progress) print() {
    done := int(atomic.LoadInt32(&p.doneItems))
    pct := 0
    if p.totalItems > 0 {
        pct = done * 100 / p.totalItems
    }
    var parts []string
    for name, status := range p.current {
        parts = append(parts, fmt.Sprintf("%s %s", name, status))
    }
    fmt.Fprintf(os.Stderr, "\r\033[K[%d/%d %d%%] %s", done, p.totalItems, pct, strings.Join(parts, " | "))
}
```

Sources: [main.go:47-58]()

`\r`（キャリッジリターン）でカーソルを行頭に戻し、`\033[K`（ANSIエスケープシーケンス）で行末までクリアした後、進捗行を上書きする。これにより、ターミナルが1行のインライン表示のまま更新され続ける。

### 状態遷移フロー

```mermaid
flowchart TD
    A[newProgress 初期化] --> B[タスクごとにgoroutine起動]
    B --> C[progress.set: クローン中]
    C --> D[progress.set: 構造決定中]
    D --> E[progress.set: ページ生成中]
    E --> F{全ページ完了?}
    F -- No --> E
    F -- Yes --> G[progress.done: プロジェクト完了]
    G --> H{全プロジェクト完了?}
    H -- No --> B
    H -- Yes --> I[最終サマリ出力]
```

## リアルタイム進捗表示

### ターミナル出力フォーマット

進捗行は常にstderrへ出力される。フォーマットは以下のとおり。

```
[完了数/総数 パーセント%] プロジェクトA 状態 | プロジェクトB 状態
```

例:

```
[1/3 33%] myrepo 📝 4/12 (33%) Architecture & Design | otherrepo 📥 cloning owner/repo...
```

複数プロジェクトが並列実行されている場合、` | `区切りで各プロジェクトの状態が並んで表示される。

### 進捗ステータスメッセージ一覧

| フェーズ | ステータス文字列 | ソース行 |
|---|---|---|
| ローカルディレクトリ使用 | `📂 using local <dirname>` | main.go:510, 520 |
| リモートリポジトリクローン | `📥 cloning <owner>/<repo>...` | main.go:539 |
| wiki構造の決定 | `📋 structure...` | main.go:556 |
| ページ生成中 | `📝 N/M (P%) <page title>` | main.go:608 |
| ページリトライ中 | `🔄 N/M <page title> (retry R)` | main.go:616 |

Sources: [main.go:510-616]()

### プロジェクト内ページ進捗

ページ生成フェーズでは、プロジェクト全体の進捗（プロジェクト数ベース）とは別に、そのプロジェクト内でのページ進捗率も計算して表示する。

```go
pagePct := int(atomic.LoadInt32(&pageDone)) * 100 / len(allPages)
progress.set(projectName, fmt.Sprintf("📝 %d/%d (%d%%) %s",
    atomic.LoadInt32(&pageDone)+1, len(allPages), pagePct, page.Title))
```

Sources: [main.go:607-608]()

`pageDone`もアトミックカウンタであり、ページ生成goroutineが完了するたびにインクリメントされる（main.go:643）。

### 二重パーセント表示の関係

```mermaid
flowchart TD
    A["外側の進捗\n[完了プロジェクト/全プロジェクト N%]"] --> B["Progress.print()"]
    C["内側の進捗\n📝 完了ページ/全ページ (P%) タイトル"] --> D["progress.set()の引数"]
    D --> B
    B --> E["stderr 1行に統合して表示"]
```

外側のパーセントはプロジェクト単位（`doneItems / totalItems`）、内側のパーセントはページ単位（`pageDone / len(allPages)`）であり、`set()`の`status`引数として埋め込まれる。

## 完了時のサマリ出力

通常モード（`-json`なし）では、全タスク完了後に以下のサマリをstderrへ出力する。

```go
fmt.Fprintf(os.Stderr, "\n\n✨ Done in %s — %d/%d succeeded\n", elapsed, len(tasks)-len(failed), len(tasks))
if len(failed) > 0 {
    fmt.Fprintf(os.Stderr, "❌ Failed: %s\n", strings.Join(failed, ", "))
}
fmt.Fprintf(os.Stderr, "📁 Output: %s\n", outputDir)
```

Sources: [main.go:1107-1111]()

各プロジェクトの完了時にも個別の完了メッセージがstderrへ出力される。

```go
fmt.Fprintf(os.Stderr, "\n✅ [%s] %d pages in %s/\n", projectName, len(allPages)-failedCount, wikiDir)
```

Sources: [main.go:664]()

## JSON出力モード

### 有効化

`-json`フラグを指定すると、通常のサマリ出力の代わりに結果をJSON配列としてstdoutへ出力する。

```go
flag.BoolVar(&outputJSON, "json", false, "output results as JSON to stdout")
```

Sources: [main.go:939]()

進捗表示はJSONモードでも変わらずstderrへ出力されるため、JSONをパイプで受け取りながら進捗をターミナルで確認できる。

### WikiResult構造体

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

Sources: [main.go:117-126]()

| フィールド | 型 | 説明 |
|---|---|---|
| `project` | string | プロジェクト名（wiki名） |
| `repos` | []string | 処理対象リポジトリ識別子の配列 |
| `output_dir` | string | wiki出力ディレクトリの絶対パス |
| `pages` | []WikiPageResult | 各ページの結果配列 |
| `total_pages` | int | 計画されたページ総数 |
| `failed` | int | 失敗または不完全なページ数 |
| `duration` | string | 全プロジェクトの合計処理時間（例: `"45s"`） |
| `status` | string | `"running"` / `"completed"` / `"dry-run"` / `"error"` |

### WikiPageResult構造体

```go
type WikiPageResult struct {
    Title    string `json:"title"`
    Filename string `json:"filename"`
    Size     int    `json:"size"`
    Status   string `json:"status"`
}
```

Sources: [main.go:128-133]()

| フィールド | 型 | 説明 |
|---|---|---|
| `title` | string | ページタイトル |
| `filename` | string | ファイル名（拡張子なし） |
| `size` | int | 生成ファイルのバイトサイズ（失敗時は0） |
| `status` | string | `"pending"` / `"ok"` / `"failed"` |

### ページステータスの判定ロジック

生成完了後、ファイルサイズで最終ステータスを判定する。

```go
for i, p := range allPages {
    fileInfo, err := os.Stat(filepath.Join(wikiDir, p.Filename+".md"))
    if err != nil || fileInfo.Size() < 200 {
        result.Pages[i].Status = "failed"
        result.Pages[i].Size = 0
        failedCount++
    } else {
        result.Pages[i].Status = "ok"
        result.Pages[i].Size = int(fileInfo.Size())
    }
}
```

Sources: [main.go:650-660]()

200バイト未満のファイルは内容が不十分とみなして`"failed"`扱いとする。

### JSON出力の実装

```go
if outputJSON {
    enc := json.NewEncoder(os.Stdout)
    enc.SetIndent("", "  ")
    enc.Encode(results)
}
```

Sources: [main.go:1102-1105]()

インデント付き（2スペース）のJSONをstdoutへ出力する。`results`は全プロジェクトの`*WikiResult`ポインタのスライスであり、JSON配列として直列化される。

### JSON出力例

```json
[
  {
    "project": "myrepo",
    "repos": ["owner/myrepo"],
    "output_dir": "/path/to/wiki-output/myrepo",
    "pages": [
      {
        "title": "System Overview",
        "filename": "System-Overview",
        "size": 4523,
        "status": "ok"
      },
      {
        "title": "Architecture",
        "filename": "Architecture",
        "size": 0,
        "status": "failed"
      }
    ],
    "total_pages": 2,
    "failed": 1,
    "duration": "120s",
    "status": "completed"
  }
]
```

### WikiResultのライフサイクル

```mermaid
sequenceDiagram
    participant Main
    participant generateWiki
    participant Progress

    Main->>generateWiki: 呼び出し（goroutine）
    generateWiki->>generateWiki: result.Status = "running"
    generateWiki->>Progress: set(name, "📋 structure...")
    generateWiki->>generateWiki: result.TotalPages 設定
    generateWiki->>generateWiki: result.Pages 初期化（Status: "pending"）
    generateWiki->>Progress: set(name, "📝 N/M (P%) title")
    generateWiki->>generateWiki: ページ生成ループ
    generateWiki->>generateWiki: result.Pages[i].Status = "ok"/"failed"
    generateWiki->>generateWiki: result.Status = "completed"
    generateWiki->>Progress: done(name)
    generateWiki-->>Main: result 返却
    Main->>Main: results へ追加
    Main->>Main: r.Duration 設定（全完了後）
    Main->>Main: JSON出力 or サマリ出力
```

## ログファイル出力

### -logフラグ

```go
flag.StringVar(&logFile, "log", "", "log file path (default: stderr)")
```

Sources: [main.go:951]()

`-log <path>`を指定すると、Goの標準`log`パッケージの出力先をそのファイルに切り替える。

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

ファイルが存在する場合は追記モード（`O_APPEND`）で開く。ファイルが存在しない場合は新規作成する。

### エラーログ（_errors.log）

wiki出力ディレクトリ内に`_errors.log`ファイルを生成し、ページ生成の失敗情報を記録する。

```go
func appendError(dir, msg string) {
    errFile := filepath.Join(dir, "_errors.log")
    f, err := os.OpenFile(errFile, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
    if err != nil {
        return
    }
    defer f.Close()
    fmt.Fprintf(f, "[%s] %s\n", time.Now().Format("15:04:05"), msg)
}
```

Sources: [main.go:483-491]()

タイムスタンプは`[HH:MM:SS]`形式で記録される。ページ生成が最大リトライ回数（3回）を超えて失敗した場合に呼び出される。

```go
appendError(wikiDir, fmt.Sprintf("Page %d/%d: %s — failed after %d attempts",
    idx+1, len(allPages), page.Title, maxRetries))
```

Sources: [main.go:639]()

### ログ出力先の使い分け

```mermaid
flowchart TD
    A[エラー・イベント] --> B{種別}
    B -- ページ生成失敗 --> C["appendError()\n→ wiki出力Dir/_errors.log"]
    B -- プロジェクトエラー --> D["log.Printf()\n→ logFileまたはstderr"]
    B -- 進捗表示 --> E["fmt.Fprintf(os.Stderr)\n→ stderr（常時）"]
    B -- JSON結果 --> F["json.Encoder(os.Stdout)\n→ stdout（-jsonフラグ時）"]
    B -- 通常サマリ --> G["fmt.Fprintf(os.Stderr)\n→ stderr（-jsonなし）"]
```

| 出力先 | 内容 | 条件 |
|---|---|---|
| stderr | 進捗表示（インライン更新） | 常時 |
| stderr | 完了サマリ・エラーリスト | `-json`なし |
| stdout | JSON結果配列 | `-json`フラグ指定時 |
| `_errors.log` | ページ生成失敗の詳細 | 失敗発生時 |
| `-log`指定ファイル | `log.Printf`出力（プロジェクトエラー等） | `-log`フラグ指定時 |

## 全体的なデータフロー

```mermaid
flowchart TD
    A[main関数] --> B["newProgress(len(tasks))"]
    B --> C[goroutine: generateWiki]
    C --> D["progress.set(name, status)"]
    D --> E["Progress.print()\nstderrへ書き込み"]
    C --> F[WikiResult生成]
    F --> G["result.Status = 'completed'"]
    G --> H["progress.done(name)"]
    H --> E
    C --> I["appendError()\n_errors.log書き込み"]
    A --> J{wg.Wait完了}
    J --> K["r.Duration = elapsed"]
    K --> L{outputJSON?}
    L -- Yes --> M["json.Encode → stdout"]
    L -- No --> N["サマリ → stderr"]
```

Sources: [main.go:1063-1112]()

## 関連ページ

- [CLIの使い方・コマンド](CLI-Usage-Commands) — `-json`、`-log`、`-dry-run`フラグの詳細
- [並列処理・パフォーマンス](Parallel-Processing-Performance) — `-p`/`-pp`フラグと並列実行制御
- [エラー処理・リトライ機構](Error-Handling-Retry-Mechanism) — `_errors.log`の構造とリトライロジック
- [アーキテクチャ・設計](Architecture-Design) — システム全体の処理パイプライン
- [wiki生成の処理フロー](Wiki-Generation-Processing-Flow) — フェーズ1・フェーズ2の詳細とProgressとの連携
