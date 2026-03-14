# Output-Format-Wiki-Structure

wikigenが生成する出力ファイルの形式および構造について説明する。本ページでは、GitHub Wikiと互換性を持つ出力ディレクトリのレイアウト、各ファイルの役割と生成ロジック、ファイル命名規則、およびGitHub Wikiへのプッシュ手順を詳述する。出力形式の理解は、生成結果の活用や自動化パイプラインへの統合において不可欠である。本ページは主にリポジトリ `tomohiro-owada/wikigen` のソースコード (`main.go`) に基づいて記述されている。関連情報については [Architecture & Design](Architecture-Design)、[Error Handling & Retry Mechanism](Error-Handling-Retry)、[GitHub Actions Integration](GitHub-Actions-Integration)、[JSON Output & Structured Results](JSON-Output-Structured-Results) を参照されたい。

## 出力ディレクトリの構造

wikigenは、指定された出力ディレクトリ（デフォルト: `./wiki-output`）の下に、プロジェクト名のサブディレクトリを作成してすべてのWikiファイルを格納する。

### ディレクトリレイアウト

```
wiki-output/
└── {project}/
    ├── Home.md                # ランディングページ（目次）
    ├── _Sidebar.md            # ナビゲーションサイドバー
    ├── System-Overview.md     # 個別ページファイル（例）
    ├── Architecture-Design.md # 個別ページファイル（例）
    ├── API-Specification.md   # 個別ページファイル（例）
    ├── ...
    └── _errors.log            # エラーログ（エラー発生時のみ生成）
```

出力ディレクトリは `generateWiki()` 関数内で `os.MkdirAll()` によって作成される。

```go
wikiDir, _ := filepath.Abs(filepath.Join(outputDir, projectName))
if err := os.MkdirAll(wikiDir, 0755); err != nil {
    return result, fmt.Errorf("mkdir: %w", err)
}
result.OutputDir = wikiDir
```

Sources: [main.go:520-524]()

### 生成フロー図

```mermaid
flowchart TD
    A[generateWiki 開始] --> B[出力ディレクトリ作成]
    B --> C[Phase 1: 構造決定]
    C --> D[XML レスポンス解析]
    D --> E[parsePages 実行]
    E --> F[writeHomeAndSidebar 実行]
    F --> G{ドライランモード?}
    G -->|はい| H[終了]
    G -->|いいえ| I[Phase 2: ページ生成]
    I --> J[並列 goroutine 実行]
    J --> K[個別 .md ファイル書き込み]
    K --> L{成功?}
    L -->|いいえ| M[_errors.log に記録]
    L -->|はい| N[次ページへ]
    M --> O[フォールバックファイル書き込み]
    O --> N
    N --> P[全ページ完了]
    P --> Q[結果集計]
```

## 特殊ファイル

### Home.md（目次ページ）

`Home.md` はGitHub Wikiのランディングページとして機能する。`writeHomeAndSidebar()` 関数によって、Phase 1（構造決定）の完了直後に生成される。

**生成内容の構造:**

```markdown
# {projectName}

{description}

## Repositories      ← マルチリポジトリの場合のみ出力

- owner/repo1
- owner/repo2

Generated: 2024-01-01 12:00:00

## Pages

- [Page Title](Page-Filename) — ページの説明文
```

**実装コード:**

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

Sources: [main.go:640-659]()

**Home.md の各要素:**

| 要素 | 内容 | 条件 |
|------|------|------|
| H1 見出し | プロジェクト名 | 常に出力 |
| 説明文 | XMLの `<description>` タグから抽出 | 説明文が存在する場合 |
| Repositories セクション | リポジトリ一覧 | マルチリポジトリ時のみ |
| 生成日時 | `2006-01-02 15:04:05` 形式 | 常に出力 |
| Pages セクション | 全ページへのリンクと説明 | 常に出力 |

### _Sidebar.md（ナビゲーションサイドバー）

`_Sidebar.md` はGitHub Wikiのサイドバーとして自動的に表示される特殊ファイルである。`writeHomeAndSidebar()` 関数内で `Home.md` に続いて生成される。

