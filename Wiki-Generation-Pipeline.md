# Wiki-Generation-Pipeline

wikigen のウィキ生成パイプラインは、リポジトリのソースコードを分析してから GitHub Wiki 互換のドキュメントセットを自動生成する一連の処理フローである。本ページでは、構造決定フェーズ（Claude Code による XML 生成）、並列ページ生成とセマフォによる同時実行制御、Home.md および \_Sidebar.md の生成タイミング、進捗追跡の仕組み、そして出力ファイルの構成について詳述する。パイプライン全体は `main.go` の単一ファイルに実装されており、[Architecture & Design](Architecture-and-Design) で説明される三段階処理モデル（構造決定・並列ページ生成・出力）に対応している。

本ページが対象とするリポジトリは `wikigen` 単体である。並列処理の詳細については [Parallel Processing](Parallel-Processing) を、Claude Code との連携については [Claude Code Integration](Claude-Code-Integration) を参照されたい。

## パイプライン全体フロー

### 処理フェーズの概要

```mermaid
flowchart TD
    A[main 関数起動] --> B[環境変数・フラグ読み込み]
    B --> C{-retry フラグ?}
    C -->|Yes| D[retryFailedPages]
    C -->|No| E[タスクリスト構築]
    E --> F[プロジェクト並列実行]
    F --> G[generateWiki 呼び出し]
    G --> H[リポジトリクローン]
    H --> I[出力ディレクトリ作成]
    I --> J[フェーズ1: 構造決定]
    J --> K[Home.md / _Sidebar.md 書き込み]
    K --> L{-dry-run?}
    L -->|Yes| M[構造のみで終了]
    L -->|No| N[フェーズ2: 並列ページ生成]
    N --> O[ページステータス集計]
    O --> P[WikiResult 返却]
    P --> Q[JSON または人間可読出力]
```

Sources: [main.go:879-1067]()

### 主要関数一覧

| 関数名 | 行番号 | 役割 |
|--------|--------|------|
| `main()` | 879–1067 | エントリーポイント、全体オーケストレーション |
| `generateWiki()` | 474–636 | プロジェクト単位の生成処理 |
| `writeHomeAndSidebar()` | 638–665 | Home.md・\_Sidebar.md 生成 |
| `claudeCall()` | 116–143 | Claude CLI サブプロセス実行 |
| `structurePrompt()` | 183–273 | 構造決定用プロンプト生成 |
| `pagePrompt()` | 275–378 | ページ生成用プロンプト生成 |
| `parsePages()` | 399–434 | XML レスポンスのパース |
| `cleanXMLResponse()` | 380–397 | XML レスポンスのクリーニング |
| `titleToFilename()` | 451–458 | タイトルをファイル名に変換 |
| `appendError()` | 462–470 | エラーログ追記 |
| `retryFailedPages()` | 741–875 | 失敗ページの再生成 |

Sources: [main.go:116-875]()

## フェーズ 1: 構造決定

### 処理の流れ

構造決定フェーズでは、Claude Code が全リポジトリのソースコードを実際に読み込んで分析し、必要なウィキページの一覧を XML 形式で返す。この XML を解析して `WikiPage` 構造体のスライスが構築される。

```mermaid
sequenceDiagram
    participant G as generateWiki
    participant P as structurePrompt
    participant C as claudeCall
    participant X as cleanXMLResponse
    participant PP as parsePages

    G->>P: structurePrompt(projectName, repos, language)
    P-->>G: プロンプト文字列
    G->>C: claudeCall(xmlSystemPrompt, prompt, wikiDir)
    C-->>G: XML レスポンス (stdout)
    G->>X: cleanXMLResponse(content)
    X-->>G: クリーニング済み XML
    G->>PP: parsePages(structureContent)
    PP-->>G: []WikiPage
```

Sources: [main.go:524-546]()

### `claudeCall` の実装

