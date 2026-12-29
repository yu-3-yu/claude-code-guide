# VS Code 連携：トラブルシューティング

出典: [Troubleshooting](https://code.claude.com/docs/en/troubleshooting)、[VS Code troubleshooting](https://code.claude.com/docs/en/vs-code-troubleshooting)、[Setup](https://code.claude.com/docs/en/setup)、[Troubleshoot installation and login](https://code.claude.com/docs/en/troubleshoot-install)（2026年12月時点で確認）

## まず試すこと

1. 拡張機能を最新にする。
2. コマンドパレット（`Ctrl+Shift+P`）で **Developer: Reload Window** を実行する。
3. ターミナルで `claude doctor`（セッション中は `/doctor`）を実行して、インストールを診断する。

## Git が見つからない

```text
git : 用語 'git' は、コマンドレット、関数、スクリプト ファイル、または操作可能なプログラムの名前として認識されません。
```

- **原因**：Git がインストールされていない、または PATH が通っていません。
- **対処**：
    1. [Git for Windows](https://git-scm.com/download/win) をインストールする（または `winget install --id Git.Git -e`）。
    2. **VS Code を完全に閉じて開き直す**。ターミナルも新しく開く。
    3. `git --version` でバージョンが出ることを確認する。

## `claude` コマンドが見つからない

```text
claude : The term 'claude' is not recognized as the name of a cmdlet
```

CLI を入れた場合の問題です。ネイティブ版の実行ファイルは `%USERPROFILE%\.local\bin\claude.exe` にあります。

1. ファイルがあるか確認する。

    ```powershell
    Test-Path "$env:USERPROFILE\.local\bin\claude.exe"
    ```

2. PATH に入っているか確認する。

    ```powershell
    $env:PATH -split ';' | Select-String '\.local\\bin'
    ```

3. 入っていなければ、ユーザーの PATH に追加する（公式の手順）。

    ```powershell
    $currentPath = [Environment]::GetEnvironmentVariable('PATH', 'User')
    [Environment]::SetEnvironmentVariable('PATH', ("$currentPath;$env:USERPROFILE\.local\bin" -replace ';+', ';').TrimStart(';'), 'User')
    ```

4. **新しいターミナルを開いて**、`claude --version` を実行する。

!!! tip "エディタ内のターミナルの場合"
    エディタ内のターミナルは、エディタ自身の PATH を引き継ぎます。PATH を直したら、**エディタを終了して開き直して**ください。

### 複数の場所に入っていて競合している場合

```powershell
where.exe claude
```

npm 版が残っているなら、`npm uninstall -g @anthropic-ai/claude-code` で削除します。WinGet 版を消すなら、`winget uninstall Anthropic.ClaudeCode` です。

### そのほか

- npm でのインストール時に `running scripts is disabled on this system` と出たら、`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` を実行するか、`claude.cmd` を使う。
- Git Bash の場所を認識しないときは、`settings.json` の `env` に `CLAUDE_CODE_GIT_BASH_PATH`（例：`C:\\Program Files\\Git\\bin\\bash.exe`）を設定する。

## ログインできない

| 症状 | 対処 |
|---|---|
| `Not logged in · Please run /login` | 自動で開くサインイン画面で入り直す。開かないときは **Developer: Reload Window** を実行する |
| `API Error: 403 Request not allowed` | claude.ai/settings で契約状況を確認する。Console の場合は、ロールを確認する |
| `That doesn't look like the full code` | ログインコードを、`#` を含めて**全部**貼り付ける |
| ブラウザが開かない | `c` を押して、認証用 URL をコピーし、手動で開く |
| 状態がおかしい | `/logout` → Claude Code を閉じる → `claude` で再度サインイン |

## VS Code 拡張機能の問題

| 症状 | 対処 |
|---|---|
| Claude のアイコンが出ない | ファイルを1つ開く。**ワークスペースの信頼**を確認する（Restricted Mode では動かない）。VS Code が 1.94.0 以降か確認する |
| 拡張機能をインストールできない | `Ctrl+Shift+X` で「Claude Code」を検索する。Open VSX の VSIX ファイルで、**Extensions: Install from VSIX** も使える |
| パネルが真っ白 | 拡張機能を v2.1.309 以降に更新し、ウィンドウを再読み込みして、**Claude Code: Show Logs** を実行する |
| `This session is still open somewhere else` | ほかの `claude` プロセスか、ほかのウィンドウの会話を閉じてから「**Open here anyway**」を押す。ほかに開いていなければ、約10分待つ |
| `Claude Code couldn't load` | **Developer: Reload Window** を実行する。直らなければ **Claude Code: Show Logs** のログを確認する |
| `Ctrl+J` で改行されてしまう | `~/.claude/keybindings.json` で `Chat` の `"ctrl+j": null` を設定し、ウィンドウを再読み込みする（拡張機能 2.1.309 以降） |
| Claude が自分のターミナルやタブを読めない | VS Code のシェル統合がないと読めない（コマンドプロンプトと、既定の実行ポリシーの Windows PowerShell）。`@terminal` で出力を渡す |
| Claude が応答しない | ターミナルで `claude` を実行して、詳しいエラーを確認する |
| フォルダを開いたら会話が変わった | 仕様です。[フォルダとセッション](sessions.md)を参照 |

## インストール用スクリプトが HTML を返す

プロキシや 403 などで、インストールのスクリプトが正しく取得できない場合があります。

```powershell
curl.exe -sI https://downloads.claude.ai/claude-code-releases/latest
```

`HTTP/1.1 200 OK` が返れば、接続は正常です。会社のネットワークでは、プロキシの設定を確認します。

## 確認できなかった点

- 公式のトラブルシューティングにある、上に載せていない項目（TLS 検査プロキシ、アンインストール後の再インストールなど）

詳細は、各出典ページを確認してください。
