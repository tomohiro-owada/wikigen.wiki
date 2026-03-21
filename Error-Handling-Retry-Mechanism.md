# Error-Handling-Retry-Mechanism

wikigen は、Wikiページの生成においてさまざまな障害（Claude Code の呼び出し失敗、出力ファイルの未生成、生成コンテンツの不十分なサイズなど）が発生し得る環境で動作する。本ページでは、こうした障害に対処するための自動リトライ戦略、エラーログ記録、リトライ専用モード、部分的な成果物の保全、および失敗検知の閾値について詳述する。本機能は `main.go` の単一リポジトリ内に完全に実装されており、[Wiki Generation Processing Flow](Wiki-Generation-Processing-Flow) で説明される2フェーズ生成プロセスのフェーズ2（ページ生成）と密接に連携する。また、[Progress Tracking & Output Modes](Progress-Tracking-Output-Modes) で説明される進行状況表示とも統合されており、リトライ中のページには専用のインジケータが表示される。

## 全体アーキテクチャ

```mermaid
flowchart TD
    A[ページ生成開始] --> B[attempt = 1]
    B --> C{attempt <= 3?}
    C -- はい --> D[既存ファイル削除]
    D --> E[claudeCall 実行]
    E --> F{エラー発生?}
    F -- はい --> G[attempt++]
    G --> C
    F -- いいえ --> H[出力ファイル読み込み]
    H --> I{サイズ > 100 bytes?}
    I -- はい --> J[success = true]
    J --> K[ループ終了]
    I -- いいえ --> G
    C -- いいえ --> L[失敗確定]
    L --> M[_errors.log に記録]
    M --> N[プレースホルダ書き込み]
    N --> O[最終バリデーション]
    K --> O
    O --> P{ファイルサイズ >= 200 bytes?}
    P -- はい --> Q[Status: ok]
    P -- いいえ --> R[Status: failed]
    Q --> S[WikiResult 更新]
    R --> S
```

## 自動リトライ戦略

### リトライループの実装

各ページの生成は、最大3回の試行を行うリトライループ内で実行される。定数 `maxRetries` は `generateWiki` 関数内で定義されている。

```go
maxRetries := 3
var success bool

for attempt := 1; attempt <= maxRetries; attempt++ {
    if attempt > 1 {
        progress.set(projectName, fmt.Sprintf("🔄 %d/%d %s (retry %d)", idx+1, len(allPages), page.Title, attempt))
    }

    // Remove previous failed file
    os.Remove(filename)

    _, err := claudeCall(claudePath, model, repoDirs, "", pagePrompt(*page, allPages, projectName, repos, language), wikiDir)
    if err != nil {
        continue
    }

    // Check if claude wrote the file
    written, readErr := os.ReadFile(filename)
    if readErr == nil && len(written) > 100 {
        page.Content = string(written)
        success = true
        break
    }
}
```

Sources: [main.go:611-636]()

### リトライの動作フロー

```mermaid
sequenceDiagram
    participant G as generateWiki
    participant OS as OS ファイルシステム
    participant C as claudeCall
    participant P as Progress

    G->>OS: os.Remove(filename) [前回ファイル削除]
    G->>C: claudeCall(..., pagePrompt)
    C-->>G: err または nil
    alt err != nil
        G->>G: continue (次の attempt)
    else err == nil
        G->>OS: os.ReadFile(filename)
        OS-->>G: written bytes
        alt len(written) > 100
            G->>G: success = true, break
        else len(written) <= 100
            G->>P: progress.set(..., "retry N")
            G->>G: continue (次の attempt)
        end
    end
```

各試行では、前回の試行で生成された不完全なファイルを削除してから再試行する。これにより、部分的な出力が次の試行結果と混在することを防ぐ。2回目以降の試行では、進行状況表示に `🔄` インジケータとリトライ番号が表示される。

Sources: [main.go:614-636]()

### 並列処理との統合

ページ生成は並列で実行されるため、各ゴルーチン内で独立してリトライが行われる。セマフォとWaitGroupによる同期の詳細は [Parallel Processing & Performance](Parallel-Processing-Performance) を参照のこと。

```go
go func(idx int) {
    defer pageWg.Done()
    defer func() { <-pageSem }()

    page := &allPages[idx]
    // ...
    maxRetries := 3
    var success bool
    for attempt := 1; attempt <= maxRetries; attempt++ {
        // リトライループ
    }
}(i)
```

Sources: [main.go:600-644]()

## エラーログ記録

### appendError 関数

エラーログの書き込みは `appendError` 関数によって集中管理される。この関数は、各プロジェクトの出力ディレクトリ内に `_errors.log` ファイルを作成し、タイムスタンプ付きのエラーメッセージを追記する。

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

