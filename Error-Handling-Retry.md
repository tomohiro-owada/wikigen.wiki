# Error-Handling-Retry

wikigenにおけるエラーハンドリングとリトライ機構は、長時間実行されるAI生成プロセスの信頼性を確保するための中核的な仕組みである。ページ生成はClaude CLIへの外部プロセス呼び出しに依存するため、ネットワーク障害・タイムアウト・モデル応答の不整合といった一時的な失敗が発生し得る。本ページでは、1ページあたり最大3回のリトライ戦略、タイムスタンプ付きエラーログ（`_errors.log`）、既存の成功済みページを再生成せずに失敗ページのみを再処理する `-retry` フラグ、および中断時に部分的な結果を保全するインクリメンタル保存戦略について詳述する。

本ページは `wikigen` リポジトリの単一ソースファイル `main.go` を対象とする。関連するアーキテクチャの概要については [Architecture & Design](Architecture-Design) を、並列処理の詳細については [Parallel Processing & Concurrency](Parallel-Processing-Concurrency) を、CLIフラグの全体像については [CLI Usage & Commands](CLI-Usage-Commands) を参照されたい。

## エラーハンドリング全体のアーキテクチャ

wikigenのエラーハンドリングは2つのレイヤーで構成される。

1. **ページレベルのリトライ**：個々のページ生成に失敗した場合、最大3回まで自動的にリトライする。
2. **セッションレベルのリトライ**：前回の実行で失敗したページを、`-retry` フラグを用いて後から個別に再生成する。

```mermaid
flowchart TD
    A[wikigen 実行開始] --> B[リポジトリクローン]
    B --> C[構造決定 Phase 1]
    C --> D[Home.md / _Sidebar.md 即時書き込み]
    D --> E[ページ生成 Phase 2]
    E --> F{claudeCall 成功?}
    F -->|成功| G{ファイルサイズ >= 100B?}
    G -->|OK| H[ページ保存完了]
    G -->|不足| I{attempt <= 3?}
    F -->|失敗| I
    I -->|Yes| J[前回ファイル削除]
    J --> K[リトライ実行]
    K --> F
    I -->|No| L[_errors.log に記録]
    L --> M[スタブページ書き込み]
    H --> N[次ページへ]
    M --> N
    N --> O{全ページ完了?}
    O -->|No| E
    O -->|Yes| P[最終結果集計]
```

## ページレベルの自動リトライ

### リトライロジックの実装

各ページの生成は `generateWiki` 関数内のゴルーチンで行われる。最大リトライ回数は定数 `maxRetries = 3` として定義され、`for attempt := 1; attempt <= maxRetries; attempt++` ループで制御される。

```go
// main.go:582-606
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
        // error logged to _errors.log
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

Sources: [main.go:582-606]()

### 成功判定の条件

リトライループにおける「成功」の判定は2段階で行われる。

| 条件 | 内容 |
|------|------|
| `claudeCall` の終了コード | `cmd.Run()` がエラーを返さないこと |
| ファイルサイズ | 生成されたファイルが100バイト以上であること |

Claudeはページ内容をファイルシステムに直接書き込む（`Write` ツールを使用）。ファイルが存在しない場合、または100バイト未満の場合は、部分的な失敗とみなしてリトライが発動する。

Sources: [main.go:600-606]()

### リトライ前のファイル削除

リトライの各試行前に `os.Remove(filename)` を呼び出して前回の不完全なファイルを削除する。これにより、Claude が前回の不完全な出力に続けて書き込む状況を防止する。

Sources: [main.go:592]()

### リトライ時のプログレス表示

リトライ中はプログレス表示が更新され、ユーザーにリトライ回数を通知する。

```
🔄 5/20 Overview (retry 2)
```

Sources: [main.go:587-588]()

## エラーログ（_errors.log）

### appendError 関数

全リトライが失敗した場合、`appendError` 関数が呼び出され、エラーが `_errors.log` に記録される。

```go
// main.go:462-470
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

### エラーログの出力形式

`_errors.log` ファイルは `wikiDir`（出力ディレクトリ内のプロジェクトサブディレクトリ）に配置され、以下の形式でエラーが追記される。

```
[14:32:07] Page 3/20: Overview — failed after 3 attempts
[14:45:12] Page 11/20: API Reference — failed after 3 attempts
```

| フィールド | 内容 |
|-----------|------|
| `[HH:MM:SS]` | タイムスタンプ（24時間表示） |
| `Page X/Y` | ページのインデックスと総ページ数 |
| ページタイトル | 失敗したページのタイトル |
| リトライ回数 | 試行した最大回数（常に3） |

Sources: [main.go:610]()

### スタブページの書き込み

