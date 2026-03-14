# GitHub-Actions-Integration

wikigenは、GitHub Actionsとのネイティブ統合により、ソースコードの変更を検知して自動的にGitHub Wikiを再生成する機能を提供する。本ページでは、`wiki.yml`ワークフローの構成・動作・セットアップ手順、OAuthトークン管理、そして長期運用パターンについて詳述する。GitHub Actions以外のwikigenアーキテクチャ全体については[System Overview](System-Overview)を、CLIオプションの詳細については[CLI Interface & Flags](CLI-Interface-and-Flags)を参照のこと。

## ワークフロー概要

wikigenリポジトリには以下の4つのGitHub Actionsワークフローが含まれる。

| ワークフローファイル | ワークフロー名 | 主な役割 |
|---|---|---|
| `wiki.yml` | Generate Wiki | Wikiの自動生成・プッシュ |
| `claude.yml` | Claude Code | Issueおよびコメント経由のClaudeアシスタント |
| `claude-code-review.yml` | Claude Code Review | PRの自動コードレビュー |
| `release.yml` | Release | マルチプラットフォームバイナリのリリース |

本ページでは主として`wiki.yml`を中心に解説する。

Sources: [.github/workflows/wiki.yml:1-68]()

---

## wiki.yml ワークフロー

### トリガー条件

`wiki.yml`は以下のイベントで起動する。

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

- **`push` (mainブランチ)**: ルートディレクトリの`.go`ファイル、`go.mod`、または`go.sum`が変更された場合のみ実行される。無関係なファイル変更によるWiki再生成を防止するフィルタリングが行われている。
- **`workflow_dispatch`**: Actionsタブから手動でトリガー可能。

Sources: [.github/workflows/wiki.yml:3-10]()

### パーミッション設定

```yaml
permissions:
  contents: write
```

`contents: write`権限を付与することで、ワークフローがWikiリポジトリ（`.wiki.git`）へのプッシュを行える。

Sources: [.github/workflows/wiki.yml:12-13]()

---

## ジョブ実行フロー

`wiki`ジョブは`ubuntu-latest`上で実行され、タイムアウトは60分に設定されている。

```mermaid
flowchart TD
    A[トリガー発火] --> B[actions/checkout@v4]
    B --> C[actions/setup-go@v5\nGo 1.22]
    C --> D[go build -o wikigen .]
    D --> E[actions/setup-node@v4\nNode.js 20]
    E --> F[npm install -g\n@anthropic-ai/claude-code]
    F --> G[wikigen 実行\nWiki生成]
    G --> H[失敗ページ\nリトライ]
    H --> I[wiki-repo へ\nclone]
    I --> J{変更あり?}
    J -- Yes --> K[git commit & push]
    J -- No --> L[スキップ]
```

Sources: [.github/workflows/wiki.yml:15-67]()

### ステップ詳細

#### 1. ソースコードのチェックアウト

```yaml
- uses: actions/checkout@v4
```

リポジトリのソースコードをランナーにチェックアウトする。後続の`go build`ステップで使用される。

#### 2. Go環境のセットアップ

```yaml
- uses: actions/setup-go@v5
  with:
    go-version: '1.22'
```

Go 1.22をセットアップする。wikigenはGo 1.22+が必要。

Sources: [.github/workflows/wiki.yml:22-25]()

#### 3. wikigenバイナリのビルド

```yaml
- name: Build wikigen
  run: go build -o wikigen .
```

チェックアウトしたソースから`wikigen`バイナリをその場でビルドする。外部バイナリの取得や事前ビルドアーティファクトに依存しないため、常に最新のコードが使用される。

Sources: [.github/workflows/wiki.yml:26-27]()

#### 4. Node.jsおよびClaude CLIのインストール

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'

- name: Install Claude CLI
  run: npm install -g @anthropic-ai/claude-code