```go
func claudeCall(claudePath, model string, repoDirs []string, systemPrompt, prompt, workDir string) (string, error) {
    args := []string{"-p", "--output-format", "text", "--dangerously-skip-permissions"}
    if model != "" {
        args = append(args, "--model", model)
    }
    for _, dir := range repoDirs {
        args = append(args, "--add-dir", dir)
    }
    if systemPrompt != "" {
        args = append(args, "--system-prompt", systemPrompt)
    }
    cmd := exec.Command(claudePath, args...)
    cmd.Stdin = strings.NewReader(prompt)
    if workDir != "" {
        cmd.Dir = workDir
    }
    // ...
    return strings.TrimSpace(stdout.String()), nil
}
```

Sources: [main.go:116-143]()

Claude CLI は `-p`（非対話モード）、`--output-format text`、`--dangerously-skip-permissions` フラグで起動される。各リポジトリディレクトリは `--add-dir` で追加され、Claude Code がそれらのファイルを Read/Grep/Glob ツールで参照できるようになる。

### XML システムプロンプト

```go
const xmlSystemPrompt = `CRITICAL INSTRUCTIONS FOR XML RESPONSES:
When the user requests XML output (e.g., wiki_structure, or any XML format):
1. Return ONLY the raw XML - no markdown code fences, no backticks, no explanation
2. Do NOT wrap XML in triple backticks or markdown code blocks
3. Do NOT add any text before or after the XML
4. Start directly with the opening XML tag and end with the closing XML tag
5. Ensure the XML is well-formed and valid`
```

Sources: [main.go:175-181]()

このシステムプロンプトは構造決定フェーズ専用であり、Claude Code が Markdown コードフェンスで XML をラップしないように強制する。

### XML レスポンスのクリーニングとパース

`cleanXMLResponse` は、万一 Claude Code がコードフェンスを付加した場合に除去する。また `</wiki_structure>` タグ以降の余分なテキストを切り捨て、思考タグ（`/think`、`/no_think`）も除去する。

```go
func cleanXMLResponse(content string) string {
    content = strings.TrimSpace(content)
    if strings.HasPrefix(content, "```") {
        // コードフェンスを除去
    }
    if idx := strings.LastIndex(content, "</wiki_structure>"); idx != -1 {
        content = content[:idx+len("</wiki_structure>")]
    }
    content = strings.ReplaceAll(content, "/no_think", "")
    content = strings.ReplaceAll(content, "/think", "")
    return content
}
```

Sources: [main.go:380-397]()

`parsePages` は標準ライブラリの XML パーサーを使わず、文字列操作で `<page id="...">` ブロックを逐次抽出する。ページに `<filename>` タグが存在しない場合は `titleToFilename` で自動生成される。

### `titleToFilename` によるファイル名変換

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

スペース・全角括弧・中点・全角スペースを含む日本語タイトルにも対応しており、GitHub Wiki のファイル名制約を満たすよう変換される。

### 構造決定プロンプトの XML 出力形式

Claude Code に要求する XML スキーマは以下のとおり：

```xml
<wiki_structure>
  <title>[Wiki タイトル]</title>
  <description>[プロジェクト説明]</description>
  <pages>
    <page id="page-1">
      <title>[ページタイトル]</title>
      <filename>[Page-Filename]</filename>
      <description>[このページが扱う内容と必要な理由]</description>
      <importance>high|medium|low</importance>
      <relevant_files>
        <file_path>[実際のファイルパス]</file_path>
      </relevant_files>
      <related_pages>
        <related>page-2</related>
      </related_pages>
    </page>
  </pages>
</wiki_structure>
```

Sources: [main.go:250-272]()

## フェーズ 2: 並列ページ生成

### 同時実行制御モデル

ページ生成はセマフォチャネルと `sync.WaitGroup` を組み合わせた Go の標準的な並列パターンで実装されている。同時実行数は `-pp` フラグ（デフォルト: 3）で制限される。

```mermaid
flowchart TD
    A[ページリスト] --> B[pageSem = make chan, pageParallel]
    B --> C[WaitGroup 初期化]
    C --> D{全ページ処理済み?}
    D -->|No| E[pageSem <- struct{}: セマフォ取得]
    E --> F[goroutine 起動]
    F --> G[ページ生成処理]
    G --> H[<-pageSem: セマフォ解放]
    H --> I[WaitGroup.Done]
    D -->|Yes| J[pageWg.Wait]
    J --> K[ページステータス集計]
