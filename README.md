# Claude Code 徹底活用

モデルの選び方から、チーム開発での使いこなしまで。Claude Code を日本語で整理した、非公式のガイドです。
GitHub Pages で公開しています。

> **2026年12月時点**の情報です。自動更新はしていません。最新の内容は公式ドキュメントで確認してください。
> 円換算は 1ドル = 150円 の概算です。非公式のサンプルです。

## 公開ページ

| 種類 | URL |
|---|---|
| トップ（MkDocs） | https://yu-3-yu.github.io/claude-code-models/ |
| 1. 始める（VS Code 連携） | https://yu-3-yu.github.io/claude-code-models/vscode/ |
| 2. モデルを選ぶ | https://yu-3-yu.github.io/claude-code-models/models/ |
| 3. 使いこなす（活用のコツ） | https://yu-3-yu.github.io/claude-code-models/tips/ |
| 4. 自動化する | https://yu-3-yu.github.io/claude-code-models/automation/ |
| 5. チームで使う | https://yu-3-yu.github.io/claude-code-models/team/ |
| HTML 版（シンプル） | https://yu-3-yu.github.io/claude-code-models/html-samples/index.html |
| HTML 版（カード） | https://yu-3-yu.github.io/claude-code-models/html-samples/design-card.html |

## 載せている内容

学ぶ順番（始める → モデルを選ぶ → 使いこなす → 自動化する → チームで使う）に並べています。

### 1. 始める（VS Code 連携）
- はじめかた（必要なもの、インストール、サインイン）
- 基本操作（@ 参照、権限モード、計画モード、ショートカット）
- フォルダとセッション（フォルダを開くと会話が変わる理由、履歴、CLI との併用）
- トラブルシューティング（Git や `claude` が見つからない、ログインできない）

### 2. モデルを選ぶ
- 現行モデル一覧（Fable 5.2 / Opus 5.6 / Sonnet 5.6 / Haiku 5.5）と料金（ドルと円）
- 用語の説明（学習データの時点、トークン、入力と出力）
- Pro / Max / Ultra プランでの使い方
- モデルの別名（エイリアス）と切り替え方
- 使い分けの目安、1回の作業にかかるコストの例

### 3. 使いこなす（活用のコツ）
- Boris Cherny 氏の12のコツ（Qiita の要約をもとに整理。このサイトへの当てはめつき）
- Anthropic 公式の上級者向けのコツ（サポート記事の整理。公式ドキュメントとの照合つき）
- Claude Code チームと各社の運用事例（レビュー運用、大規模移行、Block、Pictet など）

### 4. 自動化する
- 全体像（4つの方法と選び方）
- 非対話実行（`claude -p`、出力形式、権限、上限）
- スケジュール実行（`/loop`、クラウド、デスクトップ、GitHub Actions の cron）
- コストの管理
- claude -p の活用パターン集
- このリポジトリ向けのレシピ

### 5. チームで使う
- 全体像（Mermaid の図つき）と導入の順番
- 課題と対策（品質のばらつき、レビュー負荷など）
- CLAUDE.md と設定（共有する設定、権限）
- Skills とサブエージェント（このリポジトリ向けの例つき）
- Hooks（編集ブロック、ビルド確認、通知）
- MCP とプラグイン
- GitHub Actions（`@claude` 呼び出し、PR の自動レビュー）
- 完成版定義：チームスクリプト開発（CLAUDE.md、Skills、サブエージェントの一式と使い方。実機で通し実行して確認）
- 事例集（Stripe、楽天、T-Mobile、Ramp、Anthropic 社内）

「完成版定義」以外の設定ファイルの例は、公式ドキュメントをもとに作った案で、実行して検証したものではありません。

## ファイル構成

```
claude-code-models/            ※サイト名は「Claude Code 徹底活用」（リポジトリ名は初期の名前のまま）
├─ mkdocs.yml                 MkDocs の設定とナビ（Material for MkDocs）
├─ docs/                      MkDocs のページ（Markdown）。学ぶ順番に 1〜5
│   ├─ index.md               トップ（読む順番、全ページの案内）
│   ├─ vscode/                1. 始める：VS Code 連携
│   ├─ models/                2. モデルを選ぶ
│   ├─ tips/                  3. 使いこなす：活用のコツ
│   ├─ automation/            4. 自動化する
│   └─ team/                  5. チームで使う（完成版定義 script-dev.md を含む）
├─ html-samples/              モデル情報の HTML 版（デザインを試すためのサンプル）
│   ├─ index.html             シンプル表版
│   └─ design-card.html       カード版（アイコン、バッジ、棒グラフ、ダークモード対応）
└─ .github/workflows/
    └─ pages.yml              GitHub Actions による公開設定
```

## 公開の仕組み

`main` ブランチに push すると、GitHub Actions が次の処理をして GitHub Pages に公開します。

1. `mkdocs.yml` と `docs/` を MkDocs でビルドし、`_site/` に出力する
2. `html-samples/` を `_site/html-samples/` にコピーする
3. `_site/` を Pages にデプロイする

Pages の設定（Settings → Pages → Source）は **GitHub Actions** にしてください。

## ローカルで確認する

- HTML 版: `html-samples/index.html` や `html-samples/design-card.html` をブラウザで開きます。
- MkDocs 版（Python が必要）:

  ```powershell
  pip install mkdocs-material
  mkdocs serve
  ```

  表示された URL（通常は http://127.0.0.1:8000/ ）を開きます。

## 情報源

- [Claude Code ドキュメント](https://code.claude.com/docs/en/overview)
- [Claude API ドキュメント: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Claude 料金ページ](https://claude.com/pricing)
- [ヘルプ: Pro / Max プランでの Claude Code の利用](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)
- チーム活用の各ページの末尾に、個別の出典を載せています。
