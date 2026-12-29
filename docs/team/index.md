# チーム活用：全体像

Claude Code を1人で使うだけでなく、**チーム全員が同じ土台で使う**ための仕組みと実践例をまとめます。
このセクションの例は、このサイトのリポジトリ（`claude-code-models`）を題材にしています。

!!! warning "例の扱いについて"
    設定ファイルの例は、公式ドキュメントの仕様をもとに、このリポジトリ向けに作成した案です。
    **実際に実行して検証したものではありません**（「完成版定義（スクリプト開発）」は通し実行で確認済みです）。導入前に、手元で試してから共有してください。
    公式ドキュメントからの引用は、出典を明記しています。

## 仕組みの全体像

| 仕組み | 置き場所 | 役割 | 詳細 |
|---|---|---|---|
| **CLAUDE.md** | `./CLAUDE.md`、`.claude/rules/*.md` | プロジェクトの規約や手順を毎回読ませる | [CLAUDE.md と設定](claude-md.md) |
| **設定と権限** | `.claude/settings.json` | 許可・拒否する操作を全員で揃える | [CLAUDE.md と設定](claude-md.md) |
| **Skills** | `.claude/skills/<名前>/SKILL.md` | 手順書を `/名前` で呼べる形にする | [Skills とサブエージェント](skills.md) |
| **サブエージェント** | `.claude/agents/*.md` | 役割を限定した別エージェント（例：読み取り専用のレビュー担当） | [Skills とサブエージェント](skills.md) |
| **Hooks** | `.claude/settings.json` | 特定のタイミングで自動実行・ブロックする | [Hooks](hooks.md) |
| **MCP** | `.mcp.json` | 外部ツールを全員で共通化する | [MCP とプラグイン](mcp-plugins.md) |
| **プラグイン** | `.claude-plugin/` | 上記をまとめて配布する | [MCP とプラグイン](mcp-plugins.md) |
| **GitHub Actions** | `.github/workflows/` | PR や Issue 上で Claude を動かす | [GitHub Actions](github-actions.md)、[自動化](../automation/index.md) |

## 仕組みの全体図

チーム全員が、**同じ共通の土台**を通して Claude Code を使い、成果物が**自動チェックと人のレビュー**を経てマージされる流れです。

```mermaid
flowchart TB
    subgraph BASE["共通の土台（リポジトリで共有）"]
        direction LR
        CM["CLAUDE.md<br>規約・手順"]
        ST["settings.json<br>権限"]
        SK["Skills<br>手順書"]
        AG["サブエージェント<br>役割を限定"]
        HK["Hooks<br>強制ルール"]
        MC[".mcp.json<br>外部ツール"]
    end

    A["Aさん"] --> CC["Claude Code"]
    B["Bさん"] --> CC
    BASE --> CC

    CC --> PR["Pull Request"]
    PR --> CI["自動チェック<br>GitHub Actions<br>ビルド・自動レビュー"]
    CI --> HR["人によるレビュー<br>設計・仕様・リスク"]
    HR --> MAIN["main にマージ"]
```

どの課題に、どの仕組みが効くのかは、[課題と対策](challenges.md)で整理しています。

## 「お願い」と「強制」を区別する

チームで使うときに最も大事な考え方です。

| 種類 | 仕組み | 強制力 |
|---|---|---|
| お願い（文脈） | CLAUDE.md、Skills | Claude が従うことを期待するだけ |
| 強制 | Hooks、`permissions.deny` | 操作そのものを止められる |

公式ドキュメントには次の趣旨の記載があります。

> CLAUDE.md is context, not enforcement.（CLAUDE.md は文脈であり、強制ではない）
> — [Memory](https://code.claude.com/docs/en/memory)（要旨）

> If you keep adding emphasis to a `CLAUDE.md` line and Claude still misses it, that's a sign the line belongs in a hook.
> — [Best practices](https://code.claude.com/docs/en/best-practices)

「`.env` を読ませない」「ワークフローを勝手に書き換えさせない」のように**例外のないルール**は、CLAUDE.md ではなく Hooks や `deny` に置きます。

## 導入の順番（おすすめ）

1. **CLAUDE.md** を書く（コマンドと、コードから読み取れない決まりごとだけ）
2. **`.claude/settings.json`** で、よく使う安全なコマンドを許可し、危険な操作を拒否する
3. **Skills** で、繰り返す手順（情報更新、レビュー）を `/コマンド` にする
4. **サブエージェント**で、読み取り専用のチェック担当を作る
5. **Hooks** で、例外のないルールを強制する
6. **GitHub Actions** で、PR 上のレビューや `@claude` 呼び出しを入れる
7. 必要に応じて **MCP** と **プラグイン**でチームに配布する

## 題材：このサイトのリポジトリ

```text
claude-code-models/
├─ mkdocs.yml              MkDocs の設定
├─ docs/                   MkDocs のページ（Markdown）
│   ├─ index.md            ホーム
│   ├─ models/             モデル情報
│   └─ team/               チーム活用（このセクション）
├─ html-samples/           モデル情報の HTML 版（シンプル版、カード版）
├─ .github/workflows/pages.yml
└─ README.md
```

このサイトの課題は、**同じ情報が3つの形式（HTML、カード、MkDocs）に重複している**ことです。
モデルや料金が変わるたびに、3か所を同じ内容に直す必要があります。これはチーム開発でもよくある「更新漏れ」の構図なので、
各ページの例で「Claude Code でどう防ぐか」を示します。