```

Sources: [main.go:563-615]()

### セマフォパターンの実装

```go
var pageDone int32
pageSem := make(chan struct{}, pageParallel)
var pageWg sync.WaitGroup

for i := range allPages {
    pageWg.Add(1)
    pageSem <- struct{}{} // スロット取得（満杯なら待機）
    go func(idx int) {
        defer pageWg.Done()
        defer func() { <-pageSem }() // スロット解放

        page := &allPages[idx]
        // ... ページ生成処理
        atomic.AddInt32(&pageDone, 1)
    }(i)
}
pageWg.Wait()
```

Sources: [main.go:563-615]()

`pageDone` カウンターは `sync/atomic` パッケージの `atomic.AddInt32` と `atomic.LoadInt32` で操作され、ミューテックスなしに複数 goroutine からのアクセスが安全に行われる。

### per-page リトライロジック

各ページは最大 3 回まで再試行される。Claude Code がファイルを書き込んだか、サイズが 100 バイトを超えているかを確認することで成功を判定する。

```mermaid
flowchart TD
    A[attempt = 1] --> B[前回の失敗ファイルを削除]
    B --> C[claudeCall でページ生成]
    C --> D{ファイル存在 and size > 100?}
    D -->|Yes| E[成功: success = true, break]
    D -->|No| F{attempt < 3?}
    F -->|Yes| G[attempt++, retry 表示]
    G --> B
    F -->|No| H[appendError でログ記録]
    H --> I[スタブファイル書き込み]
```

Sources: [main.go:580-610]()

全リトライが失敗した場合、以下のスタブ内容が書き込まれる：

```
# [ページタイトル]

*Content generation failed after 3 attempts*
```

このスタブファイルは後続のステータス集計でサイズ（< 200 バイト）を基準に `"failed"` と判定される。

### 並列度の二段階制御

| フラグ | 環境変数 | デフォルト | 対象 |
|--------|----------|------------|------|
| `-p` | `WIKI_PARALLEL` | 1 | プロジェクト/リポジトリ単位 |
| `-pp` | `WIKI_PAGE_PARALLEL` | 3 | プロジェクト内ページ単位 |

Sources: [main.go:912-913]()

プロジェクトレベルの並列実行も同じセマフォパターンを使用する（[Parallel Processing](Parallel-Processing) 参照）。

## Home.md と \_Sidebar.md の生成

### 生成タイミング

`writeHomeAndSidebar` は構造決定フェーズの直後、個別ページ生成ループの**前**に呼び出される（`main.go:546`）。これにより、ページ生成が完了していない段階でもナビゲーション構造が確定し、ページ生成時のクロスリンクが機能する。

```mermaid
sequenceDiagram
    participant G as generateWiki
    participant W as writeHomeAndSidebar
    participant FS as ファイルシステム

    G->>W: writeHomeAndSidebar(wikiDir, projectName, structureContent, allPages, repos)
    W->>FS: Home.md 書き込み
    W->>FS: _Sidebar.md 書き込み
    W-->>G: 処理継続
    Note over G: ページ生成ループ開始（並列）