Sources: [main.go:481-491]()

### ログファイルの仕様

| 項目 | 詳細 |
|------|------|
| ファイル名 | `_errors.log` |
| 配置場所 | `wiki-output/{project}/_errors.log` |
| オープンモード | `O_CREATE\|O_WRONLY\|O_APPEND`（追記モード） |
| タイムスタンプ形式 | `HH:MM:SS`（例: `15:04:05`） |
| エントリ形式 | `[HH:MM:SS] Page N/M: Title — failed after 3 attempts` |
| ファイルパーミッション | `0644` |

### ログエントリの例

最大リトライ回数に達した場合、以下の形式でエントリが記録される。

```
[14:23:07] Page 3/12: API Reference — failed after 3 attempts
[14:25:41] Page 7/12: Configuration Guide — failed after 3 attempts
```

Sources: [main.go:483-491, 639]()

## 失敗検知の閾値

wikigen は2段階の閾値を使用して、ページ生成の成否を判定する。

### 閾値1: リトライループ内判定（100バイト）

リトライループ内では、生成されたファイルのサイズが100バイトを超えることを成功条件とする。

```go
written, readErr := os.ReadFile(filename)
if readErr == nil && len(written) > 100 {
    page.Content = string(written)
    success = true
    break
}
```

Sources: [main.go:630-635]()

### 閾値2: 最終バリデーション（200バイト）

全ページの生成が完了した後、最終バリデーションとして各ファイルのサイズが200バイト以上であることを確認する。

```go
var failedCount int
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
result.Failed = failedCount
```

Sources: [main.go:649-661]()

### 2段階閾値の設計意図

```mermaid
flowchart TD
    A[claudeCall 完了] --> B[ファイル読み込み]
    B --> C{サイズ > 100 bytes?}
    C -- はい --> D[リトライループ成功\nメモリに保存]
    C -- いいえ --> E[リトライ継続]
    D --> F[全ページ生成完了]
    F --> G[最終バリデーション]
    G --> H{os.Stat サイズ >= 200 bytes?}
    H -- はい --> I[Status: ok]
    H -- いいえ --> J[Status: failed\nSize: 0]

    style C fill:#ffe0b2
    style H fill:#e8f5e9
```

100バイト閾値はリトライループ中の即時判定に使用され、200バイト閾値は最終的なJSON出力やステータス報告に使用される。100バイト閾値を通過したファイルが200バイト閾値を下回る場合（プレースホルダファイルが残った場合など）は、最終的に `failed` ステータスとなる。

## 部分的な成果物の保全

### ページ単位の即時保存

wikigen は各ページの生成が完了するとすぐにファイルシステムに書き込む。ページは並列で処理されるため、一部のページが失敗しても他のページの成果物は保全される。

```mermaid
flowchart TD
    A[ページA 生成成功] --> B[wiki-output/proj/PageA.md 保存]
    C[ページB 生成失敗] --> D[wiki-output/proj/PageB.md\nプレースホルダ書き込み]
    E[ページC 生成成功] --> F[wiki-output/proj/PageC.md 保存]
    B --> G[プロセス終了]
    D --> G
    F --> G
    G --> H[部分的な成果物が保全されている]
```

### 失敗ページのプレースホルダ

最大リトライ回数に達して失敗したページには、後で識別可能なプレースホルダコンテンツが書き込まれる。このプレースホルダは `-retry` モードによる再試行の検知マーカーとしても機能する。

```go
if !success {
    appendError(wikiDir, fmt.Sprintf("Page %d/%d: %s — failed after %d attempts",
        idx+1, len(allPages), page.Title, maxRetries))
    os.WriteFile(filename, []byte(fmt.Sprintf("# %s\n\n*Content generation failed after %d attempts*\n",
        page.Title, maxRetries)), 0644)
}
```

Sources: [main.go:638-641]()

プレースホルダファイルの内容例:

```markdown
# API Reference

*Content generation failed after 3 attempts*
```

このマーカー文字列 `Content generation failed` は、後述の `-retry` モードが失敗ページを検知するために使用される。

## リトライ専用モード (-retry)

### CLIフラグの定義

```go
flag.BoolVar(&retryFailed, "retry", false, "retry only failed pages in existing wiki-output")
```

Sources: [main.go:937]()

`-retry` フラグを指定すると、通常のWiki生成フローを実行せず、既存の `wiki-output` ディレクトリ内の失敗ページのみを対象とした再生成を行う。

### エントリポイント

```go
if retryFailed {
    retryFailedPages(claudePath, model, language, outputDir, cloneDir, pageParallel)
    return
}
```

Sources: [main.go:976-980]()

### retryFailedPages 関数

`retryFailedPages` 関数は以下の処理を実行する。

