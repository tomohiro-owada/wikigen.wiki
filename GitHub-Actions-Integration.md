# GitHub-Actions-Integration

wikigenは、GitHub Actionsと統合することで、ソースコードの変更を検知して自動的にWikiを再生成する継続的ドキュメント更新パイプラインを実現する。本ページでは、`wiki.yml`ワークフローの詳細な設定方法、OAuthトークン管理、APIキーの代替手段、多言語・モデルオプションについて解説する。関連するシステム全体の概要は[System Overview](System-Overview)を、CLIの詳細オプションは[CLI Usage & Commands](CLI-Usage-Commands)を参照のこと。

## ワークフローの概要

GitHub Actionsによる自動Wiki生成は、mainブランチへのプッシュ時にソースファイルの変更を検知し、wikigenをビルドしてClaude CLIを使用してWikiを生成し、生成されたMarkdownファイルをGitHub Wikiリポジトリ（`.wiki.git`）にプッシュするという一連のパイプラインで構成される。

```mermaid
flowchart TD
    A[mainブランチへのプッシュ] --> B{パス条件を満たすか}
    B -- はい --> C[Checkout リポジトリ]
    B -- いいえ --> Z[スキップ]
    C --> D[Go 1.22 セットアップ]
    D --> E[wikigen ビルド]
    E --> F[Node.js 20 セットアップ]
    F --> G[Claude CLI インストール]
    G --> H[Wiki 生成実行]
    H --> I{失敗ページあり}
    I -- あり --> J[失敗ページをリトライ]
    I -- なし --> K[wiki.git にプッシュ]
    J --> K
    K --> L[完了]
```

## wiki.yml ワークフローの詳細

### トリガー設定

`wiki.yml`は以下の2つのイベントでトリガーされる。

| トリガー | 説明 |
|---------|------|
| `workflow_dispatch` | GitHub ActionsのUIから手動実行 |
| `push` (branches: main, paths: *.go, go.mod, go.sum) | mainブランチへのGoソースファイル変更時 |

`paths`フィルターにより、ドキュメントファイルのみの変更では不必要なWiki再生成が発生しない。自プロジェクトに適用する場合は、`paths`の対象ファイルパターンをプロジェクトの言語・構造に合わせて変更する必要がある。

Sources: [.github/workflows/wiki.yml:1-10]()

```yaml
on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - '*.go'
      - 'go.mod'
      - 'go.sum'
```

### 必要なパーミッション

```yaml
permissions:
  contents: write
```

`contents: write`パーミッションは、wiki.gitリポジトリへのプッシュ操作に必要である。GitHub Actionsの組み込みシークレット`GITHUB_TOKEN`はこのパーミッションのスコープ内で動作する。

Sources: [.github/workflows/wiki.yml:13-14]()

### ステップ詳細

```mermaid
sequenceDiagram
    participant GH as GitHub Actions
    participant GO as Go ビルド
    participant NODE as Node.js
    participant CLI as Claude CLI
    participant WG as wikigen
    participant WIKI as wiki.git

    GH->>GO: actions/setup-go@v5 (1.22)
    GO->>WG: go build -o wikigen .
    GH->>NODE: actions/setup-node@v4 (20)
    NODE->>CLI: npm install -g @anthropic-ai/claude-code
    GH->>WG: ./wikigen -lang en -pp 3 -model haiku -token $GITHUB_TOKEN owner/repo
    WG->>CLI: claude -p --add-dir でコード解析
    CLI-->>WG: Markdownページ生成
    WG-->>GH: wiki-output/ に保存
    GH->>WG: ./wikigen -retry (失敗ページ再試行)
    GH->>WIKI: git clone + cp + git push
```

#### ステップ一覧

| ステップ | アクション/コマンド | 説明 |
|---------|-------------------|------|
| Checkout | `actions/checkout@v4` | ソースコードを取得 |
| Go セットアップ | `actions/setup-go@v5` (1.22) | Goビルド環境を準備 |
| wikigen ビルド | `go build -o wikigen .` | wikigenバイナリを生成 |
| Node.js セットアップ | `actions/setup-node@v4` (20) | npm環境を準備 |
| Claude CLI インストール | `npm install -g @anthropic-ai/claude-code` | Claude CLIをグローバルインストール |
| Wiki 生成 | `./wikigen -lang en -pp 3 -model haiku -token ...` | Wikiコンテンツを生成 |
| リトライ | `./wikigen -retry` | 失敗したページを再試行 |
| プッシュ | `git clone` + `git push` | wiki.gitに成果物をプッシュ |

