# VS Code 連携：基本操作

出典: [VS Code extension guide](https://code.claude.com/docs/en/vs-code-guide)、[VS Code settings](https://code.claude.com/docs/en/vs-code-settings)、[Permissions](https://code.claude.com/docs/en/permissions)（2026年12月時点で確認）

## ファイルや選択範囲を渡す

| やりたいこと | 操作 |
|---|---|
| ファイルを指定する | `@` に続けてファイル名の一部を入力する（例：`@auth`）。エクスプローラーで右クリックして「**Claude Code: Add to Chat**」も使えます |
| 選択した行を渡す | 行を選択して `Alt+K`（Windows）。`@app.ts#5-10` のような参照が入る |
| ターミナルの出力を渡す | `@terminal:` に続けてターミナルのタイトルを入力する（空白は `_` に置き換える） |
| ブラウザを使う | `@browser` に続けて作業内容を書く |

## 権限のモード

入力欄の下部にあるモード名をクリックして切り替えます。

| モード | 動き |
|---|---|
| **Auto** | v2.1.283 以降の既定。確認の代わりに、別のモデルがほとんどの操作を確認する |
| **Manual** | ファイルの編集と、ほとんどのシェルコマンドの前に確認する |
| **Plan** | やりたいことを説明し、承認を待ってから変更する |
| **Accept edits** | ワークスペース内のほとんどのファイルを、確認なしで編集する |

!!! tip "初めてのとき"
    編集の内容を自分の目で確認したいなら、**Manual** か **Plan** から始めるのがおすすめです。
    ターミナルの CLI では、`Shift+Tab` でモードを切り替えます。

### 計画モード

`/plan` に続けて作業内容を書きます。

```text
/plan 料金表の円換算を見直す
```

計画は、エディタ内に Markdown の文書として開きます。計画にコメントを書き込んでから、承認するか、フィードバックを送ります。
計画モードの途中で計画を開き直すときも、`/plan` と入力します。
再開した会話が計画モードで終わっていた場合は、計画モードが復元されます。復元されないときは、次のメッセージを送る前に **Plan** に切り替えます。

## 差分の確認と取り消し

- **Manual** モードでは、編集前にエディタで差分が開きます。チャットパネルの「**Yes**」「**No**」で答えます。
  回答する前に、差分を**保存しない**でください。
- 取り消したいときは、編集の前に送ったメッセージにカーソルを合わせ、曲がった矢印をクリックして「**Rewind code to here**」を選びます。

## よく使うスラッシュコマンド

| コマンド | 内容 |
|---|---|
| `/model` | モデルの切り替え（[別名と切り替え方](../models/aliases.md)を参照） |
| `/usage` | 使用量の確認 |
| `/plan` | 計画モードで開始 |
| `/compact` | 会話を要約して、文脈を軽くする |
| `/mcp` | MCP サーバーの追加と管理 |
| `/plugins` | プラグインの管理 |
| `/fork` | 会話を分岐させる |
| `/btw` | 会話に加えずに、ちょっとした質問をする |
| `/tasks` | サブエージェントやバックグラウンドのタスクを見る |
| `/export` | 会話を書き出す |

メニューには、Permissions、Hooks、Memory、Sandbox などの項目もあります。

## ショートカット（Windows）

| 操作 | キー |
|---|---|
| エディタと Claude の入力欄を切り替える | `Alt+Y`（拡張機能 2.1.335 以降） |
| 新しいタブで開く | `Shift+Alt+Y` |
| @ 参照を挿入する | `Alt+K` |
| 閉じたセッションを開き直す | `Ctrl+Shift+T` |
| フォーカスビューの切り替え | `Ctrl+Alt+F` |
| 応答の途中で止める | `Esc` |

## 設定

`Ctrl+,` で設定を開き、「Claude Code」で検索します。設定名は `claudeCode.*` です。

| 設定 | 内容 |
|---|---|
| `claudeCode.useTerminal` | `true` にすると、アイコンでパネルではなく CLI が開く（別途 CLI が必要） |
| `claudeCode.initialPermissionMode` | 起動時の権限モード |
| `claudeCode.attachSelection` | 選択範囲を自動で添付する |
| `claudeCode.attachOpenFile` | 開いているファイルを自動で添付する |
| `claudeCode.preferredLocation` | パネルを開く場所（`sidebar` か `panel`） |
| `claudeCode.newLook` | チャットパネルの新しいデザイン。図（Mermaid）の表示などに必要 |

CLI と共有する設定は、`~/.claude/settings.json` にあります。

## 制限事項

公式ドキュメントに載っている主な制限です。

- ターミナルの出力は、**VS Code のシェル統合**があるときだけ読めます。コマンドプロンプトや、既定の実行ポリシーの Windows PowerShell では使えません。
- ターミナル出力のマスキングは、**一部の秘密情報を見逃すことがあります**。機密を扱うときは、公式の注意を確認してください。
- 「Review Session Changes」には、シェルコマンドだけで変更されたファイルが出ないことがあります。
- Amazon Bedrock など、サードパーティのプロバイダーでは、音声入力、プランの使用量バー、クラウドセッションが使えません。ターミナルとタブの読み取りも、Bedrock では使えません。

### 読み取りを制限する設定例（公式）

Claude がターミナルを読む前に確認を求め、タブの一覧を禁止する例です。

```json
{
  "permissions": {
    "ask": ["mcp__claude-vscode__getTerminalCommands"],
    "deny": ["mcp__claude-vscode__getOpenEditors"]
  }
}
```
