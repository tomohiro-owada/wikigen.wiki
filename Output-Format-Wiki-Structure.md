# Output-Format-Wiki-Structure

wikigen が生成する出力は、GitHub Wiki と完全に互換性のある構造を持つ。本ページでは、出力ディレクトリの構成、各ファイルの役割と内容形式、ファイル命名規則、およびそれらを生成するコードの詳細を解説する。出力フォーマットを理解することで、生成されたWikiをGitHub上のリポジトリWikiとして直接利用したり、スクリプトから結果を処理したりすることが容易になる。

生成処理の概要については [Wiki Generation Processing Flow](Wiki-Generation-Processing-Flow) を、エラー処理の詳細については [Error Handling & Retry Mechanism](Error-Handling-Retry-Mechanism) を、進捗追跡とJSON出力については [Progress Tracking & Output Modes](Progress-Tracking-Output-Modes) を参照のこと。

## 出力ディレクトリ構造

### ディレクトリ配置

wikigen は、すべての出力ファイルを単一のフラットなディレクトリに格納する。サブディレクトリは作成されない。デフォルトの出力先は `./wiki-output/{projectName}/` であり、`-o` フラグで変更可能である。

```
wiki-output/
└── {projectName}/
    ├── Home.md          # ランディングページ（目次）
    ├── _Sidebar.md      # ナビゲーションサイドバー
    ├── {PageFilename}.md  # 個別ページ（複数）
    └── _errors.log      # エラーログ（エラー発生時のみ）
```

ディレクトリは `os.MkdirAll` によって `0755` のパーミッションで作成される。各ファイルは `os.WriteFile` によって `0644` のパーミッションで書き込まれる。

Sources: [main.go:549-553]()

### ディレクトリ作成コード

```go
// Create output directory
wikiDir, _ := filepath.Abs(filepath.Join(outputDir, projectName))
if err := os.MkdirAll(wikiDir, 0755); err != nil {
    return result, fmt.Errorf("mkdir: %w", err)
}
result.OutputDir = wikiDir
```

Sources: [main.go:548-553]()

## ファイル一覧と役割

### ファイル種別の概要

| ファイル名 | 必須/任意 | 役割 |
|---|---|---|
| `Home.md` | 必須 | ランディングページ。プロジェクト名・説明・ページ一覧を表示 |
| `_Sidebar.md` | 必須 | GitHub Wiki のナビゲーションサイドバー |
| `{PageFilename}.md` | 必須（複数） | 各Wikiページのコンテンツ |
| `_errors.log` | 任意 | ページ生成失敗時のエラーログ |

### ファイル書き込みのタイミング

```mermaid
flowchart TD
    A[generateWiki 開始] --> B[出力ディレクトリ作成]
    B --> C[Phase 1: 構造決定]
    C --> D[XMLパース]
    D --> E[Home.md 書き込み]
    E --> F[_Sidebar.md 書き込み]
    F --> G[Phase 2: ページ生成]
    G --> H{成功?}
    H -->|成功| I[PageFilename.md 書き込み]
    H -->|失敗| J[_errors.log 追記]
    J --> K[フォールバックコンテンツ書き込み]
    I --> L[全ページ完了]
    K --> L
```

Sources: [main.go:576-641]()

## Home.md — ランディングページ

### 構造と内容

`Home.md` はWikiのトップページとして機能し、プロジェクトの概要とすべてのページへのリンクを提供する。`writeHomeAndSidebar()` 関数によって Phase 1（構造決定）完了直後に書き込まれる。

**Home.md の構成要素：**

| セクション | 内容 | 条件 |
|---|---|---|
| `# {projectName}` | プロジェクト名の見出し | 常に出力 |
| 説明文 | XMLの `<description>` タグから抽出 | 存在する場合のみ |
| `## Repositories` | リポジトリ一覧 | 複数リポジトリの場合のみ |
| `Generated: {timestamp}` | 生成日時 (`2006-01-02 15:04:05` 形式) | 常に出力 |
| `## Pages` | ページ一覧（タイトル・説明付きリンク） | 常に出力 |

### Home.md 生成コード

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

Sources: [main.go:669-688]()

### Home.md の出力例