エラーログへの記録と同時に、失敗したページに対してスタブファイルが書き込まれる。これにより、Wikiのナビゲーション構造が壊れることを防ぐ。

```go
// main.go:611
os.WriteFile(filename, []byte(fmt.Sprintf("# %s\n\n*Content generation failed after %d attempts*\n", page.Title, maxRetries)), 0644)
```

スタブページは `# ページタイトル` のヘッダーと、生成失敗を示すイタリック体のメッセージで構成される。

Sources: [main.go:611]()

## -retry フラグによるリトライ専用モード

### 概要

`-retry` フラグは、前回の実行で失敗したページのみを再生成するための専用モードを提供する。このモードでは、成功済みのページは再生成されないため、大規模なWikiの一部が失敗した場合に効率的な回復が可能となる。

```go
// main.go:902
flag.BoolVar(&retryFailed, "retry", false, "retry only failed pages in existing wiki-output")
```

Sources: [main.go:902]()

### retryFailedPages 関数の動作フロー

```mermaid
flowchart TD
    A["-retry フラグ検出"] --> B["outputDir 配下のプロジェクトDir スキャン"]
    B --> C["各 .md ファイルを検査"]
    C --> D{"Content generation failed 含む?"}
    D -->|Yes| E[失敗ページリストに追加]
    D -->|No| F{"ファイルサイズ < 200B?"}
    F -->|Yes| E
    F -->|No| G[スキップ]
    E --> H[プロジェクト別にグループ化]
    H --> I["Home.md からページ情報取得"]
    I --> J["claudeCall でページ再生成"]
    J --> K{"ファイルサイズ >= 100B?"}
    K -->|Yes| L["✅ 再生成成功"]
    K -->|No| M["❌ 再生成失敗をログ出力"]
    L --> N[次ページへ]
    M --> N
```

Sources: [main.go:743-877]()

### 失敗ページの検出ロジック

`retryFailedPages` は以下の2条件のいずれかを満たすファイルを「失敗」と判定する。

```go
// main.go:772-773
if strings.Contains(string(content), "Content generation failed") || len(content) < 200 {
```

| 判定条件 | 説明 |
|---------|------|
| `"Content generation failed"` 文字列を含む | 前回のスタブページ書き込みによるもの |
| ファイルサイズが200バイト未満 | 正常なWikiページとして不十分 |

Sources: [main.go:772-773]()

### Home.md からのメタデータ取得

リトライ専用モードでは、ページの説明文を `Home.md` から再構築する。これにより、元の構造決定フェーズを再実行することなく、適切なプロンプトでページを再生成できる。

```go
// main.go:810-825
homeContent, _ := os.ReadFile(filepath.Join(projectDir, "Home.md"))
homeStr := string(homeContent)

// ...
for _, line := range strings.Split(homeStr, "\n") {
    if strings.Contains(line, fmt.Sprintf("[%s]", page.title)) || strings.Contains(line, fmt.Sprintf("(%s)", page.filename)) {
        if idx := strings.Index(line, "— "); idx != -1 {
            desc = line[idx+len("— "):]
        }
        break
    }
}
```

Sources: [main.go:810-825]()

### クローン済みリポジトリの再利用

`retryFailedPages` は `cloneDir` 配下の既存のクローン済みディレクトリを自動的に再利用する。これにより、失敗ページのリトライ時にリポジトリを再クローンする必要がなく、処理が高速化される。

```go
// main.go:801-806
cloneEntries, _ := os.ReadDir(cloneDir)
for _, ce := range cloneEntries {
    if ce.IsDir() {
        repoDirs = append(repoDirs, filepath.Join(cloneDir, ce.Name()))
    }
}
```

Sources: [main.go:801-806]()

## インクリメンタル保存戦略

### 構造情報の即時保存

Wikiの構造（ページリスト）が決定された直後、ページ生成が開始される前に `Home.md` と `_Sidebar.md` が即時書き込まれる。これにより、ページ生成フェーズが中断された場合でも、Wiki全体の骨格が保全される。

```go
// main.go:547-548
// Write Home.md and _Sidebar.md immediately
writeHomeAndSidebar(wikiDir, projectName, structureContent, allPages, repos)
```

Sources: [main.go:547-548]()

### ページ単位の個別保存

各ページは生成が完了した時点で即座にファイルシステムに書き込まれる。Claudeが `Write` ツールを使用してファイルに直接書き込む設計になっているため、`claudeCall` の完了と同時にディスク上に保存が行われる。並列処理中でも、完了したページは他のページの生成完了を待たずに保存される。

