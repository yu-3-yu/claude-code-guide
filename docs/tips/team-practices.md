# Claude Code チームと各社の運用事例

Claude Code のチーム自身や、導入した企業の運用事例を、**「どう運用したか」**に注目して整理します。

!!! warning "数値の扱い"
    ここに出てくる数値は、**Anthropic や各社が自分たちで公表したもの**で、第三者の監査を受けたものではありません。
    条件が違うので、そのまま自分のチームの目標にはできません。
    内容は要約です。引用は短い抜粋にとどめています。詳しくは、各出典を見てください。

## A. Claude Code チーム自身の運用

### 1. コードレビューの運用

出典: [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic)（2026年10月15日、Addy Osmani ほか）

**運用の特徴**
- **CLAUDE.md は短く保ち、コードオーナーが書く `REVIEW.md` を併用**する。
- すべての PR に **AI のレビュー**が付く。セキュリティのレビューは、マージを止められる。
- 人の承認の数（なし、1人、2人）は、**作成者ではなく、分類器がリスクで決める**。信頼できる作成者には、軽い経路がある。
- 「**自分でマージしたら、自分が責任を持つ**」という規範。マージキュー、フィーチャーフラグ、段階的なリリースを使う。
- レビューの**往復は3回まで**。それを超えたら、レビュー側が、作成者に考え直すよう求める。

**公表された数値（要約）**
- Claude Code の**コードの約90%**は、Claude が書いている。
- マージされた PR は、6月から9月で**2倍以上**。差し戻しの割合は、**40%以上減った**。
- 実質的なレビューコメントが付いた社内 PR は、**16%から54%**へ。
- 1回のレビューで通る PR は、**65%から78%**へ。5回以上かかる PR は、**8.9%から1.5%**へ減った。

**学べること**
> we started optimizing for the minimum amount of human review time that doesn't raise reverts or incidents.

目標を「**差し戻しや障害を増やさない範囲で、人のレビュー時間を最小にする**」に置いた、という趣旨です。
また、指摘された問題の**約59%は、もともとあったコード**だったと書かれています。

### 2. PR が増えても、レビューを維持する

