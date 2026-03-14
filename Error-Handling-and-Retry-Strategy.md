# Error-Handling-and-Retry-Strategy

wikigenにおけるエラー処理とリトライ戦略は、AIを用いたコンテンツ生成の非決定性に対応するための重要な仕組みである。Claude Codeの呼び出しは外部プロセス実行を伴うため、タイムアウト・出力不足・ファイル未生成といった障害が発生し得る。本ページでは、ページ単位の自動リトライ（最大3回）、`_errors.log`へのエラー記録、ページ内容の妥当性検証、失敗ページの検出、および`-retry`フラグによる再生成機能について詳述する。

エラー処理の全体設計は[Wiki Generation Pipeline](Wiki-Generation-Pipeline)と密接に連携しており、生成結果の構造化出力は[JSON Output & Structured Results](JSON-Output-and-Structured-Results)で定義されたデータ構造を利用する。また`-retry`フラグの仕様は[CLI Interface & Flags](CLI-Interface-and-Flags)にも記載されている。

---

## エラー処理アーキテクチャ概要

```mermaid
flowchart TD
    A[ページ生成開始] --> B{claudeCall実行}
    B -->|成功| C{ファイルサイズ検証\n> 100 bytes}
    B -->|失敗| D{リトライ回数\n上限確認}
    C -->|OK| E[ページ成功]
    C -->|NG / 未生成| D
    D -->|attempt <= 3| F[前回ファイル削除]
    F --> B
    D -->|attempt > 3| G[失敗コンテンツ書き込み]
    G --> H[appendError呼び出し]
    H --> I[_errors.logに記録]
    E --> J{最終ステータス判定\nサイズ >= 200 bytes}
    J -->|OK| K[Status: ok]
    J -->|NG| L[Status: failed]
```

---

## 自動リトライ機構

### リトライループの実装

ページ生成ゴルーチン内では、最大3回までのリトライループが実装されている。各試行では前回の出力ファイルを削除してからClaudeを再呼び出しし、ファイルが100バイト超で書き込まれた場合に成功と判定する。

```go
maxRetries := 3
var success bool

for attempt := 1; attempt <= maxRetries; attempt++ {
    // 前回の失敗ファイルを削除
    os.Remove(filename)

    _, err := claudeCall(claudePath, model, repoDirs, "", pagePrompt(*page, allPages, projectName, repos, language), wikiDir)
    if err != nil {
        continue
    }

    // ファイルが書き込まれ、最低100バイトあれば成功
    written, readErr := os.ReadFile(filename)
    if readErr == nil && len(written) > 100 {
        page.Content = string(written)
        success = true
        break
    }
}
```

Sources: [main.go:580-605]()

### 失敗時のフォールバック処理

すべてのリトライが失敗した場合、プレースホルダーコンテンツをファイルに書き込み、`appendError`を呼び出してエラーをログに記録する。

```go
if !success {
    appendError(wikiDir, fmt.Sprintf(
        "Page %d/%d: %s — failed after %d attempts",
        idx+1, len(allPages), page.Title, maxRetries,
    ))
    os.WriteFile(filename, []byte(fmt.Sprintf(
        "# %s\n\n*Content generation failed after %d attempts*\n",
        page.Title, maxRetries,
    )), 0644)
}
```

Sources: [main.go:607-611]()

---

## エラーログ機構

### appendError 関数

`_errors.log`への書き込みは`appendError`関数によって一元管理される。ファイルは追記モード（`O_APPEND`）で開かれ、タイムスタンプ付きメッセージが記録される。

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

Sources: [main.go:462-470]()

### ログフォーマット

| フィールド | 例 | 説明 |
|---|---|---|
| タイムスタンプ | `[14:32:05]` | `HH:MM:SS` 形式の現在時刻 |
| メッセージ | `Page 3/12: Architecture — failed after 3 attempts` | ページ番号・タイトル・試行回数を含む |

ログファイルのパスは `{wiki-output}/{プロジェクト名}/_errors.log` となる。ログファイルの生成ポリシーの詳細は[Output Format & Wiki Structure](Output-Format-and-Wiki-Structure)を参照。

---

## ページ妥当性検証

wikigenでは、生成されたページの妥当性を2段階の閾値で検証する。

### 生成中の検証（100バイト閾値）

リトライループ内では100バイトを成功判定の閾値として使用する。この検証は各試行の直後に行われる。

```go
written, readErr := os.ReadFile(filename)
if readErr == nil && len(written) > 100 {
    page.Content = string(written)
    success = true
    break
}
```

Sources: [main.go:599-604]()

### 最終ステータス判定（200バイト閾値）

全ページ生成完了後、最終的なステータス判定は200バイトを閾値として行われる。この結果が`WikiPageResult.Status`フィールドに反映される。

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
result.Status = "completed"
```

Sources: [main.go:618-630]()

### 2段階検証の比較

```mermaid
flowchart TD
    subgraph 生成中検証
        A1[claudeCall完了] --> B1{ファイル読み取り成功\nかつ len > 100}
        B1 -->|true| C1[success=true\nbreak]
        B1 -->|false| D1[次の試行へ]
    end
    subgraph 最終検証
        A2[全ページ生成完了] --> B2{os.Stat成功\nかつ Size >= 200}
        B2 -->|true| C2[Status: ok]
        B2 -->|false| D2[Status: failed\nfailedCount++]
    end
