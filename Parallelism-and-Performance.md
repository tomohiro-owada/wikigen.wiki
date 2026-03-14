# Parallelism-and-Performance

wikigen は、複数のリポジトリを同時処理する「リポジトリレベルの並列処理」と、1プロジェクト内の複数ページを同時生成する「ページレベルの並列処理」という2階層の並列処理アーキテクチャを採用している。本ページでは、これらの並列処理の実装詳細、セマフォによる同時実行数制御、進捗追跡の仕組み、およびパフォーマンスに関する考慮事項を説明する。全体的なシステム構成については [Architecture and Design](Architecture-and-Design) を、設定オプションの詳細については [Configuration and Environment Variables](Configuration-Guide) を参照のこと。

## 2階層並列処理モデル

wikigen の並列処理は2段階に分かれており、それぞれ独立したセマフォで制御される。

```
リポジトリレベル (-p / WIKI_PARALLEL)
    └── ページレベル (-pp / WIKI_PAGE_PARALLEL)
            └── リトライロジック (最大3回)
```

Sources: [main.go:563-615](), [main.go:1005-1037]()

```mermaid
flowchart TD
    A[タスクリスト構築] --> B[リポジトリセマフォ取得]
    B --> C{空きスロットあり?}
    C -->|あり| D[generateWiki呼び出し]
    C -->|なし| B
    D --> E[ページセマフォ取得]
    E --> F{空きスロットあり?}
    F -->|あり| G[ページ生成goroutine]
    F -->|なし| E
    G --> H{生成成功?}
    H -->|成功| I[ページ完了]
    H -->|失敗| J{リトライ残り?}
    J -->|あり| G
    J -->|なし| K[エラーログ記録]
    I --> L[セマフォ解放]
    K --> L
    L --> M{全ページ完了?}
    M -->|完了| N[pageWg.Wait]
    M -->|未完了| E
    N --> O[セマフォ解放]
    O --> P{全タスク完了?}
    P -->|完了| Q[wg.Wait]
    P -->|未完了| B
```

---

## リポジトリレベルの並列処理

### タスクリストの構築

`main()` 関数では、スタンドアロンリポジトリとグループ化プロジェクトの両方を統一した `task` 構造体にまとめる。

```go
type task struct {
    name  string
    repos []string
}
var tasks []task

for _, entry := range standalone {
    parts := strings.Split(entry.Repo, "/")
    name := entry.Repo
    if len(parts) >= 2 {
        name = parts[len(parts)-1]
    }
    tasks = append(tasks, task{name: name, repos: []string{entry.Repo}})
}
for project, repoList := range groups {
    tasks = append(tasks, task{name: project, repos: repoList})
}
```

Sources: [main.go:958-975]()

### セマフォによる同時実行制御

バッファ付きチャネルをセマフォとして使用し、同時に処理するリポジトリ数を `-p` フラグ（または `WIKI_PARALLEL` 環境変数）の値に制限する。

```go
progress := newProgress(len(tasks))
sem := make(chan struct{}, parallel)
var wg sync.WaitGroup
var mu sync.Mutex
var failed []string
var results []*WikiResult
start := time.Now()

for _, t := range tasks {
    wg.Add(1)
    sem <- struct{}{}     // セマフォ取得（空きがなければブロック）
    go func(t task) {
        defer wg.Done()
        defer func() { <-sem }()  // セマフォ解放

        result, err := generateWiki(claudePath, model, t.name, t.repos, token,
            language, outputDir, cloneDir, pageParallel, dryRun, localDir, progress)
        mu.Lock()
        if err != nil {
            log.Printf("[%s] ❌ %v", t.name, err)
            progress.done(t.name)
            failed = append(failed, t.name)
        }
        if result != nil {
            results = append(results, result)
        }
        mu.Unlock()
    }(t)
}

wg.Wait()
```

Sources: [main.go:1005-1037]()

**実装のポイント：**
- `make(chan struct{}, parallel)` でバッファ付きチャネルを生成
- `sem <- struct{}{}` でスロット取得（満杯時はブロック）
- `defer func() { <-sem }()` でスロット解放を保証
- `sync.WaitGroup` で全goroutineの完了を待機
- `sync.Mutex` で `results` と `failed` スライスへの安全なアクセスを保証

---

## ページレベルの並列処理

### 同時ページ生成

`generateWiki()` 関数内で、ページ生成ループにも同一のセマフォパターンを適用する。`-pp` フラグ（または `WIKI_PAGE_PARALLEL` 環境変数）で同時生成ページ数を制限する。