```

wikigenは内部でClaude CLIの`claude -p`コマンドを呼び出すため、Node.js 20とClaude CLIパッケージ（`@anthropic-ai/claude-code`）のインストールが必要。

Sources: [.github/workflows/wiki.yml:29-35]()

#### 5. Wiki生成の実行

```yaml
- name: Generate wiki
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" tomohiro-owada/wikigen
```

wikigenを以下のオプションで実行する。

| オプション | 値 | 説明 |
|---|---|---|
| `-lang en` | `en` | 英語でWikiを生成 |
| `-pp 3` | `3` | ページ並列生成数（1リポジトリあたり3並列） |
| `-model haiku` | `haiku` | claude-haiku モデルを使用 |
| `-token` | `GITHUB_TOKEN` | リポジトリcloneに使用するPAT |

`CLAUDE_CODE_OAUTH_TOKEN`はシークレットから環境変数として渡される。wikigenはこの環境変数をClaude CLIの認証に使用する。

Sources: [.github/workflows/wiki.yml:37-40]()

#### 6. 失敗ページのリトライ

```yaml
- name: Retry failed pages
  if: always()
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: ./wikigen -retry
```

`if: always()`条件により、直前の生成ステップが失敗しても必ず実行される。`-retry`フラグは`wiki-output/`ディレクトリ内の`_errors.log`を参照し、失敗したページのみを再生成する。詳細は[Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy)を参照。

Sources: [.github/workflows/wiki.yml:42-46]()

#### 7. Wikiリポジトリへのプッシュ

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

このステップでは以下の処理を行う。

1. `GITHUB_TOKEN`を用いてWikiリポジトリ（`.wiki.git`）をclone
2. Wikiが未初期化の場合は警告を出して`exit 0`（ワークフロー成功として終了）
3. 生成済みファイルを`wiki-repo/`にコピー
4. `github-actions[bot]`ユーザーとしてコミット設定
5. 差分がある場合のみ`Update wiki (YYYY-MM-DD)`形式でコミット・プッシュ

Sources: [.github/workflows/wiki.yml:48-67]()

---

## OAuthトークン管理

### トークンの役割

`CLAUDE_CODE_OAUTH_TOKEN`はClaude CLIの認証に使用される。wikigenはClaude CLIを呼び出してWikiページを生成するため、このトークンが必須。

```mermaid
sequenceDiagram
    participant GH as GitHub Actions
    participant WG as wikigen バイナリ
    participant CLI as claude CLI
    participant API as Claude API

    GH->>WG: CLAUDE_CODE_OAUTH_TOKEN 環境変数で起動
    WG->>CLI: claude -p (プロンプト送信)
    CLI->>API: OAuthトークンで認証・リクエスト
    API-->>CLI: Wikiコンテンツ生成結果
    CLI-->>WG: 生成されたMarkdownファイル
    WG-->>GH: wiki-output/ に保存
```

### トークンの取得方法

```bash
claude setup-token
```

上記コマンドを実行することでOAuthトークンが生成される。生成したトークンはリポジトリのSecretsに`CLAUDE_CODE_OAUTH_TOKEN`という名前で登録する。

**設定手順**: Settings → Secrets and variables → Actions → New repository secret

Sources: [README.md:216-220]()

### トークンの有効期限と更新

| 項目 | 詳細 |
|---|---|
| 有効期限 | 約1年 |
| 更新方法 | `claude setup-token` を再実行し、Secretsを更新 |
| 代替手段 | `ANTHROPIC_API_KEY`（APIビリング適用） |

> **注意**: OAuthトークンは約1年で期限切れとなる。期限切れ後は`claude setup-token`コマンドを再実行し、GitHub SecretsのトークンをUpdate secret操作で更新する必要がある。安定した長期運用が求められる場合は`ANTHROPIC_API_KEY`の使用を検討すること（API利用料金が発生する）。

Sources: [README.md:278]()

---

## セットアップ手順

新しいリポジトリにWiki自動生成を設定する場合の手順を示す。

```mermaid
flowchart TD
    A[開始] --> B[Settings → Features → Wiki を有効化]
    B --> C[Wiki タブから初期ページを手動作成\n.wiki.git を初期化]
    C --> D[claude setup-token でOAuthトークン生成]
    D --> E[Settings → Secrets → Actions に\nCLAUDE_CODE_OAUTH_TOKEN を追加]
    E --> F[.github/workflows/wiki.yml を作成]
    F --> G[ソースファイルを push または\nActions タブから手動実行]
    G --> H[Wiki自動生成・更新 完了]