```

| 検証フェーズ | 閾値 | 目的 |
|---|---|---|
| 生成中（リトライ判定） | 100バイト超 | リトライを継続するか打ち切るか判断 |
| 最終ステータス判定 | 200バイト以上 | JSON出力・失敗カウントの確定 |

---

## 失敗ページの検出

### 通常生成後の失敗検出

通常の生成フロー終了後、`WikiResult.Failed`に失敗ページ数が格納される。これは[JSON Output & Structured Results](JSON-Output-and-Structured-Results)で定義される`WikiResult`構造体の一部である。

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

Sources: [main.go:102-112]()

### -retry モードにおける失敗ページスキャン

`-retry`フラグ指定時、`retryFailedPages`関数がwiki出力ディレクトリをスキャンして失敗ページを検出する。失敗判定条件は以下の2つである。

1. ファイルに `"Content generation failed"` という文字列が含まれる
2. ファイルサイズが200バイト未満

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

Sources: [main.go:771-778]()

---

## -retry フラグによる再生成

### 動作フロー

```mermaid
sequenceDiagram
    participant CLI as CLI
    participant Main as main()
    participant Retry as retryFailedPages()
    participant FS as ファイルシステム
    participant Claude as claudeCall()

    CLI->>Main: -retry フラグ付き実行
    Main->>Retry: retryFailedPages(claudePath, model, language, outputDir, cloneDir, pageParallel)
    Retry->>FS: outputDir配下をスキャン
    FS-->>Retry: .mdファイル一覧
    Retry->>Retry: 失敗ページ判定\n(content contains "failed" or size < 200)
    alt 失敗ページなし
        Retry-->>CLI: "✅ No failed pages found"
    else 失敗ページあり
        Retry->>FS: Home.md読み込み\n(ページ一覧・説明の再構築)
        loop 失敗ページごと
            Retry->>FS: 既存ファイル削除
            Retry->>Claude: claudeCall(pagePrompt)
            Claude-->>FS: ファイル書き込み
            Retry->>FS: ファイル検証 (len >= 100)
            FS-->>Retry: 結果
        end
        Retry-->>CLI: "✨ Retry complete"
    end
```

### retryFailedPages 関数の主要ステップ

| ステップ | 処理内容 | 参照コード行 |
|---|---|---|
| 1. ディレクトリスキャン | outputDir配下のプロジェクトディレクトリを列挙 | main.go:752-758 |
| 2. 失敗ファイル検出 | 各.mdファイルの内容とサイズを検証 | main.go:765-781 |
| 3. 0件時の早期終了 | 失敗ページがなければメッセージを出力して終了 | main.go:783-786 |
| 4. プロジェクト別グループ化 | 失敗ページをプロジェクトディレクトリ単位で整理 | main.go:790-793 |
| 5. Home.md解析 | クロスリンク情報と説明の再構築 | main.go:805-841 |
| 6. ページ再生成 | claudeCallで各ページを再生成 | main.go:843-858 |
| 7. 結果検証 | 生成後ファイルのサイズを検証（100バイト閾値） | main.go:860-864 |

Sources: [main.go:741-875]()

### エントリーポイントでの呼び出し

```go
if retryFailed {
    retryFailedPages(claudePath, model, language, outputDir, cloneDir, pageParallel)
    return
}
```

Sources: [main.go:939-943]()

---

## Claude呼び出しのエラーハンドリング

`claudeCall`関数はClaudeプロセスの実行結果を`error`として返す。標準エラー出力も取得されるため、デバッグ情報として利用できる。

```go
func claudeCall(claudePath, model string, repoDirs []string, systemPrompt, prompt, workDir string) (string, error) {
    // ...
    var stdout, stderr bytes.Buffer
    cmd.Stdout = &stdout
    cmd.Stderr = &stderr

    if err := cmd.Run(); err != nil {
        return "", fmt.Errorf("claude: %v\nstderr: %s", err, stderr.String())
    }

    return strings.TrimSpace(stdout.String()), nil
}
```

Sources: [main.go:116-143]()

この`error`はリトライループ内で`continue`によって次の試行に進むために使用される。

---

## エラー処理フロー全体図

```mermaid
flowchart TD
    A[全ページ並列生成開始] --> B[ページゴルーチン起動]
    B --> C{試行 1〜3}
    C --> D[os.Remove 前回ファイル]
    D --> E[claudeCall]
    E -->|err != nil| F{attempt <= maxRetries?}
    E -->|err == nil| G[os.ReadFile]
    G -->|len <= 100| F
    G -->|len > 100| H[success=true / break]
    F -->|yes| C
    F -->|no| I[appendError\n_errors.log書き込み]
    I --> J[プレースホルダーファイル書き込み]
    H --> K[最終ステータス判定]
    J --> K
    K -->|Size >= 200| L[Status: ok]
    K -->|Size < 200| M[Status: failed\nfailedCount++]
    L --> N[WikiResult完成]
    M --> N
    N -->|jsonOutput| O[JSON出力]
    N -->|-retry実行| P[retryFailedPages]
    P --> Q[失敗ページスキャン]
    Q --> R[claudeCallで再生成]
```

---

## 関連ページ

- [Wiki Generation Pipeline](Wiki-Generation-Pipeline) — ページ生成パイプライン全体のフロー
- [CLI Interface & Flags](CLI-Interface-and-Flags) — `-retry`フラグを含む全CLIオプションの仕様
- [JSON Output & Structured Results](JSON-Output-and-Structured-Results) — `WikiResult.Failed`を含む構造化出力の仕様
- [Output Format & Wiki Structure](Output-Format-and-Wiki-Structure) — `_errors.log`の配置ポリシーとwiki出力ディレクトリ構造
- [Parallel Processing](Parallel-Processing) — ページ並列生成とゴルーチン管理の詳細
- [Claude Code Integration](Claude-Code-Integration) — `claudeCall`関数の実装と呼び出し方式
- [GitHub Actions Integration](GitHub-Actions-Integration) — ワークフローにおける`-retry`フラグの活用パターン
