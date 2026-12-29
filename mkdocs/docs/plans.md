# Pro / Max / Ultra プラン

Claude Code はサブスクリプションプランに含まれています。使った分だけ払うのではなく、**月額固定で、利用上限の範囲内**で使います。

| | 🌱 Pro | 🔥 Max | 💎 Ultra |
|---|---|---|---|
| 月額 | 月払い $20（約3,000円）<br>年払い 月あたり $17（約2,550円）<br>※ 年 $200 を一括払い | $100（約15,000円） | $200（約30,000円） |
| Claude Code | 含まれる | 含まれる | 含まれる |
| 5時間ごとの上限 | Pro の基準（1倍） | Pro の5倍 | なし（認証済みアカウント） |
| 週ごとの上限 | 1倍 | 5倍 | 10倍 |
| Opus / Sonnet / Haiku | 使える | 使える | 使える |
| Fable | 利用クレジット（追加課金） | 週間上限の50%まで | 週間上限の50%まで |

## 知っておきたいこと

- 上限は Claude（チャット）と Claude Code で**共有**されます。VS Code などから使った分も同じ枠に入ります。
- Max と Ultra には、Fable 専用の週間上限が別にあります。
- Max と Ultra に付く月額 API クレジット（Max は月$100、Ultra は月$200）は、Claude Code や Claude アプリでは使えません。
- 上限に達したら、次の枠が回復するまで待つことになります。

!!! note "確認できなかった点"
    「何回まで使えるか」という具体的な数字は、公式ページに載っていませんでした。
    また、日本円の価格は確認しておらず、上の円表記はドルからの換算値です。

!!! warning "Sonnet 4.6 について"
    Pro・Max・Ultra では、Sonnet 4.6 が 2026年12月17日にモデル一覧から外れました。
    `claude --model claude-sonnet-4-6` で起動すれば使えます。

## 出典

- [Claude 料金ページ](https://claude.com/pricing)
- [ヘルプ: Pro / Max プランでの Claude Code の利用](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)
