# 非対話実行（claude -p）

`-p`（`--print`）を付けると、Claude Code は**対話せずに1回だけ実行して結果を返します**。
スクリプトやパイプラインに組み込むときの基本です。

出典: [Run Claude Code programmatically](https://code.claude.com/docs/en/headless)、[CLI reference](https://code.claude.com/docs/en/cli-reference)

## 基本の形

```powershell
claude -p "この README を要約して" --allowedTools "Read"
```

- 終了コードは、成功が `0`、失敗が `0` 以外です。
- 認証がないなど、実行中の失敗は、**標準出力に結果として出る**ことがあります。終了コードだけで判断せず、出力も確認します。

## 出力の形式

`--output-format` で指定します。

| 形式 | 内容 |
|---|---|
| `text`（既定） | 回答の文章のみ |
| `json` | 結果とメタデータを含む JSON |
| `stream-json` | リアルタイムで流れる、1行1JSON の形式 |

```powershell
claude -p "このプロジェクトを要約して" --output-format json
```

JSON に含まれる主な項目（公式の記載）は次のとおりです。

| 項目 | 内容 |
|---|---|
| `result` | 回答の本文 |
| `session_id` | セッションの ID |
| `total_cost_usd` | 費用の見積もり（ドル） |
| `is_error` | エラーかどうか |
| `subtype` | 種類（API エラーのときも `"success"` のままなので、**`is_error` を確認する**） |
| `structured_output` | `--json-schema` を使ったときの構造化された出力 |

### PowerShell で結果を取り出す

```powershell
$r = claude -p "このプロジェクトを要約して" --output-format json | ConvertFrom-Json
if ($r.is_error) { Write-Error "失敗しました"; exit 1 }
$r.result
```

!!! note
    上の PowerShell の書き方は、公式の例（`jq` を使う bash 版）をもとに、私が置き換えた案です。

## 入力を渡す

標準入力から渡せます（最大 10MB）。

```powershell
git diff HEAD | claude -p "この差分の変更点を、箇条書き3つで要約して"
```

## 権限を決める

無人で動かすときに、最も大事な部分です。

### 使えるツールの指定

| オプション | 動き |
|---|---|
| `--allowedTools` | 確認なしで**実行を許可**するツール。「制限」ではない点に注意 |
| `--disallowedTools` | **禁止**するツール。ツール名だけを書くと、そのツールが Claude から見えなくなる |

```powershell
# 読み取りだけに絞る（編集とシェルを禁止）
claude -p "docs/ の誤字を探して" --allowedTools "Read,Grep,Glob" --disallowedTools "Edit,Write,Bash"
```

### 確認が必要な操作の扱い

- `-p` では、確認が必要な操作は、**既定では拒否**されます（v2.1.302 以降、モードが指定されないとき）。
- `--permission-prompts none`：確認が必要な操作を**すべて拒否**します。誰も答えられない無人の実行向けで、その1回だけ有効です。
- `--permission-mode` で、`default`、`acceptEdits`、`plan`、`auto`、`dontAsk`、`bypassPermissions`、`manual`（`default` の別名）から開始モードを選べます。
- `--permission-prompts` は、v2.1.259 以降で使えます。

```powershell
# 公式の例：自動モードで、確認が必要な操作は拒否する
claude -p "依存関係を更新してテストを実行して" --permission-mode auto --permission-prompts none
```

!!! danger "`bypassPermissions` は使わない"
    すべての確認を飛ばすモードです。無人の実行では、特に危険です。
    まずは**読み取り専用**で始め、必要なツールだけを足していきます。

## 上限を付ける

| オプション | 内容 |
|---|---|
| `--max-turns` | エージェントのターン数の上限（`-p` のみ。既定は無制限） |
| `--max-budget-usd` | 見積もり費用が、この金額に達したら止める（`-p` のみ） |

```powershell
claude -p "docs/ の表記ゆれを探して" --max-turns 10 --max-budget-usd 1
```

- `--max-budget-usd` は、サブエージェントの費用も数えます。ただし、**上限を超えることがあります**（公式の記載）。`--continue` や `--resume` で続けた場合、前の実行分の合計は上限に数えません。

## 会話を続ける

```powershell
# 直近の会話を続ける
claude -p "続けて、修正案も出して" --continue

# セッション ID を指定して続ける
claude -p "続きをお願い" --resume <session_id>
```

- `--continue` は、通常は `claude -p` で作ったセッションを**対象にしません**。含めるには、`claude -p --continue "..."` のように `-p` と一緒に使います（公式の記載）。
- `--no-session-persistence` を付けると、記録をディスクに残しません（再開もできません）。

## 速く・軽く動かす（--bare）

`--bare` は、Hooks、Skills、MCP、自動メモリ、CLAUDE.md の自動読み込みを**省略**します。スクリプトから呼ぶときに速くなります。

- サブスクリプションのログインは使えないので、`ANTHROPIC_API_KEY` が必要です。
- 公式は、将来 `-p` の既定になる予定と書いています。

## そのほか便利なオプション

| オプション | 内容 |
|---|---|
| `--model` | `sonnet`、`opus`、`haiku`、`fable` などの別名か、フルネーム |
| `--append-system-prompt` | 既定のシステムプロンプトの末尾に、文章を足す |
| `--json-schema` | 指定した JSON スキーマに沿った出力を得る（結果は `structured_output`） |
| `--fallback-model` | モデルが過負荷や利用不可のときに切り替える先を指定する（カンマ区切りで複数指定でき、順に試す） |
| `--effort` | 努力レベル（`low`、`medium`、`high`、`xhigh`、`max`、`ultracode`。使えるレベルはモデルによる） |

## 注意点

- 背景の作業がある場合、`-p` は、最後のターンのあと**最大10分**待ちます（環境変数 `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` で変更可）。
- SIGTERM で終了すると、終了コードは `143` です。