**生成内容の構造:**

```markdown
**[Home](Home)**

---

- [System Overview](System-Overview)
- [Architecture & Design](Architecture-Design)
- [API Specification](API-Specification)
```

**実装コード:**

```go
var sidebar strings.Builder
sidebar.WriteString("**[Home](Home)**\n\n---\n\n")
for _, page := range allPages {
    sidebar.WriteString(fmt.Sprintf("- [%s](%s)\n", page.Title, page.Filename))
}
os.WriteFile(filepath.Join(wikiDir, "_Sidebar.md"), []byte(sidebar.String()), 0644)
```

Sources: [main.go:661-666]()

**_Sidebar.md の各要素:**

| 要素 | 内容 |
|------|------|
| ホームリンク | 太字形式 `**[Home](Home)**` |
| 区切り線 | `---`（水平線） |
| ページリンク一覧 | 箇条書き形式、全ページ分 |

### _errors.log（エラーログ）

`_errors.log` はページ生成が失敗した場合にのみ作成される。エラーが一件も発生しなければ、このファイルは生成されない。

**生成ロジック:**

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

**エラーログの記録タイミング:**

```go
appendError(wikiDir, fmt.Sprintf("Page %d/%d: %s — failed after %d attempts", idx+1, len(allPages), page.Title, maxRetries))
```

Sources: [main.go:610]()

**エラーログのフォーマット:**

```
[15:04:05] Page 3/12: API Specification — failed after 3 attempts
[15:08:22] Page 7/12: Data Model — failed after 3 attempts
```

| 要素 | 説明 |
|------|------|
| タイムスタンプ | `[HH:MM:SS]` 形式 |
| ページ番号 | `Page N/M` (現在/合計) |
| ページタイトル | 失敗したページの名前 |
| 試行回数 | `failed after N attempts` |
| 書き込みモード | 追記 (`O_APPEND`) — 複数回実行で蓄積 |

エラーログの詳細な活用方法については [Error Handling & Retry Mechanism](Error-Handling-Retry) を参照されたい。

## 個別ページファイル

### ファイル生成の仕組み

個別ページのMarkdownファイルは、Claude CLIが `wikiDir` をワーキングディレクトリとして実行された際に直接書き込む。wikigenは生成後にファイルの存在とサイズを検証する。

```go
filename := filepath.Join(wikiDir, page.Filename+".md")

// Claude CLI 実行後の検証
written, readErr := os.ReadFile(filename)
if readErr == nil && len(written) > 100 {
    page.Content = string(written)
    success = true
    break
}
```

Sources: [main.go:581-606]()

最終的なステータス判定では、ファイルサイズが200バイト未満の場合も失敗扱いとなる。

```go
fileInfo, err := os.Stat(filepath.Join(wikiDir, p.Filename+".md"))
if err != nil || fileInfo.Size() < 200 {
    result.Pages[i].Status = "failed"
```

Sources: [main.go:622-624]()

### 生成失敗時のフォールバック

ページ生成が最大リトライ回数（3回）を超えて失敗した場合、エラーメッセージを含むフォールバックファイルが書き込まれる。

```go
os.WriteFile(filename, []byte(fmt.Sprintf("# %s\n\n*Content generation failed after %d attempts*\n", page.Title, maxRetries)), 0644)
```

Sources: [main.go:611]()

## ファイル命名規則

### titleToFilename 関数

ページタイトルからファイル名への変換は `titleToFilename()` 関数が担当する。XMLで `<filename>` タグが省略された場合、自動的にタイトルから生成される。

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

自動生成の条件:

```go
if filename == "" && title != "" {
    filename = titleToFilename(title)
}
```

Sources: [main.go:417-419]()

### 変換ルール一覧