```markdown
# my-project

このプロジェクトはAPIサーバーとフロントエンドで構成されます。

## Repositories

- owner/api-server
- owner/frontend

Generated: 2024-01-15 10:30:00

## Pages

- [System Overview](System-Overview) — システム全体の概要と主要コンポーネント
- [API Reference](API-Reference) — REST APIエンドポイントの詳細
- [Configuration](Configuration) — 設定ファイルとオプション
```

## _Sidebar.md — ナビゲーションサイドバー

### 役割と構造

`_Sidebar.md` は GitHub Wiki の特別なファイルであり、すべてのページで共通して表示されるサイドバーナビゲーションを定義する。`Home.md` と同じ `writeHomeAndSidebar()` 関数内で同時に生成される。

**_Sidebar.md の構成：**

```markdown
**[Home](Home)**

---

- [PageTitle1](PageFilename1)
- [PageTitle2](PageFilename2)
- [PageTitle3](PageFilename3)
```

### _Sidebar.md 生成コード

```go
var sidebar strings.Builder
sidebar.WriteString("**[Home](Home)**\n\n---\n\n")
for _, page := range allPages {
    sidebar.WriteString(fmt.Sprintf("- [%s](%s)\n", page.Title, page.Filename))
}
os.WriteFile(filepath.Join(wikiDir, "_Sidebar.md"), []byte(sidebar.String()), 0644)
```

Sources: [main.go:690-695]()

### GitHub Wiki でのサイドバー表示

```mermaid
flowchart TD
    A[GitHub Wiki ページ] --> B[本文コンテンツ]
    A --> C[_Sidebar.md]
    C --> D[Home リンク]
    C --> E[ページ1リンク]
    C --> F[ページ2リンク]
    C --> G[ページ N リンク]
```

`_Sidebar.md` の先頭アンダースコアは GitHub Wiki の慣例であり、ナビゲーション要素として認識される。

## 個別ページファイル — {PageFilename}.md

### ファイル生成プロセス

個別ページファイルは Phase 2 において Claude Code によって生成される。各ページは並行して処理され、最大3回のリトライが実施される。

```go
filename := filepath.Join(wikiDir, page.Filename+".md")
maxRetries := 3
var success bool

for attempt := 1; attempt <= maxRetries; attempt++ {
    os.Remove(filename)
    _, err := claudeCall(claudePath, model, repoDirs, "", pagePrompt(*page, allPages, projectName, repos, language), wikiDir)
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
```

Sources: [main.go:610-636]()

### 成功判定基準

ページの成功・失敗は最終的に以下の基準で判定される：

```go
fileInfo, err := os.Stat(filepath.Join(wikiDir, p.Filename+".md"))
if err != nil || fileInfo.Size() < 200 {
    result.Pages[i].Status = "failed"
} else {
    result.Pages[i].Status = "ok"
    result.Pages[i].Size = int(fileInfo.Size())
}
```

**生成中の判定：** ファイルサイズが100バイト以上であれば成功とみなす（`len(written) > 100`）。
**最終判定：** 全ページ完了後、ファイルサイズが200バイト未満であれば失敗とみなす（`fileInfo.Size() < 200`）。

Sources: [main.go:650-659]()

### フォールバックコンテンツ

すべてのリトライが失敗した場合、以下のフォールバックコンテンツが書き込まれる：

```go
os.WriteFile(filename, []byte(fmt.Sprintf(
    "# %s\n\n*Content generation failed after %d attempts*\n",
    page.Title, maxRetries,
)), 0644)
```

Sources: [main.go:640]()

## ファイル命名規則

### titleToFilename() 関数

ページのファイル名は `titleToFilename()` 関数によってタイトルから生成される。XMLレスポンス中に `<filename>` タグが存在する場合はその値が使用され、存在しない場合はタイトルから自動生成される。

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

Sources: [main.go:472-479]()

### 文字変換ルール

