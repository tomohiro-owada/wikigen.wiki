# Output-Format-and-Structure

本ページでは、wikigenが生成する出力ファイルの構造と形式について詳細に説明する。生成されるファイルの種類（`Home.md`、`_Sidebar.md`、個別ページ）、ファイル名変換規則、ディレクトリ構成、GitHub Wiki形式のクロスページリンク、およびエラーログの配置場所を網羅的に解説する。

本ページで説明する出力形式は、[GitHub Wiki Integration and Deployment](GitHub-Wiki-Integration)と密接に関連する。生成された出力ディレクトリの内容は、そのままGitHub Wikiリポジトリとして利用できる形式に準拠している。また、出力生成処理の全体的な流れについては[Wiki Generation Pipeline and Claude Integration](Wiki-Generation-Pipeline)を参照されたい。

## 出力ディレクトリ構成

### 基本ディレクトリ構造

wikigenはすべての出力を`outputDir`（デフォルト: `./wiki-output`）配下のプロジェクト名ディレクトリに書き込む。

```
wiki-output/
└── {projectName}/
    ├── Home.md
    ├── _Sidebar.md
    ├── {Page-Filename}.md
    ├── {Page-Filename}.md
    ├── ...
    └── _errors.log         （生成失敗時のみ作成）
```

出力ディレクトリは`generateWiki`関数内で以下のように作成される（Sources: [main.go:518-521]()）:

```go
wikiDir, _ := filepath.Abs(filepath.Join(outputDir, projectName))
if err := os.MkdirAll(wikiDir, 0755); err != nil {
    return result, fmt.Errorf("mkdir: %w", err)
}
```

### プロジェクト名とディレクトリ名の対応

| モード | プロジェクト名の決定方法 | 出力例 |
|--------|--------------------------|--------|
| スタンドアロン（単一リポジトリ） | `owner_repo` 形式 | `wiki-output/octocat_hello-world/` |
| グループ化（複数リポジトリ） | `repos.txt`に指定されたプロジェクト名 | `wiki-output/MyProject/` |
| `-local`フラグ使用時 | コマンドラインで指定したプロジェクト名 | `wiki-output/specified-name/` |

グループ化モードの詳細については[Multi-Repository and Grouped Wiki Support](Multi-Repository-Support)を参照されたい。

```mermaid
flowchart TD
    A[outputDir引数] --> B[filepath.Join]
    C[projectName] --> B
    B --> D[wikiDir絶対パス]
    D --> E[os.MkdirAll]
    E --> F[ディレクトリ作成]
    F --> G[Home.md書き込み]
    F --> H[_Sidebar.md書き込み]
    F --> I[個別ページ書き込み]
    F --> J[_errors.log書き込み]
```

## 生成ファイルの種類

### Home.md

`Home.md`はGitHub Wikiのトップページとして機能する特別なファイルである。`writeHomeAndSidebar`関数によって生成され、ページ一覧が確定した直後（個別ページの生成開始前）に書き込まれる。

**生成タイミング**: 構造決定フェーズ完了直後（Sources: [main.go:545-546]()）

```go
// Write Home.md and _Sidebar.md immediately
writeHomeAndSidebar(wikiDir, projectName, structureContent, allPages, repos)
```

**ファイル内容の構造**（Sources: [main.go:638-657]()）:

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

**Home.mdの構成要素**:

| セクション | 内容 | 条件 |
|-----------|------|------|
| `# {projectName}` | プロジェクトタイトル | 常に出力 |
| description | Claude生成のプロジェクト説明文 | XMLに`<description>`タグが存在する場合 |
| `## Repositories` | リポジトリ一覧 | マルチリポジトリ（`repos`が2件以上）の場合のみ |
| `Generated: {datetime}` | 生成日時（`2006-01-02 15:04:05`形式） | 常に出力 |
| `## Pages` | 全ページへのリンク一覧（説明付き） | 常に出力 |

**Home.mdの出力例**:

```markdown
# MyProject

このプロジェクトは...（Claude生成の説明）

Generated: 2026-03-14 10:30:00

## Pages

- [System Overview](System-Overview) — プロジェクトの概要を説明するページ
- [Installation and Setup](Installation-and-Setup) — インストール手順
```

