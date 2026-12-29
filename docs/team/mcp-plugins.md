# MCP とプラグイン

## MCP：外部ツールをチームで共通化する

MCP（Model Context Protocol）は、Claude Code を外部のサービスやツールにつなぐ仕組みです。
チームで同じ接続を使うには、**プロジェクトスコープ**の設定を使います。

出典: [MCP](https://code.claude.com/docs/en/mcp)

| スコープ | 保存場所 | 共有 |
|---|---|---|
| ローカル（既定） | `~/.claude.json`（プロジェクトごと） | 自分のみ |
| プロジェクト | プロジェクト直下の `.mcp.json` | リポジトリで共有（バージョン管理向け） |
| ユーザー | `~/.claude.json` | 自分の全プロジェクト |

- 同じ名前のサーバーが複数のスコープにあるときは、ローカル、プロジェクト、ユーザーの順に優先されます（設定は統合されず、優先された側の定義が丸ごと使われます）。
- 接続方式は、HTTP が推奨で、SSE は非推奨です。ローカルのプロセスを動かす stdio もあります。
- 対話セッションでは、`.mcp.json` のサーバーを使う前に**承認を求められます**。選んだ承認は `claude mcp reset-project-choices` でリセットできます。
- `claude -p`（非対話の実行）では、プロジェクトスコープのサーバーが確認なしで読み込まれる場合があります。
  不要なら `disabledMcpjsonServers`、`--setting-sources`、`--strict-mcp-config` で止めます。
- リポジトリにコミットした `enableAllProjectMcpServers` などの自動承認は、信頼していないフォルダでは無視されます。
- 設定内では、`${VAR}` や `${VAR:-default}` で環境変数を展開できます。**トークンは書き込まず、環境変数で渡します。**

### 追加コマンドの例（公式の例）

```powershell
# HTTP サーバー（認証ヘッダー付き）
claude mcp add --transport http secure-api https://api.example.com/mcp --header "Authorization: Bearer your-token"

# ローカルの stdio サーバー
claude mcp add --transport stdio airtable -- npx -y airtable-mcp-server

# チームで共有（.mcp.json に保存）
claude mcp add --transport http shared-server --scope project https://example.com/mcp
```

`.mcp.json` の形は次のとおりです。

```json
{
  "mcpServers": {
    "shared-server": {
      "type": "http",
      "url": "https://example.com/mcp"
    }
  }
}
```

### 事例にみる MCP の使いどころ

[事例集](cases.md)の Ramp では、**Datadog と Sentry を MCP で Claude Code につなぐ**取り組みを進めています（公式事例の記載）。
エラー情報を人が貼り付けなくても、Claude が直接取りに行けるようになる使い方です。

!!! info "このサイトのリポジトリでは"
    このサイトは静的サイトなので、MCP は必須ではありません。
    連携先（Issue 管理、監視ツールなど）が増えたら、`.mcp.json` で共有する、と考えれば十分です。

## プラグイン：まとめて配布する

プラグインは、Skills、サブエージェント、Hooks、MCP を**ひとまとめにして配る**仕組みです。

出典: [Plugins](https://code.claude.com/docs/en/plugins)

```text
my-plugin/
├─ .claude-plugin/
│   └─ plugin.json        マニフェスト
├─ skills/
│   └─ review/SKILL.md    /my-plugin:review として呼べる
├─ agents/
│   └─ reviewer.md
├─ hooks/
│   └─ hooks.json
└─ .mcp.json
```

- **マーケットプレイス**は、`.claude-plugin/marketplace.json` を置いたリポジトリやディレクトリで、「カタログ」にあたります（ストアではありません）。
- インストールは、セッションで `/plugin` を開き、Discover タブから行います。たとえば `commit-commands@claude-plugins-official` のように、名前で指定できます。
- インストールの範囲は3つです。
    - **ユーザー**：自分の全プロジェクト
    - **プロジェクト**：リポジトリの `.claude/settings.json` で全員に有効化（ただし、各メンバーがインストールする必要があります）
    - **ローカル**：このリポジトリで、自分だけ
- プラグインは**ユーザーの権限で動きます**。導入前に中身を確認してください。
- 有効なプラグインは、Skills とエージェントの名前を毎回の文脈に追加します。入れすぎないようにします。
- 管理設定で、マーケットプレイスの許可・禁止や、プラグインの強制インストールもできます。
- 試作中は、`--plugin-dir` で、マーケットプレイスなしに読み込めます。
- 公式のマーケットプレイス（`claude-plugins-official`）は、対話セッションの初回起動時に自動で追加されます（管理ポリシーで禁止していない場合）。
- 入れたプラグインを消さずに止めるには、`/plugin` または `claude plugin disable` を使います。

### いつプラグインにするか

| 状況 | おすすめ |
|---|---|
| 1つのリポジトリの中だけで使う | `.claude/skills/` などに直接置く |
| 複数のリポジトリで同じものを使う | プラグインにして配る |
| 組織で標準のものを配り、管理したい | 管理設定＋マーケットプレイス |

このサイトの `/update-model-info` や `fact-checker` は、1つのリポジトリ向けなので、**直接置く**形で十分です。