```

### wiki.yml テンプレート

```yaml
name: Generate Wiki

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - '*.go'        # ソースファイルに合わせて調整
      - 'go.mod'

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

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Claude CLI
        run: npm install -g @anthropic-ai/claude-code

      - name: Generate wiki
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" owner/repo

      - name: Retry failed pages
        if: always()
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -retry

      - name: Push to wiki
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          git clone https://x-access-token:${GITHUB_TOKEN}@github.com/owner/repo.wiki.git wiki-repo
          cp -r wiki-output/repo/* wiki-repo/
          cd wiki-repo
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add -A
          git diff --staged --quiet || (git commit -m "Update wiki" && git push)
```

`owner/repo`を実際のリポジトリ名に置き換えること。

Sources: [README.md:222-274]()

---

## その他のワークフロー

### claude.yml — Claudeアシスタント

IssueやPRのコメントで`@claude`をメンションすると、Claude Codeアクションが起動してコメントの内容に基づいて処理を実行する。

```yaml
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, assigned]
  pull_request_review:
    types: [submitted]
```

条件として、コメント本文またはIssueタイトルに`@claude`が含まれる場合のみ実行される。

Sources: [.github/workflows/claude.yml:1-50]()

### claude-code-review.yml — 自動コードレビュー

PRの作成・更新時に自動でコードレビューを実行する。

```yaml
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
```

`anthropics/claude-code-action@v1`とプラグインシステムを使用し、`code-review`プラグインによるレビューを自動実行する。

Sources: [.github/workflows/claude-code-review.yml:1-45]()

### release.yml — マルチプラットフォームリリース

バージョンタグ（`v*`）のプッシュ時にマルチプラットフォームバイナリをビルドしてGitHub Releaseを作成する。[Build & Deployment](Build-and-Deployment)を参照。

---

## ワークフロー間のシークレット利用

```mermaid
flowchart TD
    A[GitHub Secrets] --> B[CLAUDE_CODE_OAUTH_TOKEN]
    A --> C[GITHUB_TOKEN\n自動発行]
    B --> D[wiki.yml\nGenerate wiki ステップ]
    B --> E[wiki.yml\nRetry failed pages ステップ]
    B --> F[claude.yml\nClaude Code ステップ]
    B --> G[claude-code-review.yml\nClaude Code Review ステップ]
    C --> H[wiki.yml\nGenerate wiki ステップ\n-token フラグ]
    C --> I[wiki.yml\nPush to wiki ステップ]
```

| シークレット | 用途 | 登録方法 |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude CLIの認証 | `claude setup-token` で生成後、手動登録 |
| `GITHUB_TOKEN` | リポジトリclone、Wikiプッシュ | GitHub Actionsが自動発行（登録不要） |

Sources: [.github/workflows/wiki.yml:38-50]()

---

## 長期運用パターン

### pathsフィルターのカスタマイズ

プロジェクトの言語・構成に応じて`paths`フィルターを調整することで、無関係なコミットでWikiが再生成されることを防止できる。

```yaml
# Pythonプロジェクトの例
paths:
  - 'src/**/*.py'
  - 'requirements.txt'
  - 'pyproject.toml'

# TypeScriptプロジェクトの例
paths:
  - 'src/**/*.ts'
  - 'src/**/*.tsx'
  - 'package.json'
```

Sources: [README.md:229-232]()

### 言語・モデルの選択

| パラメータ | 推奨値 | 備考 |
|---|---|---|
| `-lang` | `en` または `ja` | [Language Support](Language-Support)参照 |
| `-model` | `haiku` | コスト・速度重視。高品質が必要な場合は`sonnet` |
| `-pp` | `3` | ページ並列数。大規模リポジトリでは増加を検討 |

### OAuthトークンの更新スケジュール

OAuthトークンは約1年で期限切れとなる。定期的なトークン更新スケジュールを設けることが推奨される。

```
年1回のトークン更新手順:
1. ローカル環境で claude setup-token を実行
2. 生成されたトークンをコピー
3. GitHub リポジトリ Settings → Secrets and variables → Actions
4. CLAUDE_CODE_OAUTH_TOKEN の "Update secret" をクリック
5. 新しいトークンを貼り付けて保存
```

代替として`ANTHROPIC_API_KEY`を使用する場合、トークン期限切れの問題は発生しないが、API利用料金が発生する点に留意すること。

Sources: [README.md:278]()

### Wikiの未初期化エラー対策

WikiがGitHubで有効化・初期化されていない状態でワークフローが実行された場合、`Push to wiki`ステップは以下の警告を出力して正常終了する。

```
::warning::Wiki not initialized. Enable Wiki in repo settings and create an initial page.
```

この場合、ワークフロー全体はエラーにならず`exit 0`で終了する。解決には、GitHubリポジトリの設定でWikiを有効化し、Wikiタブから最初のページを手動作成して`.wiki.git`を初期化する必要がある。

Sources: [.github/workflows/wiki.yml:52-55]()

---

## 関連ページ

- [System Overview](System-Overview) — wikigenの目的とアーキテクチャ概要
- [CLI Interface & Flags](CLI-Interface-and-Flags) — 全フラグと環境変数の詳細
- [Configuration & Environment](Configuration-and-Environment) — `.env`ファイルと環境変数の設定
- [Wiki Generation Pipeline](Wiki-Generation-Pipeline) — Wiki生成処理の内部フロー
- [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) — エラー処理とリトライ戦略
- [Build & Deployment](Build-and-Deployment) — リリースワークフローの詳細
- [Claude Code Integration](Claude-Code-Integration) — Claude CLIとの連携詳細
- [Language Support](Language-Support) — 多言語出力のサポート
