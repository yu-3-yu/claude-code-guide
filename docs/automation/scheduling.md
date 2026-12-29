# スケジュール実行

決まった時間や間隔で、Claude Code を自動で動かす方法です。

出典: [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)、[Routines](https://code.claude.com/docs/en/routines)、[Desktop scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks)、[GitHub Actions](https://code.claude.com/docs/en/github-actions)

## 3つの方法の比較

| | クラウド（ルーティン） | デスクトップ | `/loop` |
|---|---|---|---|
| 動く場所 | Anthropic のクラウド | 自分のPC | 自分のPC |
| PC の電源 | **不要** | 必要 | 必要 |
| セッション | 不要 | 不要 | **開いたまま**が必要 |
| 最短の間隔 | 1時間 | 1分（Claude が設定したとき）、フォームからは1時間 | 1分 |

それとは別に、**GitHub Actions の `schedule`（cron）**でも定期実行できます。

## `/loop`：セッション中の繰り返し

セッション内で、一定間隔でプロンプトを繰り返します。

```text
/loop 5m デプロイの状況を確認して
```

- 間隔は、`s`（秒）、`m`（分）、`h`（時間）、`d`（日）で指定します。秒は、**分に切り上げ**られます。
- 間隔を省略すると、Claude が毎回、1分〜1時間の間で待ち時間を決めます。
- Claude Code が動いていて、**待機中のときだけ**実行されます。取り逃した分の埋め合わせはありません。
- 繰り返しの予定は、作成から**30日で期限切れ**になります（v2.1.330 より前は7日）。
- 1つのセッションで、最大 **50件**まで予定を持てます。
- 間隔を指定した繰り返しは、止めるときに Claude へ取り消しを頼みます。`Esc` や `Ctrl+C` では止まりません。
- 間隔を省略した（Claude が待ち時間を決める）繰り返しは、次の実行を待っている間に、空の入力欄で `Esc` を押すと止められます。
- 環境変数 `CLAUDE_CODE_DISABLE_CRON=1` で、この機能を無効にできます。

## クラウドのスケジュール（ルーティン）

PC を閉じていても、クラウド上で動きます。

- 作成は、claude.ai/code/routines か、セッション内の `/schedule`（`/routines` でも可）です。
- トリガーは、**スケジュール、API、GitHub** の3種類です。
- 研究プレビューで、Pro、Max、Ultra、Team、Enterprise で使えます。
- 作成時に権限モードは**選べず**、自動モードで始まります。
- 1時間より短い間隔の式は、**拒否**されます。
- `/schedule` には、claude.ai のサブスクリプションでのログインが必要です。Console の API キーでは使えません。

!!! note "確認の範囲"
    1時間あたりの実行回数の上限などは、取得時に要約された部分にあるため、このサイトでは載せていません。
    研究プレビューの機能なので、公式ページで最新の条件を確認してください。

## デスクトップのスケジュール

Claude Desktop アプリの機能です（v1.1.5368 以降）。

- アプリが**開いていて**、PC が起きているときだけ動きます。
- 頻度は、Hourly、Daily、Weekdays、Weekly、Manual、Custom（cron 式、ローカル時間）から選びます。
- 取り逃した分は、過去**7日間**を確認して、**1回だけ**追いかけて実行します。
- タスクごとに、権限モードを設定します。

## GitHub Actions の定期実行

リポジトリのワークフローで、cron を使います。PC もアプリも不要です。

```yaml
on:
  schedule:
    - cron: "0 9 * * *"

# ...
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: "Generate a summary of yesterday's commits and open issues"
          claude_args: |
            --model claude-opus-5-5
```

（公式ドキュメントの例）

- スケジュールは、**デフォルトブランチ**からだけ実行されます。
- public リポジトリでは、**60日間リポジトリに動きがないと、スケジュールが無効**になります。
- `claude_args` の `--max-turns` で、反復回数を制限できます。

## どれを選ぶか

| 状況 | おすすめ |
|---|---|
| 開発中に、短い間隔で状況を確認したい | `/loop` |
| PC を閉じても、毎日動かしたい | クラウドのスケジュール |
| コードや Issue と結びついた定期作業 | GitHub Actions の cron |
| 自分のPCのファイルを使う定期作業 | デスクトップのスケジュール |

## 費用への影響

スケジュールされた作業や、サブエージェントは、実行のたびに**全文脈**を送るため、使用量を消費します。
詳しくは、[コストの管理](cost.md)を参照してください。
