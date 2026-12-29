# Hooks

Hooks は、Claude Code の動作の特定のタイミングで、**コマンドを自動実行**する仕組みです。
CLAUDE.md の「お願い」と違い、確実に実行されます。

出典: [Hooks guide](https://code.claude.com/docs/en/hooks-guide)、[Hooks リファレンス](https://code.claude.com/docs/en/hooks)

## 主なタイミング（イベント）

イベントは多数ありますが、チーム開発でよく使うのは次のものです。

| イベント | タイミング | 使い方の例 |
|---|---|---|
| `PreToolUse` | ツール実行の前 | 特定ファイルの編集をブロックする |
| `PostToolUse` | ツール実行の後 | 編集後に自動整形する |
| `Notification` | 入力待ち・許可待ちのとき | 通知を出す |
| `Stop` | Claude が作業を終えるとき | ビルドやテストが通るまで終わらせない |
| `SessionStart` | セッション開始時 | 文脈を再投入する |

## 設定の形

設定ファイル（`.claude/settings.json` など）の `hooks` に書きます。

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "..." }
        ]
      }
    ]
  }
}
```

- `matcher` は、ツール名（`Edit|Write` のように `|` で複数指定）で絞ります。
- 終了コード：**0** は何も判断しない（通常どおり）。**2** は操作をブロックし、標準エラー出力の内容が Claude へのフィードバックになります。それ以外の非0は、ブロックしません。ブロックできるのは `PreToolUse`、`Stop`、`SubagentStop` など一部のイベントです。`PostToolUse`（ツールは実行済み）や `Notification` では、ブロックできません。
- `SubagentStart` / `SubagentStop` では、`matcher` がエージェント名（`agent_type`）で絞り込みます。`Stop` や `UserPromptSubmit` では `matcher` は無視され、毎回動きます。
- 入力の JSON には、共通の項目（`session_id`、`cwd`、`hook_event_name` など）に加えて、サブエージェント内では `agent_id` と `agent_type` が入ります。`SubagentStop` はさらに `last_assistant_message` などを受け取ります。
- `Notification` の `matcher` は、通知の種類（`permission_prompt`、`idle_prompt` など）で絞れます。
- 設定済みの Hooks は `/hooks` で確認できます。

## 公式の例

公式ドキュメントには、次の3種類の例が載っています。

- **自動整形**：`PostToolUse`、`Edit|Write` のあとに `npx prettier --write` を実行する。
- **ブロック**：`PreToolUse` で、`.env`、`package-lock.json`、`.git/` の編集を `exit 2` で止める。
- **通知**：`Notification` で、Claude が入力を待っているときに OS の通知を出す。

## このリポジトリ向けの Hooks 例

!!! warning "動作未確認の例です"
    以下は公式の仕様をもとに作った案です。Windows ではシェルの違いで動き方が変わるため、導入前に試してください。

### 例1：ワークフローの編集をブロックする

`.github/workflows/pages.yml` は、書き換えを誤ると**サイトが公開できなくなる**ファイルです。
Claude が勝手に直さないよう、編集前に止めます。

`.claude/settings.json`（`permissions` と並べて書く）

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "powershell -NoProfile -File \"$CLAUDE_PROJECT_DIR/.claude/hooks/protect-workflows.ps1\""
          }
        ]
      }
    ]
  }
}
```

`.claude/hooks/protect-workflows.ps1`

```powershell
# 標準入力の JSON から、編集しようとしているファイルのパスを取り出す
$payload = [Console]::In.ReadToEnd() | ConvertFrom-Json
$path = $payload.tool_input.file_path

if ($path -match '\.github[\\/]workflows[\\/]') {
    [Console]::Error.WriteLine("ワークフローの編集はブロックされています。人が確認してから変更してください: $path")
    exit 2
}
exit 0
```

=== "bash + jq 版（公式の例に近い形）"

    ```bash
    #!/bin/bash
    path=$(jq -r '.tool_input.file_path')
    case "$path" in
      *.github/workflows/*)
        echo "ワークフローの編集はブロックされています: $path" >&2
        exit 2
        ;;
    esac
    exit 0
    ```

    macOS / Linux や、Git Bash に `jq` を入れた環境向けです。

### 例2：終わる前にビルドを通させる（Stop フック）

MkDocs のビルドが通らない状態で「終わりました」とならないよう、`Stop` で確認します。

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "mkdocs build -d _check 1>&2 || exit 2"
          }
        ]
      }
    ]
  }
}
```

公式ベストプラクティスの例（`pnpm tsc --noEmit 1>&2 || exit 2`）と同じ形です。
失敗すると、標準エラー出力が Claude に戻り、直してから終わろうとします。

- 入力の `stop_hook_active` は、すでに Stop フックの結果で続行中のときに `true` になります。解決しない条件でブロックし続けないよう、スクリプトで確かめられます。
- ブロックが続く場合の上限は公式で決まっており（連続8回で解除）、環境変数 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` で変えられます。
- `_check` フォルダは、`.gitignore` に追加しておきます。

### 例3：通知（Windows）

長い作業を任せている間、別の作業をしていても気づけるようにします。
公式ドキュメントに Windows 向けの例（`powershell.exe` でメッセージボックスを表示）が載っています。

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "powershell.exe -Command \"[System.Reflection.Assembly]::LoadWithPartialName('System.Windows.Forms'); [System.Windows.Forms.MessageBox]::Show('Claude Code needs your attention', 'Claude Code')\""
          }
        ]
      }
    ]
  }
}
```

これは個人の好みなので、共有の `settings.json` ではなく、`.claude/settings.local.json` か `~/.claude/settings.json` に置くのがおすすめです。

## Hooks を使うか、CLAUDE.md に書くか

| ルールの性質 | 置き場所 |
|---|---|
| 例外がない、破られると困る | **Hooks** または `permissions.deny` |
| 状況による、判断してほしい | CLAUDE.md |
| 手順が長い、繰り返す | Skills |