出典: [Our PRs doubled every 45 days. Here's how code review kept up.](https://claude.dev/blog/our-prs-doubled-every-45-days)（2026年12月8日、Mohamed Hegazy）

**運用の特徴**
- **Claude Approvals**（ベータ）：変更ごとに、誰が承認すべきかを決める、決定論的なポリシー。**チームごとに上書き**できる。
- **PR Steward**（ベータ）：承認された PR を、マージまで運ぶ（衝突や失敗したテストを直す。**承認とマージはしない**）。
- 事故、差し戻し、修正の後追いから作る、**成果ベースの評価**。

**公表された数値（要約）**
- 週にマージされる変更：**3,099件（6月1日）から38,876件（11月初め）**へ。
- 1,000件あたりの差し戻し：**4.9件（6月）から1.6件（10月）**へ。
- 11月初めには、**変更の96%が、人のレビュー1人以下**。ポリシーが許す範囲で、約3分の1は人のレビューなし。
- Web の承認待ちの中央値：**5時間から2時間**。最初の push から本番まで：**21時間から8時間**。

**学べること**
- 「**AI のレビューを足すだけでは、足りない**」と明記されている。
- 全社共通の1つのポリシーは**うまくいかず**、**チームごとのポリシー**が機能した。
- **人なしのマージは、最初は信用されなかった**。信頼ができるまで、レビューを依頼し続けた。

### 3. 大規模なコード移行

出典: [How Anthropic runs large-scale code migrations with Claude Code](https://claude.com/blog/ai-code-migration)（2026年7月16日）

**運用の特徴：6段階のループ**
ルールブック、依存関係の地図、不足の洗い出し、ストレステスト、実装・レビュー・修正の分担、コンパイル・テスト・動作の一致の確認、という流れです。
- 敵対的なレビュー担当と、再ビルドを直列にするビルドデーモンを使う。
- **実装には小さなモデル、レビューには大きなモデル**を使う。

**公表された数値（要約）**
- Bun の Zig から Rust への移植：**約100万行を2週間以内**。マージ前に、既存のテストが**100%**通った。マージ後の不具合は19件で、すべて修正された。
- そのトークン消費は、API 料金で**約16.5万ドル**と書かれている（約2,475万円、1ドル = 150円の概算）。
- Python から TypeScript への移植：**16.5万行を週末で**、数百のエージェントと8つの段階の関門を使った。

**学べること**
> Don't use the largest model for everything.

> The core insight is that you don't fix the code. You fix the process (loop) that produced the code.

**コードを直すのではなく、そのコードを作った手順（ループ）を直す**、という考え方です。
テストがない場合は、元の実装と動作を比べる**審判役のスクリプト**を Claude に作らせます。

## B. 企業の運用事例

### 4. Block：大きなモデルが、小さなモデルを束ねる

出典: [How Block orchestrates Claude Fable across thousands of pull requests](https://claude.com/resources/articles/how-block-orchestrates-claude-fable-across-thousands-of-pull-requests)（2026年10月8日）

- 大きなモデルが、全社的な移行を指揮し、**Opus や Sonnet などの小さなモデルを、最大数十個**動かして編集とテストをさせる。人のエンジニアが、方向を決める。
- 1回の移行が、**数百〜数千の PR**にまたがることがある（記事は、「1,000件ほどの PR をマージすることもある」と例示している）。
- **安全策**：main へのマージと本番へのデプロイは人が行う。デプロイには、人の承認が2つ必要。エージェントの変更にもセキュリティチェックを走らせる。ツールの層に、安い（モデルを使わない）チェックを置く。
- 毎日または毎週、**技術的負債を見つけるエージェントのパス**を回している。

> Using Fable to fix a typo in a README is a very bad use of resources.

タイポの修正に、最も高いモデルを使うのは無駄、という趣旨です。**用途に合わせたモデル選び**（[使い分けとコスト](../models/guide.md)）の裏づけにもなります。

### 5. Pictet：ガバナンスと段階的な導入

出典: [Pictet の事例](https://claude.com/customers/pictet)（日付の表示なし。2026年初めに導入開始）

- **用途や利用者の種類ごとに、段階的に展開**する。最初は、制約が最も緩い開発者から。
- リスク、情報セキュリティ、データ保護のチームが、**既存のリスクの枠組みを土台に、AI のポリシーを共同で作った**。
- パートナーとのハッカソン、**半日のワークショップを25回**開いて、約500人に研修した。約700人がアクセス権を持つ。
- データはスイスと EU にとどまり、専用の API ゲートウェイを通る。
- 成果（要約）：50以上の指令に対する**コンプライアンスの差異分析**が、従来「3人で2週間」の見積もりから、**数時間**になった。

> Broad impact doesn't just magically happen

広い効果は自然には出ない、という趣旨です。**ツールを配るだけでなく、人を巻き込む**ことが大事だと述べています。

### 6. Shopify、Atlassian、PayPal

いずれも、公式の事例ページです。Claude Code に**固有の数値は載っていません**。

| 企業 | 内容（要約） | 出典 |
|---|---|---|
| Shopify | 社内ツールの開発に Claude Code を多用する。フロントエンド以外の社員も、画面やワークフローを作れる | [事例](https://claude.com/customers/shopify) |
| Atlassian | エンジニアリング全体で多用。最近は、プロダクトマネージャーやデザイナーなど**非技術職**にも広げる試験を行った | [事例](https://claude.com/customers/atlassian) |
| PayPal | 技術チームで**最もよく使われる AI ツールのひとつ**。データ照会の MCP サーバーを自作した | [事例](https://claude.com/customers/paypal) |

### 7. Sapeet（日本）：毎週の機能紹介動画

出典: [Qiita の記事](https://qiita.com/subaru__sato/items/8e2c9e76153dced4b703)（2026年12月21日、佐藤 昴氏）

!!! note "第三者の記事です"
    Anthropic の公式ではなく、**ページに、Sapeet のキャンペーンの PR 表示**があります。内容は、私が読んだ範囲の要約です。

- 毎週金曜に、その週のリリースを紹介する**1〜2分の動画**を作る。営業とカスタマーサクセス向け。
- Claude Code が、その週の PR を集め、**何を入れるか、どう伝えるか**を提案する。**プロダクトマネージャーが決める**。Claude Code が台本と素材を作り、動画に書き出す。
- 候補の一覧から完成まで、**30分〜2時間**。
- 別チームが作った**キットを再利用**した。

**つまずいた点（要約）**
- 元の資料が古かったり曖昧だったりして、**不正確な動画を、2回出しかけた**（新機能と説明したが、実際は設定が変わっただけ、など）。
- PR にスクリーンショットはあっても、画面の録画がないことが多い。
- タブレットの幅で撮った画面が、営業の人を誤解させた。**PC の幅で撮り直させた**。
- PR のタイトル（`chore:` など）で絞ると、見た目の変更を見逃した。**「画面の見た目が変わったか」で判断する**指示に変えた。

!!! tip "この事例の教訓"
    AI に任せる作業でも、**材料（元の資料）の鮮度と正確さ**が、成果物の正しさを決めます。
    「人が決める部分」と「Claude が作る部分」を分けている点は、[チーム活用の課題と対策](../team/challenges.md)の考え方と同じです。

## C. 調査

### 8. IDC の調査（Anthropic の後援）

出典: [Understanding the business value of Claude Code](https://claude.com/resources/articles/understanding-the-business-value-of-claude-code)（2026年12月3日）

- 対象は、**米国の4つの組織**（金融、製造、医療、専門サービス）。2026年の第1四半期から、第2四半期の初めにかけて取材した。
- 4組織の平均で、**開発者の時間の46.7%を節約**（40時間の週で、18.7時間分の余力）と推定している。
- **コードの近代化と移行**は、平均で50%以上速くなったとされる。
- 全文は、フォーム入力が必要で、**私は読んでいません**。数値は、Anthropic の要約ページにもとづきます。**Anthropic の後援**を受けた調査です。

## 事例から学べるパターン

| パターン | 事例 | このサイトへの当てはめ |
|---|---|---|
| 人のレビューの量を、リスクで変える | Claude Code チーム（承認の数を、分類器が決める） | 数値の変更は厳しく、誤字の修正は軽く扱う |
| レビューは、AI を足すだけでは足りない | Claude Code チーム（PR が増えた事例） | 自動レビューと、人の確認を分ける（[課題と対策](../team/challenges.md)） |
| チームごとにポリシーを持つ | 同上 | 全体の CLAUDE.md と、ディレクトリごとの `.claude/rules/` |
| 用途に合わせてモデルを選ぶ | Block、Anthropic の移行事例 | 校正は Haiku か Sonnet、設計は Opus（[使い分けとコスト](../models/guide.md)） |
| コードではなく、手順（ループ）を直す | Anthropic の移行事例 | 間違いが出たら、Skill や CLAUDE.md を直す |
| 「完了」を、ファイルやテストで判定する | 同上 | `mkdocs build` が通ること（[Hooks](../team/hooks.md)） |
| 人の承認を残す | Block（デプロイは人が承認） | `main` へのマージは、人が確認する |
| 段階的に展開し、研修する | Pictet | 小さな変更から、Claude Code を使い始める |
| 材料の鮮度を確認する | Sapeet | 数値は、必ず公式ページから取る |

## 限界と、読んでいない関連記事

- **日本語の事例は、1件（Sapeet）しか読めていません。** 日本の企業の公式な事例は、見つかりませんでした。Zenn の検索は、結果を取得できませんでした。
- 他の企業（Canva、Cursor、Figma、Vercel、Datadog など）の事例は、**取得していません**。「ない」のではなく、「調べていない」です。
- Anthropic の事例ページには、Claude Code の絞り込みで70件の事例があります。私が見たのは、1ページ目のごく一部です。
- Palo Alto Networks の事例は、**Claude Code ではなく API の事例**だったため、除きました。
- 私が読んでいない、関連しそうな記事です。
    - [A practical guide to shipping with Claude Code](https://claude.dev/blog/a-practical-guide-to-shipping-with-claude-code)（2026年11月24日）
    - [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification)（2026年11月16日）
    - [The path to an AI-native SDLC](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start)（2026年12月17日）
    - [How the Claude Code team uses artifacts](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts)（2026年12月16日）

## 関連ページ

- [Boris Cherny 氏の12のコツ](index.md)
- [Anthropic 公式の上級者向けのコツ](anthropic-tips.md)
- [事例集（Stripe、楽天、T-Mobile、Ramp）](../team/cases.md)
