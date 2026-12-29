# Skills とサブエージェント

## Skills とは

繰り返す手順を、`SKILL.md` というファイルに書いておき、`/名前` で呼び出せるようにする仕組みです。
説明文（`description`）が合うときは、Claude が自動で読み込むこともできます。

出典: [Skills](https://code.claude.com/docs/en/skills)

| 種類 | 置き場所 |
|---|---|
| 個人 | `~/.claude/skills/<名前>/SKILL.md` |
| プロジェクト（共有） | `.claude/skills/<名前>/SKILL.md` |
| プラグイン | `<plugin>/skills/<名前>/SKILL.md`（`/plugin名:スキル名` で呼ぶ） |
| 組織 | 管理設定のディレクトリ |

- 以前の `.claude/commands/*.md` も動作し、`/名前` に対応します。今は Skills に統合されています。
- `description` は、Claude が読み込むかどうかを判断するために使うので、書くことが推奨されています。
- frontmatter はすべて任意です。主な項目は、`name`、`description`、`disable-model-invocation`、`user-invocable`（`false` で `/` メニューから隠す）、`allowed-tools`、`model`、`context: fork`（サブエージェントで実行）、`paths` などです。
- 同じ名前が複数あるときは、組織、個人、プロジェクトの順に優先されます。プラグインのスキルは名前空間が付くので、衝突しません。
- `disable-model-invocation: true` を付けると、人が `/名前` で呼んだときだけ動きます。リリースのように副作用がある作業向けです。
- `` !`コマンド` `` と書くと、Skill が Claude に渡る前にコマンドが実行され、結果が埋め込まれます。

### 公式サンプル

`~/.claude/skills/summarize-changes/SKILL.md`（公式ドキュメントの例を要約したもの）

- `description` に「未コミットの変更を要約し、危険なところを指摘する」と書く。
- 本文に `` !`git diff HEAD` `` を置き、差分を取り込む。
- 「2〜3個の箇条書きで要約する」という指示を書く。

## このリポジトリ向けの Skills 例

### 例1：情報更新の手順書（`/update-model-info`）

モデルや料金が変わったときに、3形式をまとめて直す手順です。人が呼んだときだけ動くようにします。

`.claude/skills/update-model-info/SKILL.md`

```markdown
---
name: update-model-info
description: 公式ドキュメントと料金ページを確認し、このサイトのモデル情報・料金・プラン情報を更新する。
disable-model-invocation: true
---

# モデル情報の更新手順

## 1. 公式ページを確認する
次の4ページを読み、モデル名、API ID、料金、コンテキスト、プランの条件を確認する。
- https://code.claude.com/docs/en/model-config
- https://platform.claude.com/docs/en/about-claude/models/overview
- https://claude.com/pricing
- https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan

読めなかった部分や、要約で確認した部分は、そのまま報告する。推測で数値を書かない。

## 2. 現在のサイトと比較する
次の3形式で、同じ項目を探して比較する。
- `html-samples/index.html`
- `html-samples/design-card.html`
- `docs/models/`（`index.md`、`plans.md`、`aliases.md`、`guide.md`）

## 3. 更新する
- 差があれば、3形式すべてを同じ内容に直す。
- 円換算は 1ドル = 150円。ページ冒頭の注記と合わせる。
- 「何年何月時点」の表記を、各ページの冒頭とフッターで更新する。

## 4. 報告する
- 変更した項目を、旧値 → 新値の表で示す。
- 出典のURLを添える。
- コミットとプッシュはしない。
```

!!! info "なぜ手順を書くのか"
    更新のたびに「どのページを見るか」「3か所を揃える」「推測で書かない」を口頭で伝えなくて済みます。
    新しく入ったメンバーも、`/update-model-info` と打つだけで同じ手順を踏めます。

### 例2：差分のレビュー（`/review-site-changes`）

公式サンプルと同じ `` !`git diff HEAD` `` の仕組みで、未コミットの変更を点検します。

`.claude/skills/review-site-changes/SKILL.md`

```markdown
---
name: review-site-changes
description: 未コミットの変更を、数値の整合性と出典の観点でレビューする。
---

# 変更のレビュー

## 現在の変更
!`git diff HEAD`

## 確認すること
1. モデル名、API ID、料金、プランの数値が、3形式（HTML、カード、MkDocs）で一致しているか。
2. 円換算が、1ドル = 150円 で正しく計算されているか。
3. 数値に出典リンクがあるか。確認できなかった点が、その旨で書かれているか。
4. 「何年何月時点」の表記が更新されているか。

問題があれば、ファイル名と該当箇所を挙げる。問題がなければ、その旨を書く。
```

## サブエージェント

役割を限定した別のエージェントです。専用の指示と、使えるツールを決められます。

出典: [Subagents](https://code.claude.com/docs/en/sub-agents)

- 置き場所は `.claude/agents/`（プロジェクト、共有）、`~/.claude/agents/`（個人）、プラグインの `agents/` です。
- Markdown ＋ YAML の形式で、必須項目は `name` と `description` です。本文が、そのエージェントへの指示（システムプロンプト）になります。
- 優先順位は、管理設定、`--agents` フラグ、プロジェクト、個人、プラグインの順です。同じ名前なら、優先度の高い定義が使われます。
- `tools` で使えるツールを絞れます（`disallowedTools` で除外も可能）。`model` でモデル（`sonnet`、`opus`、`haiku`、`inherit` など）も指定できます。
- ほかの任意項目に、`permissionMode`、`maxTurns`、`skills`、`mcpServers`、`hooks`、`memory`、`isolation` などがあります。
- 公式の利用例に、テストログのような**大量の出力を本体の会話から切り離す**、**読み取り専用のレビュー担当**を作る、があります。

### 例：数値の整合性チェック担当

`.claude/agents/fact-checker.md`

```markdown
---
name: fact-checker
description: サイト内の料金、モデル名、プランの数値が3形式で一致しているかを検証する。情報を更新したあとに使う。
tools: Read, Grep, Glob
model: sonnet
---

あなたは、このサイトの数値の整合性を点検する担当です。ファイルは編集しません。

## 点検する対象
- `html-samples/index.html`
- `html-samples/design-card.html`
- `docs/models/` の各 Markdown

## 手順
1. モデル名、API ID、入力・出力料金、プランの月額と上限を、各ファイルから抜き出す。
2. 3形式の間で食い違いがないか比較する。
3. 円換算が 1ドル = 150円 で合っているか、計算し直して確認する。

## 報告
- 食い違いを、ファイル名と行がわかる形で表にする。
- 一致していれば、確認した項目の一覧を添えて、その旨を書く。
```

`tools` を `Read, Grep, Glob` に絞ると、このエージェントは**ファイルを編集できません**。
公式のベストプラクティスにも、同じ考え方（読み取り専用のレビュー担当）が載っています。

!!! tip "レビュー用プロンプトのコツ"
    公式ベストプラクティスには、「問題を探して」と頼むと必ず何かを見つけてくるので、
    `skip style`（スタイルの指摘は不要）のような**除外条件も書いておく**と良い、という趣旨の注意があります。
