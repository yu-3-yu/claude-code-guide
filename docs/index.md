# Claude Code 徹底活用

モデルの選び方から、チーム開発での使いこなしまで。Claude Code を日本語で整理した、非公式のガイドです。

!!! warning "2026年12月時点の情報です"
    サンプルのため自動更新はしていません。最新の内容は必ず公式ドキュメントで確認してください。
    数値や仕様は、各ページの出典リンク先の公式情報をもとにしています。

## 内容

### 🧠 モデル

Claude Code で使えるモデルの違い、料金、プラン、切り替え方をまとめています。

| ページ | 内容 |
|---|---|
| [現行モデル](models/index.md) | Fable、Opus、Sonnet、Haiku の一覧と料金（ドルと円） |
| [プラン](models/plans.md) | Pro / Max / Ultra の月額と利用上限 |
| [別名と切り替え方](models/aliases.md) | `opus`、`sonnet` などの別名、`/model` の使い方 |
| [使い分けとコスト](models/guide.md) | 使い分けの目安、1回の作業にかかる金額の例 |

### 👥 チーム活用

チーム全員が同じ土台で Claude Code を使うための仕組みと、実践例をまとめています。
このサイトのリポジトリを題材にした例つきです。

| ページ | 内容 |
|---|---|
| [全体像](team/index.md) | 仕組みの一覧、導入の順番 |
| [CLAUDE.md と設定](team/claude-md.md) | 規約の共有、権限の設定 |
| [Skills とサブエージェント](team/skills.md) | 手順書のコマンド化、役割を限定したエージェント |
| [Hooks](team/hooks.md) | 例外のないルールの強制、自動確認 |
| [MCP とプラグイン](team/mcp-plugins.md) | 外部ツールの共通化、配布 |
| [GitHub Actions](team/github-actions.md) | PR 上での利用、自動レビュー |
| [事例集](team/cases.md) | Stripe、楽天、T-Mobile、Ramp などの公開事例 |

## HTML 版のサンプル

「モデル」の内容は、見た目違いの HTML 版も用意しています。デザインを試すためのサンプルです。

- <a href="html-samples/index.html">シンプルな表形式版</a>
- <a href="html-samples/design-card.html">カード版（アイコン、バッジ、ダークモード対応）</a>

## このサイトについて

- 非公式のサンプルです。Anthropic とは関係がありません。
- 設定例には、公式ドキュメントをもとに作った案が含まれます。実行して検証したものではないので、導入前に試してください。
- 事例の数値は、各社が公表したものです。