```

Sources: [main.go:545-546]()

### Home.md の構成

```go
func writeHomeAndSidebar(wikiDir, projectName, structureContent string, allPages []WikiPage, repos []string) {
    var home strings.Builder
    home.WriteString(fmt.Sprintf("# %s\n\n", projectName))
    desc := extractTag(structureContent, "description")
    if desc != "" {
        home.WriteString(fmt.Sprintf("%s\n\n", desc))
    }
    if len(repos) > 1 {
        home.WriteString("## Repositories\n\n")
        for _, r := range repos {
            home.WriteString(fmt.Sprintf("- %s\n", r))
        }
        home.WriteString("\n")
    }
    home.WriteString(fmt.Sprintf("Generated: %s\n\n", time.Now().Format("2006-01-02 15:04:05")))
    home.WriteString("## Pages\n\n")
    for _, page := range allPages {
        home.WriteString(fmt.Sprintf("- [%s](%s) — %s\n", page.Title, page.Filename, page.Description))
    }
    os.WriteFile(filepath.Join(wikiDir, "Home.md"), []byte(home.String()), 0644)
```

Sources: [main.go:638-657]()

Home.md の構成要素は次のとおり：

| 要素 | 条件 | 内容 |
|------|------|------|
| H1 見出し | 常に | `projectName` |
| プロジェクト説明 | `<description>` タグが存在する場合 | 構造 XML から抽出 |
| Repositories セクション | リポジトリが 2 以上の場合 | リポジトリ一覧 |
| 生成タイムスタンプ | 常に | `2006-01-02 15:04:05` 形式 |
| Pages セクション | 常に | 全ページのリンクと説明 |

### \_Sidebar.md の構成

```go
var sidebar strings.Builder
sidebar.WriteString("**[Home](Home)**\n\n---\n\n")
for _, page := range allPages {
    sidebar.WriteString(fmt.Sprintf("- [%s](%s)\n", page.Title, page.Filename))
}
os.WriteFile(filepath.Join(wikiDir, "_Sidebar.md"), []byte(sidebar.String()), 0644)
```

Sources: [main.go:659-664]()

\_Sidebar.md は GitHub Wiki の左サイドバーとして機能し、**[Home](Home)** リンクと水平線の後に全ページのリンクが箇条書きで並ぶ。

## 進捗追跡

### Progress 構造体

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
|------------|------|------|
| `mu` | `sync.Mutex` | `current` マップへのアクセスを保護 |
| `totalItems` | `int` | 総プロジェクト数 |
| `doneItems` | `int32` | 完了プロジェクト数（atomic 操作） |
| `current` | `map[string]string` | プロジェクト名→現在のステータス |

### 進捗表示の仕組み

`print()` メソッドはキャリッジリターン（`\r`）と ANSI エスケープシーケンス（`\033[K`）を使って stderr を上書き更新する：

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

### 進捗ステータスメッセージの種類

```mermaid
flowchart TD
    A[クローン中] -->|📥 cloning owner/repo...| B[構造決定中]
    B -->|📋 structure...| C[ページ生成中]
    C -->|📝 N/M PP% タイトル| D{成功?}
    D -->|No| E[リトライ]
    E -->|🔄 N/M タイトル retry R| C
    D -->|Yes| F[完了]
```

| ステータス | 形式 | タイミング |
|------------|------|------------|
| クローン | `📥 cloning owner/repo...` | `gitClone` 呼び出し前 |
| 構造決定 | `📋 structure...` | `claudeCall` 呼び出し前 |
| ページ生成 | `📝 N/M (PP%) タイトル` | 各ページ goroutine 開始時 |
| リトライ | `🔄 N/M タイトル (retry R)` | attempt > 1 時 |

Sources: [main.go:508,525,577,585]()

### スレッドセーフティ

- `current` マップの読み書きは `mu.Lock()` / `mu.Unlock()` で保護される
- `doneItems` は `sync/atomic` の `AddInt32` / `LoadInt32` で操作され、ミューテックス不要
- `set()` と `done()` はいずれも `print()` を内部で呼び出して表示を更新する

Sources: [main.go:32-58]()

## 出力ファイルの構成

### ディレクトリ構造

```
wiki-output/
├── project-name/
│   ├── Home.md            # ランディングページ（目次）
│   ├── _Sidebar.md        # GitHub Wiki サイドバー
│   ├── Page-Title-1.md    # 各ウィキページ
│   ├── Page-Title-2.md
│   ├── ...
│   └── _errors.log        # 生成エラーログ（失敗がある場合のみ）
└── another-project/
    ├── Home.md
    └── ...
```

出力ディレクトリは `-o` フラグ（デフォルト: `./wiki-output`）で指定し、プロジェクト名のサブディレクトリが `os.MkdirAll` で作成される。

Sources: [main.go:517-522]()

### ページステータス判定

ページ生成ループ終了後、全ファイルのサイズを検査してステータスを確定する：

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

Sources: [main.go:617-629]()

200 バイト未満のファイルは失敗と判定される（スタブメッセージがおよそ 50〜70 バイトであるため）。

### \_errors.log の形式

```go
func appendError(dir, msg string) {
    errFile := filepath.Join(dir, "_errors.log")
    f, err := os.OpenFile(errFile, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
    // ...
    fmt.Fprintf(f, "[%s] %s\n", time.Now().Format("15:04:05"), msg)
}
```

Sources: [main.go:462-470]()

エラーログのエントリ形式は `[HH:MM:SS] メッセージ` であり、ファイルは追記モードで開かれるため再試行後も履歴が保持される。

## ドライランモード

`-dry-run` フラグが指定された場合、構造決定と Home.md / \_Sidebar.md の書き込みまでは実行されるが、個別ページの生成は行われない。

```go
if dryRun {
    result.Status = "dry-run"
    fmt.Fprintf(os.Stderr, "\n[%s] Dry run: %d pages planned in %s/\n", projectName, len(allPages), wikiDir)
    progress.done(projectName)
    return result, nil
}
```

Sources: [main.go:555-561]()

これにより、Claude API の使用量を消費せずにウィキ構造のプレビューができる。

## 失敗ページの再生成（-retry モード）

### retryFailedPages の処理フロー

```mermaid
flowchart TD
    A[-retry フラグ指定] --> B[出力ディレクトリをスキャン]
    B --> C[各プロジェクトディレクトリ]
    C --> D[Home.md からページ一覧を抽出]
    D --> E[各ページファイルを検査]
    E --> F{失敗条件?}
    F -->|size < 200 or 'failed' 含む| G[再生成対象リストに追加]
    F -->|正常| H[スキップ]
    G --> I[並列ページ再生成]
    I --> J[完了報告]
```

Sources: [main.go:741-875]()

`-retry` モードは既存の出力ディレクトリを走査し、サイズが 200 バイト未満または "Content generation failed" 文字列を含むファイルのみを再生成する。正常に生成されたページは上書きしない。

## WikiResult 構造体

パイプライン全体の実行結果は `WikiResult` にまとめられる：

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

`Status` フィールドは `"running"` → `"dry-run"` または `"completed"` に遷移する。`WikiPageResult.Status` は `"pending"` → `"ok"` または `"failed"` に遷移する。詳細は [JSON Output & Structured Results](JSON-Output-and-Structured-Results) を参照。

## まとめ：処理フェーズとデータ変換

```mermaid
flowchart TD
    R[リポジトリ URL] --> CL[git clone]
    CL --> RD[repoDirs: リポジトリパス群]
    RD --> SP[structurePrompt 生成]
    SP --> CC1[claudeCall - 構造決定]
    CC1 --> XML[wiki_structure XML]
    XML --> CX[cleanXMLResponse]
    CX --> PP[parsePages]
    PP --> WP[WikiPage スライス]
    WP --> HS[writeHomeAndSidebar]
    HS --> HM[Home.md]
    HS --> SB[_Sidebar.md]
    WP --> PG[並列ページ生成]
    PG --> CC2[claudeCall - ページ内容]
    CC2 --> MDF[*.md ファイル群]
    MDF --> ST[ファイルサイズ検査]
    ST --> WR[WikiResult]
```

このパイプラインにより、リポジトリの URL 指定から GitHub Wiki 互換のドキュメントセット生成まで、Claude Code による実際のコード分析を経た高品質な自動ドキュメント生成が実現される。

## 関連ページ

- [Architecture & Design](Architecture-and-Design) — 三段階処理モデルとコアデータ構造の全体像
- [Claude Code Integration](Claude-Code-Integration) — 二種類のプロンプト（構造決定・ページ生成）とXMLレスポンス処理の詳細
- [Parallel Processing](Parallel-Processing) — リポジトリレベルおよびページレベルの並列処理モデル
- [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) — 自動リトライ・エラーログ・失敗ページ検出の仕組み
- [Output Format & Wiki Structure](Output-Format-and-Wiki-Structure) — GitHub Wiki 互換出力の形式とファイル命名規則
- [JSON Output & Structured Results](JSON-Output-and-Structured-Results) — WikiResult・WikiPageResult の構造とJSONモード
- [CLI Interface & Flags](CLI-Interface-and-Flags) — -dry-run・-retry・-p・-pp など全フラグの仕様