| 入力文字 | 変換後 | 説明 |
|---------|--------|------|
| ` `（半角スペース） | `-` | 最も一般的な変換 |
| `/`（スラッシュ） | `-` | パス区切り文字の置換 |
| `\`（バックスラッシュ） | `-` | Windowsパス区切りの置換 |
| `:`（コロン） | `-` | プロトコル記号の置換 |
| `*`（アスタリスク） | 削除 | ワイルドカード文字の除去 |
| `?`（クエスチョン） | 削除 | クエリ文字の除去 |
| `"`（ダブルクォート） | 削除 | 引用符の除去 |
| `<`（小なり） | 削除 | HTMLタグ文字の除去 |
| `>`（大なり） | 削除 | HTMLタグ文字の除去 |
| `\|`（パイプ） | 削除 | シェル特殊文字の除去 |
| `（`（全角開き括弧） | `-` | 日本語文字の置換 |
| `）`（全角閉じ括弧） | 削除 | 日本語文字の除去 |
| `・`（中点） | `-` | 日本語区切りの置換 |
| `　`（全角スペース） | `-` | 全角スペースの置換 |

### 変換例

```
"API Specification"        → "API-Specification"
"System/Architecture"      → "System-Architecture"
"Data Model: v2"           → "Data-Model--v2"
"セキュリティ・設計"         → "セキュリティ-設計"
"エラー処理（詳細）"         → "エラー処理-詳細"
```

### リンク形式

生成されたMarkdownファイル内のリンクは `.md` 拡張子を含まない。これはGitHub WikiがURLからファイル名を解決する際に拡張子を自動補完するためである。

```markdown
<!-- 正しい形式 -->
[API Specification](API-Specification)

<!-- 誤った形式（GitHub Wikiでは動作しない）-->
[API Specification](API-Specification.md)
```

## XMLからのページ解析

### parsePages 関数

Claudeが生成するXML構造体からページ定義を解析する関数である。

```go
func parsePages(xml string) []WikiPage {
    var pages []WikiPage
    remaining := xml
    for {
        pageStart := strings.Index(remaining, "<page id=\"")
        if pageStart == -1 {
            break
        }
        remaining = remaining[pageStart:]

        idStart := strings.Index(remaining, "\"") + 1
        idEnd := strings.Index(remaining[idStart:], "\"") + idStart
        id := remaining[idStart:idEnd]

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

        pageEnd := strings.Index(remaining, "</page>")
        if pageEnd == -1 {
            break
        }
        remaining = remaining[pageEnd+7:]
    }
    return pages
}
```

Sources: [main.go:399-434]()

### WikiPage データ構造

```go
type WikiPage struct {
    ID          string
    Title       string
    Filename    string
    Description string
    Content     string
}
```

Sources: [main.go:62-68]()

### XMLレスポンスのクリーニング

Claudeからの出力にMarkdownコードフェンスや思考タグが含まれる場合、`cleanXMLResponse()` によって除去される。

```go
func cleanXMLResponse(content string) string {
    content = strings.TrimSpace(content)
    if strings.HasPrefix(content, "```") {
        if idx := strings.Index(content, "\n"); idx != -1 {
            content = content[idx+1:]
        }
        if idx := strings.LastIndex(content, "```"); idx != -1 {
            content = content[:idx]
        }
        content = strings.TrimSpace(content)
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

## GitHub Wikiへのプッシュ

### 手動プッシュ手順

生成された出力ディレクトリはGitHub Wikiリポジトリに直接コピーして使用できる。

```bash
# 1. Wiki リポジトリをクローン
git clone git@github.com:{owner}/{repo}.wiki.git

# 2. 生成ファイルをコピー
cp -r wiki-output/{project}/* {repo}.wiki/

# 3. コミットしてプッシュ
cd {repo}.wiki
git add -A
git commit -m "Update wiki"
git push
```

### GitHub Actions による自動プッシュ

`.github/workflows/wiki.yml` に定義された自動化ワークフローでは、以下の手順でWikiが更新される。

```yaml
- name: Push to wiki
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    git clone https://x-access-token:${GITHUB_TOKEN}@github.com/tomohiro-owada/wikigen.wiki.git wiki-repo 2>/dev/null || {
      echo "::warning::Wiki not initialized. Enable Wiki in repo settings and create an initial page."
      exit 0
    }
    cp -r wiki-output/wikigen/* wiki-repo/
    cd wiki-repo
    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"
    git add -A
    if git diff --staged --quiet; then
      echo "No wiki changes"
    else
      git commit -m "Update wiki ($(date -u +%Y-%m-%d))"
      git push
    fi
```