```go
// Step 2: Generate pages with parallelism
var pageDone int32
pageSem := make(chan struct{}, pageParallel)
var pageWg sync.WaitGroup

for i := range allPages {
    pageWg.Add(1)
    pageSem <- struct{}{}
    go func(idx int) {
        defer pageWg.Done()
        defer func() { <-pageSem }()

        page := &allPages[idx]
        pagePct := int(atomic.LoadInt32(&pageDone)) * 100 / len(allPages)
        progress.set(projectName, fmt.Sprintf("📝 %d/%d (%d%%) %s",
            atomic.LoadInt32(&pageDone)+1, len(allPages), pagePct, page.Title))

        filename := filepath.Join(wikiDir, page.Filename+".md")
        maxRetries := 3
        var success bool

        for attempt := 1; attempt <= maxRetries; attempt++ {
            if attempt > 1 {
                progress.set(projectName, fmt.Sprintf("🔄 %d/%d %s (retry %d)",
                    idx+1, len(allPages), page.Title, attempt))
            }
            os.Remove(filename)
            _, err := claudeCall(claudePath, model, repoDirs, "",
                pagePrompt(*page, allPages, projectName, repos, language), wikiDir)
            if err != nil {
                continue
            }
            written, readErr := os.ReadFile(filename)
            if readErr == nil && len(written) > 100 {
                page.Content = string(written)
                success = true
                break
            }
        }

        if !success {
            appendError(wikiDir, fmt.Sprintf("Page %d/%d: %s — failed after %d attempts",
                idx+1, len(allPages), page.Title, maxRetries))
            os.WriteFile(filename, []byte(fmt.Sprintf(
                "# %s\n\n*Content generation failed after %d attempts*\n",
                page.Title, maxRetries)), 0644)
        }
        atomic.AddInt32(&pageDone, 1)
    }(i)
}
pageWg.Wait()
```

Sources: [main.go:563-615]()

### リトライロジックとの統合

ページ生成goroutine内には最大3回のリトライが組み込まれている。これにより、一時的なClaude CLI応答エラーや出力が短すぎる場合（100バイト未満）を自動的にリカバリする。詳細は [Error Handling and Recovery](Error-Handling-and-Recovery) を参照のこと。

```mermaid
sequenceDiagram
    participant M as メインgoroutine
    participant S as pageSem
    participant G as ページgoroutine
    participant C as Claude CLI

    M->>S: pageSem <- struct{}{}（取得）
    S-->>M: スロット確保
    M->>G: go func(idx)
    G->>C: claudeCall（1回目）
    C-->>G: 結果
    alt 成功（>100バイト）
        G-->>G: success = true
    else 失敗
        G->>C: claudeCall（2回目リトライ）
        C-->>G: 結果
        alt 成功
            G-->>G: success = true
        else 失敗
            G->>C: claudeCall（3回目リトライ）
            C-->>G: 結果
        end
    end
    G->>S: <-pageSem（解放）
    G->>M: pageWg.Done()
```

---

## 進捗追跡システム

### Progress 構造体

`Progress` 構造体はスレッドセーフな進捗表示を実現するため、`sync.Mutex` と `sync/atomic` を組み合わせて使用する。

```go
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32
    current    map[string]string
}

func newProgress(total int) *Progress {
    return &Progress{totalItems: total, current: make(map[string]string)}
}

func (p *Progress) set(name, status string) {
    p.mu.Lock()
    defer p.mu.Unlock()
    p.current[name] = status
    p.print()
}

func (p *Progress) done(name string) {
    atomic.AddInt32(&p.doneItems, 1)
    p.mu.Lock()
    defer p.mu.Unlock()
    delete(p.current, name)
    p.print()
}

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
    fmt.Fprintf(os.Stderr, "\r\033[K[%d/%d %d%%] %s",
        done, p.totalItems, pct, strings.Join(parts, " | "))
}
```

Sources: [main.go:19-58]()

### 同期プリミティブの役割分担

| プリミティブ | 用途 | 理由 |
|-------------|------|------|
| `sync.Mutex` (`mu`) | `current` マップの読み書き保護 | マップは並行アクセス非安全のため |
| `sync/atomic` | `doneItems` カウンタの更新・読み取り | ロックなしで高速なカウンタ操作が可能 |
| `sync.WaitGroup` | goroutine完了待機 | 全goroutine終了後に次の処理へ進む |
| バッファ付きチャネル | セマフォ（同時実行数制限） | 実装がシンプルでデッドロックリスクが低い |

Sources: [main.go:14-16](), [main.go:21-26](), [main.go:39-45](), [main.go:47-58]()

### 進捗表示の形式

実行中は標準エラー出力にリアルタイムで進捗が表示される。

```
[2/5 40%] myproject 📝 3/12 (25%) Installation Guide | other-repo 📝 1/8 (12%) Overview
```

- `[done/total pct%]`：リポジトリレベルの完了状況
- プロジェクト名とページ生成状況をパイプ区切りで並列表示
- `\r\033[K` によるインライン上書き表示（ターミナルをスクロールしない）

---

## 並列処理の設定オプション

### CLIフラグと環境変数

| CLIフラグ | 環境変数 | デフォルト | 説明 |
|----------|---------|-----------|------|
| `-p` | `WIKI_PARALLEL` | `1` | 同時処理するリポジトリ/プロジェクト数 |
| `-pp` | `WIKI_PAGE_PARALLEL` | `3` | 1プロジェクトあたりの同時ページ生成数 |

