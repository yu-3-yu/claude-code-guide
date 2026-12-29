# VS Code 連携：はじめかた

VS Code では、**拡張機能**を入れると、エディタの中で Claude Code を使えます。
このセクションは、Windows で初めて使う人向けに、インストールからつまずきやすい点までをまとめます。

出典: [Use Claude Code in VS Code](https://code.claude.com/docs/en/vs-code)、[Advanced setup](https://code.claude.com/docs/en/setup)（2026年12月時点で確認）

!!! info "このセクションの範囲"
    公式ドキュメントの内容と、このサイトを作る過程で実際に出会ったつまずき（Git の PATH、フォルダを開くとセッションが切り替わる点）をもとにしています。
    確認できなかった点や要約経由の内容は、その旨を書いています。

## 2つの使い方

| | 拡張機能（パネル） | CLI（ターミナル） |
|---|---|---|
| 画面 | VS Code のチャットパネル | ターミナルの文字画面 |
| 差分の確認 | エディタの差分ビューで確認 | ターミナル上 |
| インストール | VS Code の拡張機能を入れる | `claude` コマンドを入れる |
| 向いている人 | 初めて使う人、画面で確認したい人 | コマンド操作に慣れた人、自動化したい人 |

- 拡張機能には、パネル用の Claude Code が**同梱**されています。`claude` コマンドは、PATH には追加されません。
- ターミナルで `claude` を使いたいときは、別に CLI をインストールします。
- CLI と拡張機能は、**会話の履歴と設定を共有**します。

## 必要なもの

- **VS Code 1.94.0 以降**
- 有料プラン（Pro、Max、Ultra、Team、Enterprise）または Claude Console アカウント（無料の claude.ai プランでは使えません）
- 信頼したフォルダ（Restricted Mode では拡張機能が動きません）
- **Git for Windows**（推奨）。Claude Code が Bash ツールを使うために必要です。入っていない場合は、PowerShell が使われます。

!!! tip "Git の確認"
    ターミナルで `git --version` を実行して、バージョンが出ればインストール済みです。
    「用語 'git' は、コマンドレット…として認識されません」と出たら、未インストールか、PATH が通っていません。
    インストール後は、**VS Code を完全に閉じて開き直して**ください。

## 手順

### 1. 拡張機能をインストールする

次のどちらかで入れます。

- VS Code の拡張機能ビュー（`Ctrl+Shift+X`）で「**Claude Code**」を検索してインストールする。
- 公式ドキュメントの「Install for VS Code」リンク（`vscode:extension/anthropic.claude-code`）を開く。
- Cursor など VS Code 系のエディタでは、Open VSX からも入れられます。

### 2. パネルを開く

- エディタの右上にある **Claude のアイコン**（オレンジ色の星形）をクリックする。
- ほかには、ステータスバーの「Claude Code」や、コマンドパレット（`Ctrl+Shift+P`）の「**Claude Code: Open in New Tab**」からも開けます。
- 画面つきの案内を見たいときは、コマンドパレットで「**Claude Code: Open Walkthrough**」を実行します。

アイコンが見えないときは、ファイルを1つ開いてみてください。フォルダを開いただけだと出ないことがあります（公式のトラブルシューティングにも記載）。

### 3. サインインする

初回は、「**Claude.ai subscription**」または「**Anthropic Console**」を選び、ブラウザで認証します。
ブラウザが開かないときは、パネルに出る URL を開き、受け取ったコードを貼り付けて「**Continue**」を押します。
拡張機能と CLI は、**同じログイン情報を共有**します。

アカウントの確認や切り替えは、入力欄で `/` を入力し、「**Status**」「**Switch account**」「**Sign out**」を選びます。
Amazon Bedrock などのサードパーティのプロバイダーを使う場合は、設定 `claudeCode.disableLoginPrompt` をオンにします。

### 4. 話しかけてみる

入力欄にメッセージを書いて `Enter` で送信します。改行は `Shift+Enter` です。
既定では、開いているファイルと選択範囲が Claude に伝わります。v2.1.283 以降は、会話が Auto モードで始まり、確認なしで編集されます（切り替え方は[基本操作](usage.md)）。
`/` を入力するとコマンドの一覧が出ます。

## 必要に応じて：CLI も入れる

ターミナルで `claude` を使いたい場合のインストール方法です。

=== "PowerShell（推奨）"

    ```powershell
    irm https://claude.ai/install.ps1 | iex
    ```

=== "コマンドプロンプト"

    ```text
    curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
    ```

=== "WinGet"

    ```powershell
    winget install Anthropic.ClaudeCode
    ```

    WinGet 版は自動更新されません。`winget upgrade Anthropic.ClaudeCode` で更新します。

- インストール後は、**新しいターミナルを開いて** `claude --version` を実行し、バージョンが出れば成功です。
- ネイティブ版は、バックグラウンドで自動更新されます。
- 管理者権限は不要です。必要な環境は、Windows 10 1809 以降または Windows Server 2019 以降、メモリ 4GB 以上です。

!!! warning "シェルの種類に注意"
    PowerShell 用のコマンドをコマンドプロンプトで実行すると、`'irm' is not recognized` と出ます。
    逆に、コマンドプロンプト用を PowerShell で実行すると、`The token '&&' is not a valid statement separator` と出ます。
    プロンプトの見た目（`PS C:\` か `C:\` か）で、どちらを使っているか確認できます。

## 次のページ

- [基本操作](usage.md)
- [フォルダとセッション](sessions.md)
- [トラブルシューティング](troubleshooting.md)