Sources: [.github/workflows/wiki.yml:15-70]()

### Wiki 生成ステップの設定例

```yaml
- name: Generate wiki
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" owner/repo
```

このステップでは以下のフラグを使用している。

| フラグ | 値 | 説明 |
|-------|-----|------|
| `-lang` | `en` | 出力言語（英語）。`ja`で日本語 |
| `-pp` | `3` | 1リポジトリあたりの並列ページ生成数 |
| `-model` | `haiku` | 使用するClaudeモデル |
| `-token` | `${{ secrets.GITHUB_TOKEN }}` | GitHubリポジトリアクセス用のPAT |

Sources: [README.md:258-262]()

### 失敗ページのリトライ

```yaml
- name: Retry failed pages
  if: always()
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: ./wikigen -retry
```

`if: always()`条件により、メインの生成ステップが失敗した場合でもリトライステップは実行される。`-retry`フラグはWiki全体を再生成せず、`_errors.log`に記録された失敗ページのみを再試行する。詳細は[Error Handling & Retry Mechanism](Error-Handling-Retry)を参照。

Sources: [.github/workflows/wiki.yml:40-46]()

### wiki.gitへのプッシュ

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
      echo "Wiki updated successfully"
    fi
```

プッシュステップでは以下の処理が行われる。

1. `https://x-access-token:${GITHUB_TOKEN}@...`形式でwiki.gitをクローン
2. Wikiが未初期化の場合は警告を表示してexit 0（ワークフロー失敗を回避）
3. 生成されたMarkdownファイルをwiki-repoにコピー
4. 変更がある場合のみコミット・プッシュ（差分がない場合はスキップ）

Sources: [.github/workflows/wiki.yml:48-68]()

## セットアップ手順

```mermaid
flowchart TD
    A[リポジトリのWikiを有効化] --> B[初期Wikiページを作成]
    B --> C[OAuthトークンを生成]
    C --> D[GitHubシークレットに追加]
    D --> E[wiki.ymlを配置]
    E --> F[mainにプッシュして動作確認]
```

### 1. Wiki の有効化

GitHubリポジトリの **Settings → Features → Wiki** でWikiを有効にする。

### 2. 初期ページの作成

WikiタブからGUI経由で最初のページを作成する。この操作により`.wiki.git`リポジトリが初期化される。初期化前にwikigenからプッシュを試みると、クローンが失敗してワークフローが中断する。

Sources: [README.md:214-215]()

### 3. OAuthトークンの生成

```bash
claude setup-token
```

このコマンドでClaude CodeのOAuthトークンを生成する。

### 4. GitHubシークレットへの登録

**Settings → Secrets and variables → Actions → New repository secret** で以下のシークレットを登録する。

| シークレット名 | 値 | 用途 |
|--------------|-----|------|
| `CLAUDE_CODE_OAUTH_TOKEN` | `claude setup-token`で生成したトークン | Claude CLI認証 |

`GITHUB_TOKEN`はGitHub Actionsが自動的に提供するため、手動登録は不要である。

### 5. ワークフローファイルの配置

`.github/workflows/wiki.yml`をリポジトリに追加し、`owner/repo`の部分を実際のリポジトリ名に変更する。

Sources: [README.md:208-276]()

## OAuthトークンの管理

```mermaid
flowchart TD
    A[CLAUDE_CODE_OAUTH_TOKEN] --> B{有効期限内か}
    B -- はい --> C[Claude CLI 認証成功]
    B -- いいえ --> D[認証エラー]
    D --> E[claude setup-token で再生成]
    E --> F[GitHubシークレットを更新]
    F --> C
    G[ANTHROPIC_API_KEY] --> H[API課金方式で認証]
    H --> C
```

### トークンの有効期限

OAuthトークンは約1年で失効する。失効後はワークフローが認証エラーで失敗する。

> **注意**: OAuthトークンは約1年で有効期限が切れる。`claude setup-token`で再生成し、GitHubシークレット`CLAUDE_CODE_OAUTH_TOKEN`を更新すること。長期的に安定した運用には`ANTHROPIC_API_KEY`の使用を推奨する（API課金が適用される）。

Sources: [README.md:278]()