```mermaid
flowchart TD
    A[retryFailedPages 開始] --> B[outputDir をスキャン]
    B --> C[プロジェクトディレクトリを列挙]
    C --> D[各.mdファイルを読み込み]
    D --> E{失敗判定}
    E -- Content generation failed\nまたはサイズ < 200 bytes --> F[failedFiles に追加]
    E -- 正常ファイル --> G[スキップ]
    F --> H[プロジェクト別にグループ化]
    H --> I[Home.md からページ情報を取得]
    I --> J[claudeCall でページ再生成]
    J --> K{サイズ >= 100 bytes?}
    K -- はい --> L[✅ 成功ログ出力]
    K -- いいえ --> M[失敗ログ出力]
    L --> N[次のページへ]
    M --> N
    N --> O[✨ Retry complete]
```

### 失敗ページの検知ロジック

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

失敗判定の条件は以下の2つのいずれかを満たす場合:
1. ファイル内容に `Content generation failed` 文字列を含む
2. ファイルサイズが200バイト未満

`Home.md` と `_Sidebar.md` はスキャン対象から除外される（`main.go:801`）。

### Home.md からの文脈情報の復元

リトライ時には、元の生成時に持っていたWiki構造情報を `Home.md` から復元する。これにより、ページ生成プロンプトに他のページとの関連情報を含めることができる。

```go
homeContent, _ := os.ReadFile(filepath.Join(projectDir, "Home.md"))
homeStr := string(homeContent)

// allPages をHome.mdから再構築
var allPages []WikiPage
for _, line := range strings.Split(homeStr, "\n") {
    if strings.HasPrefix(strings.TrimSpace(line), "- [") {
        // "- [Title](Filename) — Description" を解析
        // ...
    }
}
```

Sources: [main.go:845-890]()

## データ構造

### WikiResult

プロジェクト全体の生成結果を表す構造体。失敗数 (`Failed`) フィールドを含む。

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

### WikiPageResult

個別ページのステータスを表す構造体。`Status` フィールドは `"ok"` または `"failed"` の値をとる。

```go
type WikiPageResult struct {
    Title    string `json:"title"`
    Filename string `json:"filename"`
    Size     int    `json:"size"`
    Status   string `json:"status"`
}
```

Sources: [main.go:128-133]()

### クラス図

```mermaid
classDiagram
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

## エラー処理の出力先一覧

| 出力先 | 内容 | 形式 |
|--------|------|------|
| `_errors.log` | ページ生成失敗のタイムスタンプ付きログ | `[HH:MM:SS] Page N/M: Title — failed after 3 attempts` |
| `{PageName}.md` | 失敗ページのプレースホルダ | `# Title\n\n*Content generation failed after 3 attempts*` |
| 標準エラー出力 | 進行状況（リトライ中）と完了サマリ | `🔄 [project] PageTitle` / `✅ [project] N pages in dir/` |
| JSON出力 (`-json`) | ページステータスと失敗数 | `{"status": "failed", "size": 0}` |
| ログファイル (`-log`) | デバッグ情報、リトライ失敗詳細 | `[project] retry PageTitle failed: ...` |

## 主要定数・閾値の概要

| 項目 | 値 | ソースコード行 | 用途 |
|------|----|---------------|------|
| 最大リトライ回数 | 3 | main.go:611 | ページあたりの自動リトライ上限 |
| 生成時成功閾値 | 100 バイト | main.go:631 | リトライループ内の成功判定 |
| 最終バリデーション閾値 | 200 バイト | main.go:652 | `ok`/`failed` ステータス判定 |
| エラーログファイル名 | `_errors.log` | main.go:484 | 固定ファイル名 |
| タイムスタンプ形式 | `15:04:05` | main.go:490 | Go の時刻フォーマット (HH:MM:SS) |
| 失敗マーカー文字列 | `Content generation failed` | main.go:808 | `-retry` モードの検知キー |

## Related Pages

- [Wiki Generation Processing Flow](Wiki-Generation-Processing-Flow) — ページ生成の2フェーズフロー詳細。リトライが実行されるフェーズ2の全体像
- [Progress Tracking & Output Modes](Progress-Tracking-Output-Modes) — リトライ中の進行状況表示と JSON 出力モード
- [CLI Usage & Commands](CLI-Usage-Commands) — `-retry` フラグを含む全CLIオプションのリファレンス
- [Output Format & Wiki Structure](Output-Format-Wiki-Structure) — `_errors.log` の配置場所と出力ディレクトリ構造
- [Parallel Processing & Performance](Parallel-Processing-Performance) — ページ並列処理とリトライの関係
- [Architecture & Design](Architecture-Design) — wikigen 全体のシステム設計と処理パイプライン
