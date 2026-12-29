# Claude Code モデル早見表

!!! warning "2026年12月時点の情報です"
    サンプルのため自動更新はしていません。最新の内容は必ず公式ドキュメントで確認してください。
    円換算は **1ドル = 150円** で計算した概算です（実際の為替や税は含みません）。

<a href="../html-samples/index.html">シンプルな表形式版</a> ／ <a href="../html-samples/design-card.html">カード版</a> もあります。

## 現行モデル一覧

| モデル | API ID | コンテキスト | 最大出力 | 入力料金<br>（100万トークンあたり） | 出力料金<br>（100万トークンあたり） | 学習データの時点 |
|---|---|---|---|---|---|---|
| 👑 Claude Fable 5.2 | `claude-fable-5-2` | 1M | 128K | $8（約1,200円） | $40（約6,000円） | 2026年6月 |
| 🚀 Claude Opus 5.6 | `claude-opus-5-6` | 1M | 128K | $4（約600円） | $20（約3,000円） | 2026年10月 |
| ⚖️ Claude Sonnet 5.6 | `claude-sonnet-5-6` | 1M | 128K | $2（約300円） | $10（約1,500円） | 2026年10月 |
| ⚡ Claude Haiku 5.5 | `claude-haiku-5-5` | 1M | 128K | $0.10〜（約15円〜） | $0.50〜（約75円〜） | 2026年6月 |

- Opus 5.6 と Sonnet 5.6 を使うには Claude Code v2.1.354 以降が必要です。
- 料金は API（従量課金）の単価です。Pro / Max / Ultra プランでは月額固定です（[プラン](plans.md)を参照）。

## 用語の説明

??? info "学習データの時点（ナレッジカットオフ）"
    モデルが学習に使ったデータの「ここまで」という時期です。それ以降の出来事や新しいバージョンは、モデルが自力では知りません。
    たとえば「2026年10月」なら、2026年10月ごろまでの情報は信頼して使えますが、それより新しい話は調べ直す必要があります。
    Claude Code はファイルや Web を読めるため、足りない最新情報は補えます。

??? info "トークン"
    AI が文章を処理する単位です。日本語は1文字がおよそ1〜2トークン、英語は1単語がおよそ1〜1.5トークンが目安です。

    **100万トークン ≒ 日本語でおよそ50万〜100万字**（文庫本の数冊分）と考えてください。

??? info "入力と出力"
    入力は AI に読ませた量（質問、ファイル、これまでの会話）で、出力は AI が書いた量（回答、コード）です。
    出力のほうが単価は高く、入力の5倍です。

## 出典

- [Claude Code ドキュメント: Model configuration](https://code.claude.com/docs/en/model-config)
- [Claude API ドキュメント: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Claude 料金ページ](https://claude.com/pricing)
- [ヘルプ: Pro / Max プランでの Claude Code の利用](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)

*情報の取得時点: 2026年12月。本ページは非公式のサンプルです。*
