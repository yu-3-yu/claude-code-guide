# claude -p の活用パターン集

`claude -p`（非対話実行）は、**Unix のコマンドのように、他のコマンドとつないで使える**のが特徴です。
ここでは、公式ドキュメントに載っているパターンを中心に、用途別に整理します。基本のオプションは[非対話実行](headless.md)を参照してください。

出典: [Run Claude Code programmatically](https://code.claude.com/docs/en/headless)、[Common workflows](https://code.claude.com/docs/en/common-workflows)、[GitHub Actions](https://code.claude.com/docs/en/github-actions)、[Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)、[How Anthropic runs large-scale code migrations with Claude Code](https://claude.com/blog/ai-code-migration)（2026年7月16日）

!!! info "このページの印"
    | 印 | 意味 |
    |---|---|
    | <span class="badge badge-ok">例あり</span> | 公式ドキュメントに、コマンドの例がある |
    | <span class="badge badge-note">説明のみ</span> | 公式に説明はあるが、コマンドの例はない |
    | <span class="badge badge-idea">案（未検証）</span> | このサイトのために私が作った案（**未検証**） |

    公式の例は bash の書き方です。PowerShell では、パイプや引用符の書き方が変わります。
    コマンドの正確な書き方は、各出典を確認してください。

## 1. 基本：質問とパイプ

| パターン | 印 |
|---|---|
| 1回だけ質問する | <span class="badge badge-ok">例あり</span> |
| ツールを許可して作業させる | <span class="badge badge-ok">例あり</span> |
| ログを渡して、原因を聞く | <span class="badge badge-ok">例あり</span> |
| Git の履歴を要約する | <span class="badge badge-ok">例あり</span> |

```bash
# 1回だけ質問する
claude -p "What does the auth module do?"

# ツールを許可して作業させる
claude -p "Find and fix the bug in auth.py" --allowedTools "Read,Edit,Bash"

# ログを渡して、原因を聞く（結果をファイルに保存）
cat build-error.txt | claude -p 'concisely explain the root cause of this build error' > output.txt

# Git の履歴を要約する
git log --oneline -20 | claude -p "summarize these recent commits"
```

- 標準入力から渡せるのは、**最大10MB**です。
- 公式は、CI、コミット前のフック、一括処理で使える形として、パイプの使い方を紹介しています。

## 2. ビルドスクリプトと CI の検査役

| パターン | 印 |
|---|---|
| npm スクリプトで、誤字を検査する | <span class="badge badge-ok">例あり</span> |
| PR の脆弱性をレビューする | <span class="badge badge-ok">例あり</span> |
| 確認が必要な操作は拒否する | <span class="badge badge-ok">例あり</span> |
| 厳しく制限した CI（`--permission-mode dontAsk`。公式の説明：締めつけた CI 向け） | <span class="badge badge-note">説明のみ</span> |
| 編集だけを許可する | <span class="badge badge-ok">例あり</span> |
| ステージした変更をコミットする | <span class="badge badge-ok">例あり</span> |

```bash
# npm スクリプトで誤字を検査する（package.json の scripts に書き、npm run lint:claude で実行）
"lint:claude": "git diff main | claude -p \"you are a typo linter. ...\""

# PR の脆弱性をレビューする
gh pr diff "$1" | claude -p --append-system-prompt "You are a security engineer. Review for vulnerabilities." --output-format json

# 確認が必要な操作は拒否する
claude -p "Update the dependency pins and run the tests" --permission-mode auto --permission-prompts none

# 編集だけを許可する
claude -p "Apply the lint fixes" --permission-mode acceptEdits

# ステージした変更をコミットする
claude -p "Look at my staged changes and create an appropriate commit" --allowedTools "Bash(git commit *)"
```

### 差分をパイプで渡す理由
公式は、`git diff main | claude -p ...` のように**差分をパイプで渡す**と、Claude が差分を読むための Bash の許可が**要らない**と説明しています。
読み取り専用の検査では、**権限を最小にできる**書き方です。

### プラグインやMCPの読み込みを確認する
`system/init` というイベントの `plugin_errors` と `mcp_server_errors` を調べ、空でなければ失敗させる、という CI の門番が公式に説明されています（<span class="badge badge-note">説明のみ</span>）。

## 3. 構造化された出力

| パターン | 印 |
|---|---|
| JSON で受け取る | <span class="badge badge-ok">例あり</span> |
| スキーマに沿った出力（`--json-schema`） | <span class="badge badge-ok">例あり</span> |
| ストリーミング | <span class="badge badge-ok">例あり</span> |
| 費用の記録（JSON の `total_cost_usd` を読む） | <span class="badge badge-note">説明のみ</span> |

```bash
# JSON で受け取り、本文だけ取り出す
claude -p "Summarize this project" --output-format json | jq -r '.result'

# スキーマに沿った出力（スキーマの中身は省略）
claude -p "Extract the main function names from auth.py" --output-format json --json-schema '{...}' | jq '.structured_output'

# ストリーミング
claude -p "Explain recursion" --output-format stream-json --verbose --include-partial-messages
```

- 結果を使う前に、**`is_error` を確認**します。
- `structured_output` は、有効な出力が得られないと、**欄そのものがない**ことがあります。
- スキーマの JSON は、PowerShell では引用符の扱いが難しいため、**ファイルに書いて渡す**など、環境に合わせて工夫が必要です。

## 4. セッションをつなぐ

| パターン | 印 |
|---|---|
| 直前の会話を続ける | <span class="badge badge-ok">例あり</span> |
| セッション ID を保存して再開する | <span class="badge badge-ok">例あり</span> |
| 背景作業の結果も読む | <span class="badge badge-ok">例あり</span> |

```bash
# 直前の会話を続ける
claude -p "Now focus on the database queries" --continue

# セッション ID を保存して、あとで再開する
session_id=$(claude -p "Start a review" --output-format json | jq -r '.session_id')
claude -p "Continue that review" --resume "$session_id"

# 背景作業の結果も読む
claude -p "Run the test suite in the background and report the result" --allowedTools "Bash" --output-format json | jq -r '.earlier_results[]?, .result'
```

- `earlier_results` を使うには、v2.1.353 以降が必要です。
- 「レビュー → 絞り込み → まとめ」のように、**段階を分けて、同じ文脈で続ける**使い方ができます。

## 5. 定期実行と GitHub Actions

| パターン | 内容 | 印 |
|---|---|---|
| 毎日のレポート | `schedule` の cron で、前日のコミットと Issue を要約する | <span class="badge badge-ok">例あり</span> |
| `@claude` に応答する | コメントの `@claude` で起動する対話モード | <span class="badge badge-ok">例あり</span> |
| PR の自動レビュー | `prompt: "/code-review:code-review --comment <PR の番号>"` | <span class="badge badge-ok">例あり</span> |
| ターン数を絞る | `claude_args: "--max-turns 5 --model claude-sonnet-5 ..."` | <span class="badge badge-ok">例あり</span> |
| 背景作業の待ち時間を延ばす | `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=1800000 claude -p "<prompt>"`（30分） | <span class="badge badge-ok">例あり</span> |
| スクリプト向けの軽量モード | `claude --bare -p "Summarize README.md" --allowedTools "Read"` | <span class="badge badge-ok">例あり</span> |

- `--bare` は、公式が「スクリプトと SDK 呼び出しの推奨モード」とし、将来 `-p` の既定になる予定だと書いています。`ANTHROPIC_API_KEY` が必要です。
- `-p` の自動モードは、**自分で `--permission-mode auto` を指定する必要がある**と、2026年12月のブログに書かれています。
- 定期実行の詳細は、[スケジュール実行](scheduling.md)を参照してください。

## 6. 他の言語から使う（Agent SDK の代わり）

Python と TypeScript 以外の言語から、同じ仕組みを使う方法として、公式は次のように案内しています。

> run the CLI as a subprocess with the `-p` flag and `--output-format json`
> — [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)

## 7. 大規模な作業：複数のセッションを束ねる

Anthropic のブログには、大規模なコード移行で、**スクリプトが複数のエージェントを束ねる**考え方が紹介されています（コマンドの例はなく、<span class="badge badge-note">説明のみ</span>）。

- 「完了」を、**出力のファイルがディスクにあるか**で判定する。これなら、途中で止まっても、続きから再開できる。
- 未処理のファイルを**バッチに分けて**、実装を担当するエージェントに渡す。
- 移行の元となる処理の**ルールブック**を先に作り、最後にコンパイルとテストで検証する。

!!! tip "一括処理を作るときの設計"
    - **冪等**にする：何度動かしても、同じ結果になり、済んだものは飛ばす。
    - **完了の判定**を、会話の内容ではなく、ファイルやテストの結果にする。
    - 最初は**1件だけ**で試し、費用と結果を確認してから広げる。

## 8. このサイト向けの案

!!! warning "動作未確認の案です"
    公式の例を、このサイト向けに置き換えた案です。**実行して検証していません。**
    最初は小さな対象で、`--max-turns` と `--max-budget-usd` を小さくして試してください。

### 日本語の校正（誤字検査の応用）<span class="badge badge-idea">案（未検証）</span>

公式の「誤字を検査する」例を、日本語の文書向けに置き換えます。差分だけを渡すので、読み取りの権限は要りません。

```bash
git diff origin/main...HEAD -- docs/ | claude -p "あなたは日本語の校正担当です。差分に追加された文章の、誤字、表記ゆれ、です・ます調の乱れだけを一覧にしてください。文章の好みは指摘しないでください。" --max-turns 3
```

### 数値の整合性レビュー（PR レビューの応用）<span class="badge badge-idea">案（未検証）</span>

公式の「PR の脆弱性レビュー」と同じ形で、観点だけを変えます。

```bash
git diff origin/main...HEAD | claude -p --append-system-prompt "あなたは、このサイトの数値の整合性を点検する担当です。料金、モデル名、プランの数値が、docs/models/ と html-samples/ で食い違っていないかを見てください。" --output-format json
```

### 全ページの一括チェック（ループ）<span class="badge badge-idea">案（未検証）</span>

公式ドキュメントには、**シェルのループで一括処理する例は見つかりませんでした**。考え方は、上の「大規模な作業」と同じです。
次は PowerShell での案です。

```powershell
Get-ChildItem docs -Recurse -Filter *.md | ForEach-Object {
    $r = Get-Content $_.FullName -Raw |
        claude -p "この文書の、事実として確認できていない断定を一覧にして。なければ「なし」と答えて。" --max-turns 3 --max-budget-usd 0.5 --output-format json |
        ConvertFrom-Json
    "{0}: {1}" -f $_.Name, $r.result
}
```

- ファイルの数だけ費用がかかります。**まず1ファイルで試し**、`total_cost_usd` を見てから広げます。
- 1つの失敗で全体が止まらないよう、`is_error` の確認を足すとよいです。

## 9. 公式ドキュメントで見つからなかった使い方

調べた範囲では、次のものは、**コマンドの例が見つかりませんでした**。

- ファイルの翻訳（i18n）
- `xargs` や `for` による一括処理
- コミットメッセージや PR の説明を作る、単独のコマンド（ステージした変更をコミットする例のみ）
- Git のフック（pre-commit など）から `claude -p` を呼ぶ例（説明に言及があるだけ）
- Makefile のターゲット
- CI のワークフローでの `--json-schema`

「見つからなかった」ことは、「できない」ことではありません。ただし、**公式の例がないので、動作を自分で確かめる**必要があります。

## 10. パターンの選び方

| やりたいこと | おすすめ |
|---|---|
| ログや差分を、1回だけ分析したい | パイプ（1.） |
| PR や変更を、毎回自動で検査したい | CI の検査役（2.）、GitHub Actions（5.） |
| 結果を、別のプログラムで使いたい | 構造化された出力（3.） |
| 段階を分けて深掘りしたい | セッションをつなぐ（4.） |
| 決まった時間に動かしたい | 定期実行（5.） |
| 多数のファイルを処理したい | 大規模な作業の設計（7.）、まず1件で試す |

## 注意点

- 無人で動かすときは、**権限を最小にし、上限を付ける**（[非対話実行](headless.md)、[コストの管理](cost.md)）。
- `--bare` を使うと、**Hooks や CLAUDE.md が読み込まれません**。それらに頼る場合は、使わないでください。
