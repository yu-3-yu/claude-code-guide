# Claude Code モデル早見表

Claude Code で使えるモデルを、日本語でまとめたサンプルサイトです。GitHub Pages で公開しています。

> **2026年12月時点**の情報です。自動更新はしていません。最新の内容は公式ドキュメントで確認してください。
> 円換算は 1ドル = 150円 の概算です。非公式のサンプルです。

## 公開ページ

| 種類 | URL |
|---|---|
| シンプル表版 | https://yu-3-yu.github.io/claude-code-models/ |
| カード版 | https://yu-3-yu.github.io/claude-code-models/design-card.html |
| MkDocs 版 | https://yu-3-yu.github.io/claude-code-models/mkdocs/ |

3つとも内容は同じで、見た目と作り方だけが違います。

## 載せている内容

- 現行モデル一覧（Fable 5.2 / Opus 5.6 / Sonnet 5.6 / Haiku 5.5）と料金（ドルと円）
- 用語の説明（学習データの時点、トークン、入力と出力）
- 1回の作業にかかるコストの例
- Pro / Max / Ultra プランでの使い方
- モデルの別名（エイリアス）と切り替え方
- 使い分けの目安

## チーム開発での活用（MkDocs 版のみ）

MkDocs 版には、「Claude Code 徹底活用：チーム開発編」を追加しています。
https://yu-3-yu.github.io/claude-code-models/mkdocs/team/

- 全体像と導入の順番
- CLAUDE.md と設定（共有する設定、権限）
- Skills とサブエージェント（このリポジトリ向けの例つき）
- Hooks（編集ブロック、ビルド確認、通知）
- MCP とプラグイン
- GitHub Actions（`@claude` 呼び出し、PR の自動レビュー）
- 事例集（Stripe、楽天、T-Mobile、Ramp、Anthropic 社内）

設定ファイルの例は、公式ドキュメントをもとに作った案で、実行して検証したものではありません。

## ファイル構成

```
claude-code-models/
├─ index.html                 シンプル表版
├─ design-card.html           カード版（アイコン、バッジ、棒グラフ、ダークモード対応）
├─ mkdocs/
│   ├─ mkdocs.yml             MkDocs の設定（Material for MkDocs）
│   └─ docs/                  MkDocs 版のページ（Markdown）
└─ .github/workflows/
    └─ pages.yml              GitHub Actions による公開設定
```

## 公開の仕組み

`main` ブランチに push すると、GitHub Actions が次の処理をして GitHub Pages に公開します。

1. `mkdocs/` を MkDocs でビルドし、`_site/mkdocs/` に出力する
2. `index.html` と `design-card.html` を `_site/` にコピーする
3. `_site/` を Pages にデプロイする

Pages の設定（Settings → Pages → Source）は **GitHub Actions** にしてください。

## ローカルで確認する

- HTML 版: `index.html` や `design-card.html` をブラウザで開きます。
- MkDocs 版（Python が必要）:

  ```powershell
  pip install mkdocs-material
  cd mkdocs
  mkdocs serve
  ```

  表示された URL（通常は http://127.0.0.1:8000/ ）を開きます。

## 情報源

- [Claude Code ドキュメント: Model configuration](https://code.claude.com/docs/en/model-config)
- [Claude API ドキュメント: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Claude 料金ページ](https://claude.com/pricing)
- [ヘルプ: Pro / Max プランでの Claude Code の利用](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)