| 入力文字 | 出力 | 説明 |
|---|---|---|
| ` `（半角スペース） | `-` | ハイフンに変換 |
| `/` | `-` | スラッシュをハイフンに変換 |
| `\` | `-` | バックスラッシュをハイフンに変換 |
| `:` | `-` | コロンをハイフンに変換 |
| `*` | （削除） | アスタリスクを除去 |
| `?` | （削除） | 疑問符を除去 |
| `"` | （削除） | 引用符を除去 |
| `<` | （削除） | 小なり記号を除去 |
| `>` | （削除） | 大なり記号を除去 |
| `\|` | （削除） | パイプ記号を除去 |
| `（` | `-` | 全角開き括弧をハイフンに変換 |
| `）` | （削除） | 全角閉じ括弧を除去 |
| `・` | `-` | 中点をハイフンに変換 |
| `　`（全角スペース） | `-` | 全角スペースをハイフンに変換 |

### ファイル名変換例

| タイトル | 生成されるファイル名 |
|---|---|
| `System Overview` | `System-Overview.md` |
| `API Reference: v2` | `API-Reference--v2.md` |
| `設定・オプション` | `設定-オプション.md` |
| `Input/Output Format` | `Input-Output-Format.md` |

### ファイル名の格納と利用

`WikiPage` 構造体の `Filename` フィールドには `.md` 拡張子を含まない形でファイル名が格納される。実際にファイルを書き込む際に `.md` 拡張子が付与される。

```go
type WikiPage struct {
    ID          string
    Title       string
    Filename    string  // .md 拡張子なし
    Description string
    Content     string
}
```

Sources: [main.go:62-68]()

## _errors.log — エラーログ

### ファイル仕様

`_errors.log` はページ生成が失敗した場合にのみ作成される。`os.O_CREATE|os.O_WRONLY|os.O_APPEND` フラグで開かれるため、実行のたびに追記される形式をとる。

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

### ログフォーマット

各エントリは以下の形式で記録される：

```
[HH:MM:SS] エラーメッセージ
```

**記録される内容の例：**

```
[10:30:45] Page 3/10: API Reference — failed after 3 attempts
[10:35:12] Page 7/10: Configuration Guide — failed after 3 attempts
```

エラーメッセージは `fmt.Sprintf("Page %d/%d: %s — failed after %d attempts", idx+1, len(allPages), page.Title, maxRetries)` によって生成される。

Sources: [main.go:639]()

### エラーログの存在確認

`_errors.log` が存在する場合、Wikiの生成中に少なくとも1件のページ生成失敗があったことを示す。リトライモード (`--retry`) を使用することで、失敗したページのみを再生成できる。詳細は [Error Handling & Retry Mechanism](Error-Handling-Retry-Mechanism) を参照のこと。

## XMLパースとページ構造

### parsePages() 関数

Claude Code が生成するXML構造から `parsePages()` 関数がページ情報を抽出する。

```go
func parsePages(xml string) []WikiPage {
    var pages []WikiPage
    remaining := xml
    for {
        pageStart := strings.Index(remaining, "<page id=\"")
        if pageStart == -1 {
            break
        }
        // id属性の抽出
        idStart := strings.Index(remaining, "\"") + 1
        idEnd := strings.Index(remaining[idStart:], "\"") + idStart
        id := remaining[idStart:idEnd]

        title := extractTag(remaining, "title")
        filename := extractTag(remaining, "filename")
        desc := extractTag(remaining, "description")

        if filename == "" && title != "" {
            filename = titleToFilename(title)
        }
        // ...
    }
    return pages
}
```

Sources: [main.go:420-455]()

### XML入力の期待される形式

```xml
<wiki_structure>
  <description>プロジェクトの説明</description>
  <page id="1">
    <title>System Overview</title>
    <filename>System-Overview</filename>
    <description>システム全体の概要と主要コンポーネント</description>
  </page>
  <page id="2">
    <title>API Reference</title>
    <filename>API-Reference</filename>
    <description>REST APIエンドポイントの詳細</description>
  </page>
</wiki_structure>
```

`<filename>` タグが省略された場合、`<title>` の値が `titleToFilename()` によって変換される。

## データ構造

### WikiResult 構造体

生成結果全体を表す構造体。JSON出力モードではこの構造体がシリアライズされる。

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

### WikiPageResult 構造体

各ページの生成結果を表す構造体。