### _Sidebar.md

`_Sidebar.md`はGitHub Wikiのサイドバーナビゲーションとして機能する特別なファイルである。すべてのページへのリンクを含む（Sources: [main.go:659-664]()）:

```go
var sidebar strings.Builder
sidebar.WriteString("**[Home](Home)**\n\n---\n\n")
for _, page := range allPages {
    sidebar.WriteString(fmt.Sprintf("- [%s](%s)\n", page.Title, page.Filename))
}
os.WriteFile(filepath.Join(wikiDir, "_Sidebar.md"), []byte(sidebar.String()), 0644)
```

**_Sidebar.mdの出力例**:

```markdown
**[Home](Home)**

---

- [System Overview](System-Overview)
- [Installation and Setup](Installation-and-Setup)
- [CLI Reference and Usage](CLI-Reference-and-Usage)
```

### 個別ページファイル

各WikiページはClaudeのWriteツールによって直接ファイルとして書き込まれる。ファイルのパスは以下の形式となる（Sources: [main.go:579]()）:

```go
filename := filepath.Join(wikiDir, page.Filename+".md")
```

- **拡張子**: 常に`.md`（Markdown形式）
- **ファイル名**: `page.Filename`フィールドの値（後述のファイル名変換規則に従う）

個別ページが正常に生成されたかどうかは、ファイルが存在し、かつサイズが100バイトを超えているかで判定される（Sources: [main.go:599-604]()）:

```go
written, readErr := os.ReadFile(filename)
if readErr == nil && len(written) > 100 {
    page.Content = string(written)
    success = true
    break
}
```

生成失敗時（3回のリトライ後も失敗）は、エラー内容を示すプレースホルダーファイルが書き込まれる（Sources: [main.go:609]()）:

```go
os.WriteFile(filename, []byte(fmt.Sprintf("# %s\n\n*Content generation failed after %d attempts*\n", page.Title, maxRetries)), 0644)
```

### _errors.log

`_errors.log`はページ生成が失敗した場合に作成されるエラーログファイルである。すべてのエラーはタイムスタンプ付きで追記形式（`O_APPEND`）で記録される（Sources: [main.go:462-470]()）:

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

**ログエントリの形式**:
```
[HH:MM:SS] Page N/M: {ページタイトル} — failed after 3 attempts
```

**ログ出力例**:
```
[10:45:23] Page 3/12: Authentication and Security — failed after 3 attempts
[10:47:51] Page 7/12: Performance Tuning — failed after 3 attempts
```

エラーハンドリングの全体像については[Error Handling and Recovery](Error-Handling-and-Recovery)を参照されたい。

## ファイル名変換規則

### titleToFilename関数

ページタイトルからファイル名への変換は`titleToFilename`関数によって行われる（Sources: [main.go:451-458]()）:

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

### 変換規則一覧

| 入力文字 | 変換結果 | 説明 |
|----------|----------|------|
| ` `（半角スペース） | `-` | ハイフンに変換 |
| `/` | `-` | スラッシュをハイフンに変換 |
| `\` | `-` | バックスラッシュをハイフンに変換 |
| `:` | `-` | コロンをハイフンに変換 |
| `*` | `""` | アスタリスクを削除 |
| `?` | `""` | 疑問符を削除 |
| `"` | `""` | ダブルクォートを削除 |
| `<` | `""` | 山括弧（開）を削除 |
| `>` | `""` | 山括弧（閉）を削除 |
| `\|` | `""` | パイプを削除 |
| `（` | `-` | 全角括弧（開）をハイフンに変換 |
| `）` | `""` | 全角括弧（閉）を削除 |
| `・` | `-` | 中点をハイフンに変換 |
| `　`（全角スペース） | `-` | 全角スペースをハイフンに変換 |

### 変換例

| タイトル | 生成ファイル名 |
|----------|--------------|
| `API Specification` | `API-Specification` |
| `Error Handling and Recovery` | `Error-Handling-and-Recovery` |
| `Authentication: OAuth/PAT` | `Authentication--OAuth-PAT` |
| `システム概要（入門）` | `システム概要-入門-` |
| `データ・フロー` | `データ-フロー` |