Sources: [.github/workflows/wiki.yml:48-67]()

### プッシュフローの図

```mermaid
sequenceDiagram
    participant W as wiki.yml
    participant G as GitHub Actions
    participant WR as wiki.git リポジトリ
    participant GW as GitHub Wiki UI

    W->>G: push トリガー (main ブランチ)
    G->>G: wikigen ビルド
    G->>G: wikigen 実行
    G->>G: wiki-output/ 生成
    G->>WR: git clone .wiki.git
    G->>WR: cp -r wiki-output/wikigen/*
    G->>WR: git add -A
    G->>WR: git commit -m "Update wiki"
    G->>WR: git push
    WR->>GW: 自動反映
```

### GitHub Wiki の特殊ファイルの扱い

GitHub Wikiでは以下のファイルが特別な意味を持つ。

| ファイル名 | GitHub Wikiでの役割 |
|-----------|---------------------|
| `Home.md` | Wikiのトップページ（ルートURL `/wiki` で表示） |
| `_Sidebar.md` | 全ページに共通表示されるサイドバーナビゲーション |
| `_Footer.md` | 全ページ下部に表示されるフッター（wikigenは生成しない） |

wikigenが生成する `Home.md` と `_Sidebar.md` は、これらのGitHub WikiのURLルールに準拠している。

## 出力の全体フロー

```mermaid
flowchart TD
    A[XML 構造レスポンス] --> B[cleanXMLResponse]
    B --> C[parsePages]
    C --> D[WikiPage 配列]
    D --> E[writeHomeAndSidebar]
    E --> F[Home.md 書き込み]
    E --> G[_Sidebar.md 書き込み]
    D --> H[並列ページ生成ループ]
    H --> I[claudeCall 実行]
    I --> J{ファイル検証}
    J -->|成功 size>100| K[個別 .md ファイル完成]
    J -->|失敗| L{リトライ < 3?}
    L -->|はい| I
    L -->|いいえ| M[appendError]
    M --> N[フォールバック .md 書き込み]
    K --> O[ステータス集計]
    N --> O
    O --> P[WikiResult 生成]
    P --> Q{JSON フラグ?}
    Q -->|はい| R[JSON 出力]
    Q -->|いいえ| S[標準出力]
```

## 出力ファイルのサマリー

| ファイル | 生成タイミング | 生成元 | 失敗時の挙動 |
|---------|--------------|--------|------------|
| `Home.md` | Phase 1 完了直後 | `writeHomeAndSidebar()` | エラーを無視 |
| `_Sidebar.md` | Phase 1 完了直後 | `writeHomeAndSidebar()` | エラーを無視 |
| `{Filename}.md` | Phase 2（並列） | Claude CLI | フォールバックファイル生成 |
| `_errors.log` | ページ生成失敗時 | `appendError()` | 追記モードで蓄積 |

## 関連ページ

- [Architecture & Design](Architecture-Design) — 二フェーズアーキテクチャと全体ワークフローの詳細
- [Error Handling & Retry Mechanism](Error-Handling-Retry) — _errors.log の活用と -retry フラグによる再生成
- [GitHub Actions Integration](GitHub-Actions-Integration) — wiki.yml による自動化とGitHub Wikiへのデプロイ
- [JSON Output & Structured Results](JSON-Output-Structured-Results) — WikiResult 構造体とJSONフォーマット出力
- [Dry-Run Mode & Structure Preview](Dry-Run-Mode-Structure-Preview) — ドライランモードによる構造プレビュー
- [Claude Code Integration](Claude-Code-Integration) — Claude CLIの呼び出しとファイル書き込みの仕組み
- [Parallel Processing & Concurrency](Parallel-Processing-Concurrency) — ページ生成の並列処理の詳細
- [Multi-Repository Wiki Generation](Multi-Repository-Wiki-Generation) — マルチリポジトリ対応とプロジェクトグループ化
