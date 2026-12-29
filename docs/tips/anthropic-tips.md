# Anthropic 公式：上級者向けのコツ

Anthropic のサポート記事「Claude Code power user tips」は、**Claude Code チームのワークフローのコツ**をまとめたものです。
50前後の項目があるため、このページでは、カテゴリごとに代表的なものを整理します。

出典: [Claude Code power user tips](https://support.claude.com/en/articles/14554000-advanced-claude-code-usage-tips)（Claude ヘルプセンター）

!!! warning "このページの出典について"
    - 記事の日付は、「更新から1週間以上」とだけ表示され、**絶対的な日付は未確認**です。
    - 一部の機能は、**既定でオフ**だったり、**組織のポリシーによる**とされています（サンドボックス、リモートコントロール、クラウドのジョブ、音声など）。
    - 内容は私の要約です。コマンドの正確な書き方は、記事と公式ドキュメントで確認してください。
    - 項目ごとに、別途公式ドキュメントで確認できたかを付けています（<span class="badge badge-ok">確認済み</span>、<span class="badge badge-todo">この記事のみ</span>）。

記事が最も重視しているのは、**「確認する手段を渡すこと」**です。

## 並列で作業する

| コツ | 内容 | 確認 |
|---|---|---|
| 作業ツリーで3〜5セッション | `claude --worktree` で、ブランチごとに別のチェックアウトで進める。デスクトップアプリにもチェックボックスがある | <span class="badge badge-ok">確認済み</span> |
| サブエージェントを作業ツリーで動かす | サブエージェントのフロントマターに `isolation: worktree` を書く | <span class="badge badge-ok">確認済み</span> |
| `/batch` で一括移行 | 例：`/batch migrate src/ from JavaScript to TypeScript` | <span class="badge badge-ok">確認済み</span> |
| Git 以外の管理 | `WorktreeCreate` と `WorktreeRemove` のフックで対応する | <span class="badge badge-ok">確認済み</span> イベント名は公式に記載 |

## 計画と考え方

| コツ | 内容 | 確認 |
|---|---|---|
| 計画モード | `Shift+Tab` で計画モードにし、計画ができたら編集を自動承認に切り替える。別の Claude に、スタッフエンジニアの立場でレビューさせる | <span class="badge badge-ok">確認済み</span> |
| 途中で計画し直す | 方向がずれたら、押し通さず、計画からやり直す | <span class="badge badge-todo">この記事のみ</span> |
| 努力レベル | `/effort` で `low`、`medium`、`high`、`xhigh`、`max`、`auto`。複雑なコーディングは `xhigh`、難しいデバッグは `max` | <span class="badge badge-ok">確認済み</span> レベルは公式に記載。公式の best-practices は、既定の `medium` で足りることが多く、`max` は任せきりにする難問向けで、通常の作業では考えすぎるとしている |
| セッションに名前を付ける | `claude --name "auth-refactor"` | <span class="badge badge-todo">この記事のみ</span> |

## プロンプトの工夫

記事に載っている例文の趣旨は、次のとおりです。

- 「この変更について私に問い詰めて。私が合格するまで PR を作らないで」
- 「これが動くことを証明して」
- 「今わかっていることをすべて踏まえて、これを捨てて、洗練された解決策で実装し直して」

ほかに、**詳しい仕様を書く**こと、作業を止めずに質問できる `/btw`（例：`/btw what does the retry logic do?`）も紹介されています（`/btw` は <span class="badge badge-ok">確認済み</span> VS Code 拡張のコマンド一覧に記載）。

## CLAUDE.md と記憶

| コツ | 内容 | 確認 |
|---|---|---|
| リポジトリ直下に共有の CLAUDE.md | 間違いを直したら、「同じ間違いをしないよう、CLAUDE.md を更新して」と頼む | <span class="badge badge-ok">確認済み</span> |
| PR で `@claude` を呼ぶ | `/install-github-app` を設定し、PR のレビューで得た学びを CLAUDE.md に足す | <span class="badge badge-ok">確認済み</span> |
| `/memory` と自動メモリ | 自動メモリは `~/.claude/projects/<project>/memory/` に保存される | <span class="badge badge-todo">この記事のみ</span> |
| ノートのディレクトリ | PR のたびに更新するメモ置き場を作る | <span class="badge badge-todo">この記事のみ</span> |

## 確認する手段（最も効果が大きいとされる）

| コツ | 内容 | 確認 |
|---|---|---|
| Chrome 拡張 | ブラウザで、画面を実際に動かして確認させる | <span class="badge badge-ok">確認済み</span> VS Code 拡張の `@browser` に記載 |
| デスクトップアプリ | Web サーバーを自動で起動してテストする | <span class="badge badge-todo">この記事のみ</span> |
| `/simplify` | プロンプトの最後に付けて、変更を簡潔にさせる | <span class="badge badge-todo">この記事のみ</span> |

## Skills、サブエージェント、Hooks

| コツ | 内容 | 確認 |
|---|---|---|
| Skills | `.claude/skills/<名前>/SKILL.md`。以前の `.claude/commands/` も動く。例：`/techdebt` | <span class="badge badge-ok">確認済み</span> |
| スラッシュコマンドの中でシェルを使う | 結果を埋め込む（[Skills のページ](../team/skills.md)の `` !`git diff` `` と同じ仕組み） | <span class="badge badge-ok">確認済み</span> |
| エージェントの置き場所 | `.claude/agents/`（例：`build-validator.md`、`code-simplifier.md`）。`claude --agent <名前>` で起動できる | <span class="badge badge-ok">確認済み</span> 置き場所は公式に記載 |
| 読み取り専用のエージェント | `tools: Read` だけにする | <span class="badge badge-ok">確認済み</span> |
| PR を開いたときのレビュー担当 | コードレビューのエージェントを、PR の作成時に動かす | <span class="badge badge-ok">確認済み</span> GitHub Actions の例 |
| 整形のフック | `PostToolUse` で、`Write` と `Edit` のあとに、整形コマンド（記事の例は `bun run format`）を実行する | <span class="badge badge-ok">確認済み</span> 形式は公式に記載（[Hooks](../team/hooks.md)） |
| 主なイベント | `SessionStart`、`PreToolUse`、`PostToolUse`、`PermissionRequest`、`Stop`、`PostCompact` | <span class="badge badge-ok">確認済み</span> |

## 権限と安全

| コツ | 内容 | 確認 |
|---|---|---|
| `/permissions` | 設定は `.claude/settings.json` に入れて共有する。ワイルドカード例：`Bash(bun run *)`、`Edit(/docs/**)` | <span class="badge badge-ok">確認済み</span> |
| 自動モード | 分類器が各操作を判定する。`Shift+Tab` でモードを切り替える | <span class="badge badge-ok">確認済み</span> 公式では、新しい端末と VS Code のセッションは自動モードで始まる |
| `/sandbox` | ファイルとネットワークを隔離する | <span class="badge badge-ok">確認済み</span> メニューに記載 |
| 長い作業 | 背景のエージェントで検証する。`Stop` フックで続けさせる。サンドボックス内では `--permission-mode=dontAsk` や `--dangerously-skip-permissions` も | <span class="badge badge-ok">確認済み</span> モードは公式に記載 |

!!! danger "`--dangerously-skip-permissions` について"
    記事は、**サンドボックス内**での使用を前提に紹介しています。サンドボックスの外では、すべての確認を飛ばす危険な設定なので、使わないでください。
    記事は「ralph-wiggum」プラグインも紹介していますが、**Anthropic が審査したものではない**と注記されています。

## 定期実行とリモート

| コツ | 内容 | 確認 |
|---|---|---|
| `/loop` | 最大3日。例：`/loop 5m /babysit`、`/loop 30m /slack-feedback`、`/loop 1h /pr-pruner` | <span class="badge badge-ok">確認済み</span>（公式は繰り返しの期限が30日と記載。記事の「3日」は古い可能性があります） |
| `/schedule` | クラウドの定期ジョブ。例：毎日のドキュメント更新を Slack の `#docs-update` に知らせる | <span class="badge badge-ok">確認済み</span> |
| スマホから | モバイルアプリ、`/plugin install imessage@claude-plugins-official` | <span class="badge badge-todo">この記事のみ</span> |
| ローカルとクラウドの行き来 | `claude --teleport`、`/remote-control`、`claude remote-control`（Pro、Max、Ultra、Team、Enterprise、CLI v2.1.51 以降） | <span class="badge badge-todo">この記事のみ</span> |

## MCP

| コツ | 内容 | 確認 |
|---|---|---|
| 追加方法 | `claude mcp add`、または `settings.json` の `"mcpServers"` | <span class="badge badge-ok">確認済み</span> |
| BigQuery | `bq` コマンドを使う。記事に、「SQL を6か月以上、1行も書いていない」という発言がある | <span class="badge badge-todo">この記事のみ</span> |
| Slack | バグ報告の Slack のスレッドを渡して、「直して」と頼む | <span class="badge badge-todo">この記事のみ</span> |
| プラグイン | `/plugin`、社内マーケットプレイスを `settings.json` に設定 | <span class="badge badge-ok">確認済み</span> |

## 環境の整備

- `/config`：出力スタイル（Explanatory、Learning）、`/terminal-setup`（Shift+Enter、Apple のターミナルは対象外）、`/statusline`、`/color`、`/keybindings`
- `/voice`：音声入力
- `settings.json` は **git にコミットして共有**し、`"env"` 項目で環境変数も設定する。
- 複数のリポジトリ：`--add-dir`、`/add-dir`、`"additionalDirectories"`（<span class="badge badge-ok">確認済み</span> `--add-dir` は公式に記載）
- 会話の分岐：`/branch`、または `claude --resume <session-id> --fork-session`
- スクリプト用：`--bare`（起動が約10倍速い）。例：`claude -p --output-format=stream-json --verbose --bare`（<span class="badge badge-ok">確認済み</span> `--bare` は公式に記載）。記事によれば、将来は `claude -p` の既定になる予定です。`--bare` はフック、Skills、MCP、CLAUDE.md を読み込まず、claude.ai のログインも使わないので、API キーなどを自分で渡します

## 公式の best-practices で補うこと

公式の [Best practices](https://code.claude.com/docs/en/best-practices) にあり、上の記事に少ない、または載っていない要点です（2026年12月に確認）。

| コツ | 内容 |
|---|---|
| 途中で止める | `Esc` で今のターンを止める。`/rewind`（または空の入力で `Esc` を2回）で、コードと会話を戻せる。同じ修正が2回失敗したら、3回目ではなく `/clear` して、プロンプトを書き直す。チェックポイントは、Bash だけが触れたファイルを戻さない |
| 終わりの条件を渡す | プロンプトで頼む、`/goal`（別のモデルが毎ターン条件を確認する）、`Stop` フック（終了コード 2 で作業に戻す。連続8回で上限）、`/code-review`。「テストが通った」だけでなく、実行したコマンドと出力を求める |
| 作業ツリーの準備 | 作業ツリーには `.env` など gitignore のファイルがない。リポジトリ直下の `.worktreeinclude` に書くと、コピーされる。依存関係の入れ方は CLAUDE.md に書く |
| 放置して走らせる前の5問 | 「終わり」が分かるか、自分で確認できるか、触ってよい範囲、止める条件（`--max-turns`、`--max-budget-usd`）、結果の行き先と承認者 |
| 守らせたい規則 | 例外がない規則は、CLAUDE.md ではなく、フックや deny ルールにする |
| 権限の負担を減らす | 確認が多いときは、`/fewer-permission-prompts` で、読み取りだけの呼び出しを許可リストにする |
| もう要らない古い助言 | 「コンテキストを厳しく管理する」「IMPORTANT や大文字で強調する」「`think hard` と書く」「CLAUDE.md にアーキテクチャを書く」などは、今のモデルでは不要または逆効果とされる。`/clear` と `ultrathink` は有効 |

## 記事の内容と公式ドキュメントの違い

| 点 | 記事 | 公式ドキュメント |
|---|---|---|
| `/loop` の期限 | 最大3日 | 繰り返しの予定は作成から**30日**で期限切れ（v2.1.330 以降。それより前のバージョンで作ったものは7日） |

記事は「更新から1週間以上」とあるため、**古い記述が残っている可能性**があります。数値や期限は、公式ドキュメントを優先してください。

## 2つの出典の違い

| | Cherny 氏の12のコツ（[前のページ](index.md)） | このサポート記事 |
|---|---|---|
| 視点 | 開発者**個人**の今の使い方 | Claude Code **チーム**のコツ集 |
| 特徴 | クラウドと Projects、自動モード、「大きく任せる」 | 作業ツリー、Skills、Hooks、権限など、**具体的な機能と設定**が多い |
| レビューの考え方 | `/code-review` を CI で | `/simplify` や、別の Claude にレビューさせる |
| 自動モード | すべてで使う | 選択肢のひとつ。分類器が判定する |