### 自動生成と明示的指定

XMLの`<filename>`タグが空の場合、タイトルから自動的にファイル名が生成される（Sources: [main.go:417-419]()）:

```go
if filename == "" && title != "" {
    filename = titleToFilename(title)
}
```

Claudeがページ構造XMLに`<filename>`タグを明示的に指定した場合は、その値がそのまま使用される。

```mermaid
flowchart TD
    A[XMLの<filename>タグ] --> B{値が存在するか}
    B -- あり --> C[XMLの値をそのまま使用]
    B -- なし --> D[titleToFilename関数]
    E[<title>タグの値] --> D
    D --> F[スペース → ハイフン変換]
    F --> G[特殊文字の削除/変換]
    G --> H[最終ファイル名]
    C --> H
    H --> I[{filename}.md として書き込み]
```

## クロスページリンク形式

### GitHub Wiki リンク構文

wikigenが生成するすべてのリンクはGitHub Wiki形式（`.md`拡張子なし）に準拠している。

**形式**: `[ページタイトル](ファイル名)`

```markdown
[Page Title](Page-Filename)
```

### リンクの使用箇所

**Home.mdのページ一覧**（Sources: [main.go:654-655]()）:
```go
home.WriteString(fmt.Sprintf("- [%s](%s) — %s\n", page.Title, page.Filename, page.Description))
```

**_Sidebar.mdのナビゲーション**（Sources: [main.go:661-662]()）:
```go
sidebar.WriteString(fmt.Sprintf("- [%s](%s)\n", page.Title, page.Filename))
```

**_Sidebar.mdのホームリンク**（Sources: [main.go:660]()）:
```go
sidebar.WriteString("**[Home](Home)**\n\n---\n\n")
```

**ページ生成プロンプト内の参照リスト**（Sources: [main.go:280-283]()）:
```go
for _, p := range allPages {
    if p.ID != page.ID {
        pageList.WriteString(fmt.Sprintf("- [%s](%s) — %s\n", p.Title, p.Filename, p.Description))
    }
}
```

### リンク形式の指定

ページコンテンツ生成プロンプトにも明示的にGitHub Wiki形式が指定されている（Sources: [main.go:304]()）:

```
When referencing other pages, use GitHub Wiki link format: [Page Title](Page-Filename)
```

これにより、Claudeが生成する個別ページのコンテンツ内でも一貫したリンク形式が使用される。

## ファイル生成フロー

### 生成シーケンス

```mermaid
sequenceDiagram
    participant Main as メイン処理
    participant Claude as Claude CLI
    participant FS as ファイルシステム

    Main->>Claude: 構造決定プロンプト送信
    Claude-->>Main: XML構造レスポンス
    Main->>Main: parsePages() でXML解析
    Main->>FS: Home.md 書き込み
    Main->>FS: _Sidebar.md 書き込み
    loop 各ページ（並列）
        Main->>Claude: ページ生成プロンプト送信
        Claude->>FS: {Filename}.md 書き込み（Writeツール）
        Main->>FS: ファイル存在・サイズ確認
        alt 失敗（100バイト未満）
            Main->>Claude: リトライ（最大3回）
            alt 3回失敗
                Main->>FS: _errors.log 追記
                Main->>FS: プレースホルダー書き込み
            end
        end
    end
    Main->>FS: 全ページのサイズ確認（200バイト閾値）
```

### ページステータス判定

ページ生成完了後、各ファイルのステータスが最終的に判定される（Sources: [main.go:619-629]()）:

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

| ステータス | 条件 | 説明 |
|-----------|------|------|
| `pending` | 生成開始前 | 初期状態 |
| `ok` | ファイルが存在し、200バイト以上 | 正常生成 |
| `failed` | ファイルが存在しない、または200バイト未満 | 生成失敗 |

ステータス確認の閾値については、生成中の検証（100バイト）と最終ステータス判定（200バイト）で異なる値が使用されている点に注意が必要である。

## WikiPageデータ構造

### WikiPage構造体

個々のWikiページのメタデータは`WikiPage`構造体で管理される（Sources: [main.go:62-68]()）:

