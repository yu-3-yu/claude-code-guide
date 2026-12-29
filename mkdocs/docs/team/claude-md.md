# CLAUDE.md と設定

## CLAUDE.md の置き場所

| 範囲 | 場所 | 共有 |
|---|---|---|
| 組織（管理ポリシー） | Windows: `C:\Program Files\ClaudeCode\CLAUDE.md`<br>macOS: `/Library/Application Support/ClaudeCode/CLAUDE.md`<br>Linux: `/etc/claude-code/CLAUDE.md` | 組織全体 |
| ユーザー | `~/.claude/CLAUDE.md` | 自分のみ |
| プロジェクト | `./CLAUDE.md` または `./.claude/CLAUDE.md` | リポジトリで共有 |
| ローカル | `./CLAUDE.local.md` | 自分のみ（`.gitignore` に追加する） |

出典: [Memory](https://code.claude.com/docs/en/memory)

- 親ディレクトリの CLAUDE.md は起動時に読み込まれます。サブディレクトリのものは、そこのファイルを読み書きするときに読み込まれます。
- `@path/to/file` で、別のファイルを取り込めます。
- `.claude/rules/*.md` に分けて書くと、`paths:` で対象ファイルを絞れます。
- 長さは **200行以内**が目安です。

## 何を書くか、何を書かないか

公式のベストプラクティスには、判断のための問いが書かれています。

> Could it find this by reading the code?（コードを読めばわかるか）
> Would it actually go and look?（実際に見に行くか）
> — [Best practices](https://code.claude.com/docs/en/best-practices)

両方「はい」なら、書かなくて構いません。逆に、次のものを書きます。

- テストやビルドのコマンド
- コードを読むと**誤解しやすい**点
- 文書化されていない決めごと

2026年12月の公式ブログでは、大文字の強調についても触れられています。

> `IMPORTANT` and `MUST` in all caps … Claude applies those too widely. Keep the rule, just write it as a normal sentence.
> — [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)（2026年12月16日）

「重要！必ず！」と書くより、普通の文で理由と一緒に書くほうがよい、という考え方です。

## このリポジトリ向けの CLAUDE.md 例

`claude-code-models/CLAUDE.md`

```markdown
# claude-code-models

Claude Code のモデル情報を日本語でまとめる、GitHub Pages のサンプルサイト。

## 構成
- `index.html`：シンプル表版
- `design-card.html`：カード版
- `mkdocs/docs/`：MkDocs 版（Markdown）
- `main` に push すると GitHub Actions がビルドして公開する

## コマンド
- ローカル確認：`mkdocs serve -f mkdocs/mkdocs.yml`
- ビルド確認：`mkdocs build -f mkdocs/mkdocs.yml -d _check`

## 守ること
- モデル名、料金、プランの数値は、この3形式で必ず同じ内容にする。
  1か所だけ直すと食い違うので、変更時は3か所とも確認する。
- 数値は公式ページから取り、記憶で書かない。出典リンクを残す。
- 円換算は 1ドル = 150円 の概算。ページ冒頭の注記と一致させる。
- 情報の時点（例：2026年12月）は、各ページの冒頭とフッターに書く。
- 日本語の文体は「です・ます」調。
- コミットとプッシュは、頼まれたときだけ行う。
```

!!! tip "ポイント"
    「3形式で同じ内容にする」のように、**コードを読んでもわからないチームの決まり**を書くのが効果的です。
    コマンドや構成も、最低限だけに絞っています。

## パスで絞ったルール

MkDocs の Markdown を触るときだけ読み込ませたい決まりは、`.claude/rules/` に分けます。

`.claude/rules/mkdocs-docs.md`

```markdown
---
paths:
  - "mkdocs/docs/**/*.md"
---

# MkDocs ページの書き方
- 注意書きは `!!! note` / `!!! warning` を使う。
- コマンド例は、言語名つきのコードブロックにする。
- 他ページへのリンクは、相対パスの `.md` で書く。
```

## 共有する設定（settings.json）

`.claude/settings.json` はリポジトリで共有され、`.claude/settings.local.json` は自分だけの設定です。

出典: [Settings](https://code.claude.com/docs/en/settings)

- 優先順位は、管理設定 > コマンドライン > ローカル > 共有プロジェクト > ユーザーです。
- `permissions.allow` などのリストは、ファイル間で**統合**されます。
- 共有ファイルの `allow` は、各メンバーがフォルダを信頼してから有効になります。`deny` と `ask` は、すぐ有効です。
- JSON は厳密な形式で、コメントや末尾のカンマはエラーになります。

### このリポジトリ向けの例

`.claude/settings.json`

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(mkdocs build *)",
      "Bash(mkdocs serve *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Bash(git push --force *)"
    ]
  }
}
```

公式ブログには、チームで共有する `deny` について、次の記載があります。

> These rules go in `.claude/settings.json` at the root of your repo, so everyone on your team gets them.
> — [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)

また、同じ記事は、**間違いを取り消せるかどうか**で線を引く考え方を紹介しています（要旨）。
取り消せるミスはモデルの判断に任せ、取り消せないミス（未コミットの変更を失う、鍵を漏らす）はルールにします。

!!! note "`git commit` と `git push` を allow に入れない理由"
    この例では、コミットとプッシュを許可リストに入れていません。
    `main` への push は公開サイトの更新に直結するので、毎回確認が出るほうが安全です。

### 個人の設定は別ファイルに

- 自分だけの許可やメモは `.claude/settings.local.json` と `CLAUDE.local.md` に書きます。
- どちらも、`.gitignore` に入れておきます。

```gitignore
.claude/settings.local.json
CLAUDE.local.md
```