```mermaid
sequenceDiagram
    participant Main as メインプロセス
    participant G1 as ゴルーチン1
    participant G2 as ゴルーチン2
    participant FS as ファイルシステム

    Main->>FS: Home.md / _Sidebar.md 書き込み
    Main->>G1: ページ1 生成開始
    Main->>G2: ページ2 生成開始
    G1->>FS: ページ1.md 書き込み (即時)
    G2->>FS: ページ2.md 書き込み (即時)
    G1-->>Main: 完了通知
    G2-->>Main: 完了通知
    Main->>FS: 最終ステータス集計
```

Sources: [main.go:565-617]()

### 最終ステータス集計

全ページの生成完了後、ファイルシステム上の各ページファイルを検査し、最終的なステータスが集計される。この時点でのファイルサイズ閾値は200バイトに設定されている。

```go
// main.go:620-631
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

Sources: [main.go:620-631]()

## エラーハンドリング処理のまとめ

```mermaid
flowchart TD
    subgraph ページ生成ループ
        A[attempt = 1] --> B[前回ファイル削除]
        B --> C[claudeCall 実行]
        C --> D{エラーあり?}
        D -->|Yes| E{attempt < 3?}
        D -->|No| F{ファイルサイズ >= 100B?}
        F -->|Yes| G[success = true / break]
        F -->|No| E
        E -->|Yes| H[attempt++]
        H --> B
        E -->|No| I[appendError 呼び出し]
        I --> J[スタブページ書き込み]
    end

    subgraph エラーログ
        I --> K["_errors.log に追記"]
        K --> L["[HH:MM:SS] Page N/M: Title — failed after 3 attempts"]
    end

    subgraph 最終集計
        G --> M[failedCount += 0]
        J --> N[failedCount++]
        M --> O[result.Status = ok]
        N --> P[result.Status = failed]
    end
```

## ファイルサイズ閾値の比較

wikigenでは複数の箇所でファイルサイズ閾値を使用して成功可否を判定している。

| 使用箇所 | 閾値 | 目的 |
|---------|------|------|
| ページ生成リトライ（`generateWiki`） | 100バイト | リトライ即時判定（緩い条件） |
| 最終ステータス集計（`generateWiki`） | 200バイト | 品質チェック（厳しい条件） |
| リトライ専用モード検出（`retryFailedPages`） | 200バイト | 失敗ページ識別 |
| リトライ専用モード検証（`retryFailedPages`） | 100バイト | 再生成後の確認 |

Sources: [main.go:602](), [main.go:623](), [main.go:773](), [main.go:867]()

## GitHub Actions での活用

`-retry` フラグは GitHub Actions ワークフローにおいて、初回生成の後に失敗ページのみを回収するステップとして使用される。これにより、CI パイプラインでの信頼性が向上する。詳細は [GitHub Actions Integration](GitHub-Actions-Integration) を参照されたい。

```yaml
# .github/workflows/wiki.yml (概念的な使用例)
- name: Generate wiki
  run: wikigen -r owner/repo

- name: Retry failed pages
  run: wikigen -retry
```

## 出力ディレクトリ構造とエラーファイル

エラーが発生した場合の出力ディレクトリ構造を以下に示す。

```
wiki-output/
└── project-name/
    ├── Home.md              # 構造決定後即時生成
    ├── _Sidebar.md          # 構造決定後即時生成
    ├── _errors.log          # 失敗ページのエラーログ
    ├── Page-A.md            # 正常生成済みページ
    ├── Page-B.md            # スタブページ（生成失敗）
    └── Page-C.md            # 正常生成済みページ
```

`_errors.log` の存在とその内容は、`-retry` フラグ使用時の失敗ページ特定にも活用できる手がかりとなる（直接的な検出ロジックはファイル内容に基づく）。

Sources: [main.go:462-470](), [main.go:547-548](), [main.go:611]()

## 関連ページ

- [Architecture & Design](Architecture-Design) — wikigenの全体アーキテクチャと2フェーズ生成フロー
- [Parallel Processing & Concurrency](Parallel-Processing-Concurrency) — ゴルーチンとセマフォによる並列ページ生成
- [CLI Usage & Commands](CLI-Usage-Commands) — `-retry`、`-dry-run`、`-pp` などのCLIフラグ全リファレンス
- [GitHub Actions Integration](GitHub-Actions-Integration) — CI/CDパイプラインでのリトライ活用パターン
- [Output Format & Wiki Structure](Output-Format-Wiki-Structure) — `_errors.log`、`Home.md`、`_Sidebar.md` を含む出力ファイル構成
- [JSON Output & Structured Results](JSON-Output-Structured-Results) — 失敗ページ数を含むJSON出力の `failed` フィールド
- [Claude Code Integration](Claude-Code-Integration) — claudeCallの内部実装とエラー発生源
