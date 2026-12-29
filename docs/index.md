# Claude Code 徹底活用

インストールから、モデルの選び方、自動化、チーム開発での使いこなしまで。Claude Code を日本語で整理した、非公式のガイドです。

!!! warning "2026年12月時点の情報です"
    サンプルのため自動更新はしていません。最新の内容は必ず公式ドキュメントで確認してください。
    数値や仕様は、各ページの出典リンク先の公式情報をもとにしています（2026年12月29日に公式ドキュメントと照合）。

## 読む順番

上から順に読むと、使い始めてからチームで使いこなすまでを一通りたどれます。必要なところだけ読んでも大丈夫です。

```mermaid
flowchart LR
    A["1. 始める<br/>VS Code"] --> B["2. モデルを選ぶ"]
    B --> C["3. 使いこなす<br/>コツ"]
    C --> D["4. 自動化する"]
    D --> E["5. チームで使う"]
```

<div class="grid cards" markdown>

-   :material-microsoft-visual-studio-code:{ .lg .middle } **1. 始める**

    ---

    まず使ってみたい。インストール、サインイン、基本操作、つまずいたときの対処。

    [:octicons-arrow-right-24: VS Code 連携](vscode/index.md)

-   :material-brain:{ .lg .middle } **2. モデルを選ぶ**

    ---

    どのモデルをどう使い分けるか。料金（ドルと円）、プラン、切り替え方。

    [:octicons-arrow-right-24: 現行モデル](models/index.md)

-   :material-lightbulb-on-outline:{ .lg .middle } **3. 使いこなす**

    ---

    日々の使い方を上達させたい。開発者本人や Anthropic、各社の実践的なコツ。

    [:octicons-arrow-right-24: 活用のコツ](tips/index.md)

-   :material-robot-outline:{ .lg .middle } **4. 自動化する**

    ---

    定期的な作業や CI に組み込みたい。`claude -p`、スケジュール、コスト管理。

    [:octicons-arrow-right-24: 自動化の全体像](automation/index.md)

-   :material-account-group-outline:{ .lg .middle } **5. チームで使う**

    ---

    チームで同じ品質で使いたい。CLAUDE.md、Skills、Hooks、完成版定義。まず「課題と対策」から。

    [:octicons-arrow-right-24: 課題と対策](team/challenges.md)

</div>

## 内容

### 1. 始める（VS Code 連携）

VS Code の拡張機能で Claude Code を使うための、インストールから操作、つまずきやすい点までをまとめています。

| ページ | 内容 |
|---|---|
| [はじめかた](vscode/index.md) | 必要なもの、インストール、サインイン |
| [基本操作](vscode/usage.md) | @ 参照、権限モード、計画モード、ショートカット |
| [フォルダとセッション](vscode/sessions.md) | フォルダを開くと会話が変わる理由、履歴、CLI との併用 |
| [トラブルシューティング](vscode/troubleshooting.md) | Git や `claude` が見つからない、ログインできない |

### 2. モデルを選ぶ

Claude Code で使えるモデルの違い、料金、プラン、切り替え方をまとめています。

| ページ | 内容 |
|---|---|
| [現行モデル](models/index.md) | Fable、Opus、Sonnet、Haiku の一覧と料金（ドルと円） |
| [プラン](models/plans.md) | Pro / Max / Ultra の月額と利用上限 |
| [別名と切り替え方](models/aliases.md) | `opus`、`sonnet` などの別名、`/model` の使い方 |
| [使い分けとコスト](models/guide.md) | 使い分けの目安、1回の作業にかかる金額の例 |

### 3. 使いこなす（活用のコツ）

開発者本人や Anthropic のチームが公開している、実践的なコツをまとめています。

| ページ | 内容 |
|---|---|
| [Boris Cherny 氏の12のコツ](tips/index.md) | Claude Code の開発者の「今の使い方」。このサイトへの当てはめつき |
| [Anthropic 公式の上級者向けのコツ](tips/anthropic-tips.md) | 並列作業、計画、Skills、Hooks、権限、定期実行など |
| [Claude Code チームと各社の運用事例](tips/team-practices.md) | レビュー運用、大規模移行、Block、Pictet、Sapeet など |

### 4. 自動化する

画面を使わず、スクリプトやスケジュールから Claude Code を動かす方法をまとめています。

| ページ | 内容 |
|---|---|
| [全体像](automation/index.md) | 4つの方法と選び方、無人で動かすときの心得 |
| [非対話実行](automation/headless.md) | `claude -p`、出力形式、権限、上限 |
| [スケジュール実行](automation/scheduling.md) | `/loop`、クラウド、デスクトップ、GitHub Actions の cron |
| [コストの管理](automation/cost.md) | 使用量の確認、上限の付け方 |
| [claude -p の活用パターン集](automation/patterns.md) | パイプ、CI の検査役、構造化出力、セッション連携、一括処理の考え方 |
| [このリポジトリ向けのレシピ](automation/recipes.md) | 整合性チェック、毎週の点検などの例 |

### 5. チームで使う

チーム全員が同じ土台で Claude Code を使うための仕組みと、実践例をまとめています。
このサイトのリポジトリを題材にした例つきです。

| ページ | 内容 |
|---|---|
| [全体像](team/index.md) | 仕組みの一覧、全体図、導入の順番 |
| [課題と対策](team/challenges.md) | 品質のばらつき、レビュー負荷などの課題と、Skills などの対策 |
| [CLAUDE.md と設定](team/claude-md.md) | 規約の共有、権限の設定 |
| [Skills とサブエージェント](team/skills.md) | 手順書のコマンド化、役割を限定したエージェント |
| [Hooks](team/hooks.md) | 例外のないルールの強制、自動確認 |
| [MCP とプラグイン](team/mcp-plugins.md) | 外部ツールの共通化、配布 |
| [GitHub Actions](team/github-actions.md) | PR 上での利用、自動レビュー |
| [完成版定義：チームスクリプト開発](team/script-dev.md) | そのまま使える CLAUDE.md、Skills、サブエージェントの一式と使い方 |
| [事例集](team/cases.md) | Stripe、楽天、T-Mobile、Ramp などの公開事例 |

## HTML 版のサンプル

「モデル」の内容は、見た目違いの HTML 版も用意しています。デザインを試すためのサンプルです。

- <a href="html-samples/index.html">シンプルな表形式版</a>
- <a href="html-samples/design-card.html">カード版（アイコン、バッジ、ダークモード対応）</a>

## このサイトについて

- 非公式のサンプルです。Anthropic とは関係がありません。
- 設定例には、公式ドキュメントをもとに作った案が含まれます。実行して検証したものではないので、導入前に試してください。ただし「完成版定義（スクリプト開発）」は、実機で通し実行して確認しています。
- 事例の数値は、各社が公表したものです。