Sources: [main.go:912-913]()

CLIフラグは環境変数より優先される。`envOrDefaultInt()` 関数により、環境変数が未設定の場合はデフォルト値が使用される。

### 起動時の表示

処理開始時に並列設定が標準エラー出力に表示される。

```go
fmt.Fprintf(os.Stderr, "🚀 Processing %d wikis (parallel: %d, pages: %d, model: %s%s)\n\n",
    len(tasks), parallel, pageParallel, ...)
```

Sources: [main.go:996-1003]()

### .envファイルでの設定例

```env
WIKI_PARALLEL=2
WIKI_PAGE_PARALLEL=5
```

詳細な設定方法は [Configuration and Environment Variables](Configuration-Guide) を参照のこと。

---

## 並列処理アーキテクチャの全体像

```mermaid
flowchart TD
    subgraph メインプロセス
        A[タスクリスト] --> B[Progress初期化]
        B --> C[sem: make chan p]
        C --> D[wg: WaitGroup]
    end

    subgraph リポジトリgoroutine-1
        E1[sem取得] --> F1[generateWiki]
        F1 --> G1[pageSem: make chan pp]
        G1 --> H1[pageWg: WaitGroup]
    end

    subgraph リポジトリgoroutine-2
        E2[sem取得] --> F2[generateWiki]
        F2 --> G2[pageSem: make chan pp]
        G2 --> H2[pageWg: WaitGroup]
    end

    subgraph ページgoroutine群
        P1[ページA生成]
        P2[ページB生成]
        P3[ページC生成]
    end

    D --> E1
    D --> E2
    H1 --> P1
    H1 --> P2
    H2 --> P3
    P1 --> H1
    P2 --> H1
    P3 --> H2
```

---

## パフォーマンスに関する考慮事項

### デフォルト値の保守的な設定

デフォルト値（リポジトリ並列数1、ページ並列数3）は意図的に保守的に設定されている。Claude CLI はAI推論を実行するため、並列数を増やすと以下のトレードオフが生じる。

- **並列数増加のメリット：** 総処理時間の短縮
- **並列数増加のリスク：** Claude API のレート制限への到達、メモリ使用量の増加

### 処理時間の計測

全タスク完了後、`time.Since(start)` で総処理時間を計測し表示する。

```go
start := time.Now()
// ... 並列処理 ...
wg.Wait()
elapsed := time.Since(start).Round(time.Second)
fmt.Fprintf(os.Stderr, "\n\n✨ Done in %s — %d/%d succeeded\n", elapsed, ...)
```

Sources: [main.go:1011](), [main.go:1037-1049]()

### goroutineリークの防止

すべての goroutine で `defer` を使用してセマフォ解放と `WaitGroup.Done()` を呼び出すことで、パニックや早期リターンが発生した場合でも確実にリソースが解放される。

```go
go func(t task) {
    defer wg.Done()            // 必ず実行される
    defer func() { <-sem }()  // 必ず実行される
    // ... 処理 ...
}(t)
```

Sources: [main.go:1016-1018](), [main.go:571-573]()

### ページ生成成功判定

生成されたファイルが100バイト以上の場合のみ成功とみなす。この閾値により、Claude が空のファイルや極端に短いファイルを出力した場合を失敗として検出し、リトライを実施する。

```go
written, readErr := os.ReadFile(filename)
if readErr == nil && len(written) > 100 {
    page.Content = string(written)
    success = true
    break
}
```

Sources: [main.go:599-604]()

---

## 使用パッケージ

wikigen は外部依存なしに並列処理を実装しており、標準ライブラリのみを使用する。

```go
import (
    "sync"
    "sync/atomic"
    // ...
)
```

Sources: [main.go:3-17]()

| パッケージ | 使用目的 |
|-----------|---------|
| `sync.WaitGroup` | goroutine群の完了待機 |
| `sync.Mutex` | 共有データ構造の排他制御 |
| `sync/atomic` | カウンタのロックフリー操作 |
| チャネル（バッファ付き） | セマフォパターンによる同時実行数制限 |

---

## Related Pages

- [Architecture and Design](Architecture-and-Design) — wikigen のシステムアーキテクチャ全体の説明
- [Configuration and Environment Variables](Configuration-Guide) — 並列数を含む全設定オプションのリファレンス
- [CLI Reference and Usage](CLI-Reference-and-Usage) — `-p`・`-pp` フラグを含むCLIフラグの完全リファレンス
- [Error Handling and Recovery](Error-Handling-and-Recovery) — ページ生成失敗時のリトライ機構とエラーログの詳細
- [Wiki Generation Pipeline and Claude Integration](Wiki-Generation-Pipeline) — ページ生成処理の詳細とClaude CLI連携
- [Multi-Repository and Grouped Wiki Support](Multi-Repository-Support) — 複数リポジトリの並列処理に関する詳細