```go
type WikiPage struct {
    ID          string  // XMLの page id 属性値
    Title       string  // ページタイトル
    Filename    string  // 出力ファイル名（拡張子なし）
    Description string  // 短い説明文
    Content     string  // 生成されたページ内容
}
```

### WikiPageResult構造体

JSON出力モードでは`WikiPageResult`構造体に変換されて出力される（Sources: [main.go:107-112]()）:

```go
type WikiPageResult struct {
    Title    string `json:"title"`
    Filename string `json:"filename"`
    Size     int    `json:"size"`
    Status   string `json:"status"`
}
```

JSONによる統合の詳細については[JSON Output and Integration](JSON-Output-and-Integration)を参照されたい。

```mermaid
classDiagram
    class WikiPage {
        +string ID
        +string Title
        +string Filename
        +string Description
        +string Content
    }
    class WikiPageResult {
        +string title
        +string filename
        +int size
        +string status
    }
    class WikiResult {
        +string project
        +string[] repos
        +string output_dir
        +WikiPageResult[] pages
        +int total_pages
        +int failed
        +string duration
        +string status
    }
    WikiResult "1" *-- "many" WikiPageResult : contains
    WikiPage --> WikiPageResult : converted to
```

## XMLからのページ解析

### parsePages関数

Claudeが生成したXML構造からページ一覧を解析する（Sources: [main.go:399-434]()）:

```go
func parsePages(xml string) []WikiPage {
    var pages []WikiPage
    remaining := xml
    for {
        pageStart := strings.Index(remaining, "<page id=\"")
        if pageStart == -1 {
            break
        }
        // ...
        title := extractTag(remaining, "title")
        filename := extractTag(remaining, "filename")
        desc := extractTag(remaining, "description")

        if filename == "" && title != "" {
            filename = titleToFilename(title)
        }

        if title != "" {
            pages = append(pages, WikiPage{
                ID: id, Title: title, Filename: filename, Description: desc,
            })
        }
    }
    return pages
}
```

**解析されるXML形式**:

```xml
<pages>
  <page id="1">
    <title>System Overview</title>
    <filename>System-Overview</filename>
    <description>プロジェクトの概要</description>
  </page>
  <page id="2">
    <title>Installation and Setup</title>
    <description>インストール手順</description>
    <!-- filenameが省略された場合、titleから自動生成 -->
  </page>
</pages>
```

XML解析とページ構造決定の詳細については[Wiki Generation Pipeline and Claude Integration](Wiki-Generation-Pipeline)を参照されたい。

## ドライランモードの出力

`-dry-run`フラグを使用した場合、`Home.md`と`_Sidebar.md`のみが生成され、個別ページの生成はスキップされる（Sources: [main.go:555-561]()）:

```go
if dryRun {
    result.Status = "dry-run"
    fmt.Fprintf(os.Stderr, "\n[%s] Dry run: %d pages planned in %s/\n", projectName, len(allPages), wikiDir)
    progress.done(projectName)
    return result, nil
}
```

ドライランモードでは以下のファイルのみ生成される:

```
wiki-output/{projectName}/
├── Home.md       ← 生成される
└── _Sidebar.md   ← 生成される
                  ← 個別ページは生成されない
                  ← _errors.logも生成されない
```

ドライランを含むCLIオプションの詳細は[CLI Reference and Usage](CLI-Reference-and-Usage)を参照されたい。

## Related Pages

- [System Overview](System-Overview) — wikigenの全体的なアーキテクチャとプロジェクト構造
- [Wiki Generation Pipeline and Claude Integration](Wiki-Generation-Pipeline) — 出力生成パイプラインの詳細とClaudeとの統合方法
- [GitHub Wiki Integration and Deployment](GitHub-Wiki-Integration) — 生成されたファイルをGitHub Wikiにデプロイする方法
- [Error Handling and Recovery](Error-Handling-and-Recovery) — エラーログと失敗したページのリカバリ方法
- [JSON Output and Integration](JSON-Output-and-Integration) — JSON形式での出力とプログラム的統合
- [CLI Reference and Usage](CLI-Reference-and-Usage) — 出力ディレクトリ等の設定オプション
- [Multi-Repository and Grouped Wiki Support](Multi-Repository-Support) — グループ化プロジェクトの出力ディレクトリ構造