```go
type WikiPageResult struct {
    Title    string `json:"title"`
    Filename string `json:"filename"`
    Size     int    `json:"size"`
    Status   string `json:"status"`
}
```

`Status` フィールドは `"pending"` → `"ok"` または `"failed"` と遷移する。`Size` はファイルサイズ（バイト数）であり、失敗した場合は `0` となる。

Sources: [main.go:128-133]()

### データ構造の関係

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
    class WikiPage {
        +string ID
        +string Title
        +string Filename
        +string Description
        +string Content
    }
    WikiResult "1" --> "*" WikiPageResult : contains
    WikiPage --> WikiPageResult : converted to
```

## 出力ファイル生成フロー

```mermaid
sequenceDiagram
    participant GW as generateWiki
    participant FS as ファイルシステム
    participant CC as Claude Code
    participant WHS as writeHomeAndSidebar

    GW->>FS: MkdirAll(wikiDir, 0755)
    GW->>CC: claudeCall(structurePrompt)
    CC-->>GW: XML構造レスポンス
    GW->>GW: parsePages(xml)
    GW->>WHS: writeHomeAndSidebar(pages)
    WHS->>FS: WriteFile("Home.md", 0644)
    WHS->>FS: WriteFile("_Sidebar.md", 0644)
    loop 各ページ（並行）
        GW->>CC: claudeCall(pagePrompt)
        CC->>FS: WriteFile("{Filename}.md", 0644)
        GW->>FS: ReadFile("{Filename}.md")
        alt サイズ < 100バイト
            GW->>FS: appendError("_errors.log")
            GW->>FS: WriteFile("{Filename}.md", フォールバック)
        end
    end
```

Sources: [main.go:555-665]()

## ドライランモードでの出力

`--dry-run` フラグが指定された場合、Phase 1（構造決定）のみが実行される。`Home.md` と `_Sidebar.md` は書き込まれるが、個別ページファイルは生成されない。

```go
if dryRun {
    result.Status = "dry-run"
    fmt.Fprintf(os.Stderr, "\n[%s] Dry run: %d pages planned in %s/\n",
        projectName, len(allPages), wikiDir)
    progress.done(projectName)
    return result, nil
}
```

Sources: [main.go:587-592]()

**ドライランモードでの出力ファイル：**

```
wiki-output/
└── {projectName}/
    ├── Home.md       ← 生成される（ページ一覧付き）
    └── _Sidebar.md   ← 生成される
    # 個別ページファイルは生成されない
```

## GitHub Wiki との互換性

### GitHub Wiki のファイル構造要件

GitHub Wiki は以下のファイル名規則を持つ：

| ファイル名 | GitHub Wiki での役割 |
|---|---|
| `Home.md` | トップページ（`/wiki` でアクセス） |
| `_Sidebar.md` | 全ページ共通のサイドバー |
| `{PageName}.md` | 個別ページ（`/wiki/{PageName}` でアクセス） |
| `_Footer.md` | 全ページ共通のフッター（wikigen は生成しない） |

wikigen の出力はこの規則に完全に準拠しており、生成されたファイルをGitHub Wikiリポジトリに直接プッシュして使用できる。

### GitHub Actions との連携

CI/CDパイプラインで wikigen を実行し、生成されたファイルをGitHub Wikiにデプロイする方法については [Build & Deployment](Build-Deployment) を参照のこと。

## 関連ページ

- [Wiki Generation Processing Flow](Wiki-Generation-Processing-Flow) — 二段階生成プロセスとプロンプトエンジニアリングの詳細
- [Error Handling & Retry Mechanism](Error-Handling-Retry-Mechanism) — `_errors.log` の活用方法とリトライモードの詳細
- [Progress Tracking & Output Modes](Progress-Tracking-Output-Modes) — JSON出力モードと `WikiResult` 構造体の活用
- [Architecture & Design](Architecture-Design) — 全体アーキテクチャと生成パイプラインの概要
- [CLI Usage & Commands](CLI-Usage-Commands) — 出力ディレクトリ指定やドライランフラグの使用方法
- [Multi-Repository Wiki Support](Multi-Repository-Wiki-Support) — 複数リポジトリを単一Wikiに統合する際の出力構造