### APIキーを代替として使用する

`ANTHROPIC_API_KEY`を使用する場合、ワークフローのenv設定を以下のように変更する。

```yaml
- name: Generate wiki
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
  run: ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" owner/repo
```

| 認証方式 | シークレット名 | 有効期限 | 課金 |
|---------|--------------|---------|------|
| OAuthトークン | `CLAUDE_CODE_OAUTH_TOKEN` | 約1年 | Claude Proサブスクリプション |
| APIキー | `ANTHROPIC_API_KEY` | 無期限（手動ローテーション推奨） | APIトークン使用量に応じた従量課金 |

Sources: [README.md:278]()

## 多言語・モデルオプション

### 言語オプション

`-lang`フラグでWikiの出力言語を指定できる。デフォルトは日本語（`ja`）。

```yaml
run: ./wikigen -lang ja -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" owner/repo
```

サポートされている言語コードは[Language Support & Localization](Language-Support-Localization)を参照。

| 言語コード | 言語 |
|-----------|------|
| `ja` | 日本語（デフォルト） |
| `en` | 英語 |
| `zh` | 簡体字中国語 |
| `zh-tw` | 繁体字中国語 |
| `es` | スペイン語 |
| `kr` | 韓国語 |
| `vi` | ベトナム語 |
| `pt-br` | ブラジルポルトガル語 |
| `fr` | フランス語 |
| `ru` | ロシア語 |

### モデルオプション

`-model`フラグでClaude AIモデルを指定できる。

| モデル | 特徴 | 用途 |
|-------|------|------|
| `haiku` | 高速・低コスト | 大規模リポジトリ・頻繁な更新 |
| `sonnet` | バランス型 | 標準的な用途 |
| `opus` | 高品質・高コスト | 複雑なコードベース |

GitHub Actionsでのコスト効率を考慮すると`haiku`が推奨される。モデルの詳細は[Claude Code Integration](Claude-Code-Integration)を参照。

Sources: [.github/workflows/wiki.yml:30-35]()

## 実際のwiki.ymlの全文

wikigenリポジトリ自身のwiki.ymlは以下の通りである。

```yaml
name: Generate Wiki

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - '*.go'
      - 'go.mod'
      - 'go.sum'

permissions:
  contents: write

jobs:
  wiki:
    runs-on: ubuntu-latest
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'

      - name: Build wikigen
        run: go build -o wikigen .

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Claude CLI
        run: npm install -g @anthropic-ai/claude-code

      - name: Generate wiki
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" tomohiro-owada/wikigen

      - name: Retry failed pages
        if: always()
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -retry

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
            echo "Wiki updated successfully"
          fi
```

Sources: [.github/workflows/wiki.yml:1-70]()

## トラブルシューティング

| 問題 | 原因 | 解決策 |
|------|------|--------|
| 認証エラー | `CLAUDE_CODE_OAUTH_TOKEN`が失効または未設定 | `claude setup-token`で再生成し、シークレットを更新 |
| wiki.gitクローン失敗 | WikiがGitHubで未初期化 | リポジトリのWikiタブから初期ページを作成 |
| タイムアウト | 大規模リポジトリでの生成に時間がかかる | `timeout-minutes`を増やすか、`-pp`の並列数を下げる |
| 差分なしでスキップ | コード変更がない | `workflow_dispatch`で手動実行 |
| 失敗ページが残る | ネットワーク不安定やAPI制限 | `-retry`フラグで失敗ページのみ再生成 |

## 関連ページ

- [System Overview](System-Overview) — プロジェクトの目的と全体像
- [Installation & Setup](Installation-Setup) — ローカル環境でのセットアップ手順
- [CLI Usage & Commands](CLI-Usage-Commands) — 全フラグとオプションの詳細リファレンス
- [Claude Code Integration](Claude-Code-Integration) — Claude CLIとの連携方法
- [Error Handling & Retry Mechanism](Error-Handling-Retry) — エラーログとリトライ機構の詳細
- [Build & Release Process](Build-Release-Process) — リリースワークフロー（release.yml）の詳細
- [Output Format & Wiki Structure](Output-Format-Wiki-Structure) — 生成されるWikiファイルの構造
- [Language Support & Localization](Language-Support-Localization) — 多言語出力オプション
- [Configuration & Environment Variables](Configuration-Environment) — 設定ファイルと環境変数の詳細
