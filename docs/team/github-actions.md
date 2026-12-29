# GitHub Actions で使う

GitHub Actions に Claude Code を組み込むと、**PR や Issue の上で Claude を動かせます**。

出典: [GitHub Actions](https://code.claude.com/docs/en/github-actions)

## 準備

- アクションは `anthropics/claude-code-action`（`@v1`）です。
- **かんたんな設定**：リポジトリで Claude Code を開き、`/install-github-app` を実行します（github.com のリモートのみ、リポジトリの管理者権限が必要）。
- **手動の設定**：次の3つを行います。
    1. Claude の GitHub App をインストールする。
    2. シークレット `ANTHROPIC_API_KEY`、または `CLAUDE_CODE_OAUTH_TOKEN`（`claude setup-token` で作成）を登録する。
    3. ワークフローのファイルを `.github/workflows/` に置く（公式の `examples/claude.yml` が雛形）。
- ワークフローでは、API キーなら `anthropic_api_key`、OAuth トークンなら `claude_code_oauth_token` にシークレットを渡します。

!!! warning "シークレットの扱い"
    API キーは、**ワークフローのファイルに直接書かず**、必ずリポジトリのシークレットに登録します。
    このリポジトリは public なので、書き込むと誰でも見られます。

## 2つの動かし方

| モード | 条件 | 動き |
|---|---|---|
| 対話モード | `prompt` を指定しない | コメントの `@claude` に反応する |
| 自動モード | `prompt` を指定する | イベントごとに、指定の作業を実行する |

## このリポジトリ向けの例

!!! warning "動作未確認の例です"
    公式ドキュメントの例の要点をもとに構成した案です。導入前に、公式の `examples/` と見比べてください。

### 例1：`@claude` で呼び出す

Issue や PR のコメントに `@claude` と書くと、Claude が応答します。
たとえば「Haiku の料金表記を最新に直して」のような依頼を、コメントから出せます。

`.github/workflows/claude.yml`

```yaml
name: Claude

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

jobs:
  claude:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          claude_args: "--max-turns 10"
```

- 起動できるのは、**書き込み権限のあるユーザー**だけです。ボットは、`allowed_bots` に載せない限り拒否されます。
- `--max-turns` で、1回の実行の上限を決めて、**費用が膨らむのを防ぎます**（公式のコスト管理の方法）。

### 例2：PR を自動でレビューする

PR を開いたとき、更新したときに、自動でレビューのコメントを付けます。

`.github/workflows/claude-review.yml`

```yaml
name: Claude Review

on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
      issues: read
      id-token: write
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: "https://github.com/anthropics/claude-plugins-official.git"
          plugins: "code-review@claude-plugins-official"
          prompt: "/code-review:code-review --comment ${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
          claude_args: '--allowedTools "mcp__github_inline_comment__create_inline_comment"'
```

公式ドキュメントの PR レビュー例と同じ形です。`plugin_marketplaces` と `plugins` でプラグインを入れ、`/プラグイン名:スキル名` を `prompt` に渡します。

- `--comment` を付けると、レビューが PR のコメントとして投稿されます。
- `claude_args` の `--allowedTools` は、インラインコメントを投稿する仕組みを使うために必要です（公式の説明）。
- ドラフトや閉じた PR、すでに Claude のコメントがある PR は、レビューされません。
- public リポジトリでは、fork からの PR にシークレットが渡されないため、同じリポジトリのブランチからの PR だけがレビューされます。

!!! note "権限の考え方"
    レビューだけなら、公式の例のように、読み取り中心の権限に絞ります（コメントは GitHub App の権限で投稿されます）。
    `id-token: write` は、GitHub App での認証に必要です。
    例1のように `contents: write` を渡すのは、Claude にコードの修正まで任せるときだけにします。

!!! info "ワークフローを書かずに使うレビュー機能もあります"
    Team / Enterprise プランでは、公式の **Code Review** 機能（[出典](https://code.claude.com/docs/en/code-review)）で、ワークフローのファイルなしに PR を自動レビューできます。
    レビュー結果は、インラインコメントと `Claude Code Review` というチェックとして付きますが、これだけでは PR を承認も拒否もしません。
    上のワークフローは、プロンプトやトリガーを自分で決めたいとき、または他のプランで使うときの方法です。

## 運用のポイント

- **組織で使うとき**：公式は、組織レベルでの App のインストールと、組織レベルのシークレットを勧めています。
- **ほかのワークフローを動かしたいとき**：既定の `GITHUB_TOKEN` では、別のワークフローは起動しません（公式の注意）。
- **費用**：API キーで動かす場合は、実行のたびに API の利用料がかかります。`--max-turns` の設定、ワークフローのタイムアウト、同時実行の制限で抑えます。
- **人の承認を残す**：自動で動かしても、**マージやデプロイの前には人が確認する**運用にします。

## このサイトの公開ワークフローとの関係

このサイトには、すでに `.github/workflows/pages.yml`（MkDocs をビルドして Pages に公開）があります。
Claude 用のワークフローは**別ファイル**にして、公開の仕組みと混ぜないのがおすすめです。
前のページの Hooks 例で、`pages.yml` を Claude が勝手に書き換えないようにブロックしているのも、そのためです。
