# 事例集：他のチームはどう使っているか

企業や Anthropic が公式サイトで公開している事例と、公式のベストプラクティスから、チーム開発に役立つ部分を整理します。

!!! warning "数値の扱い"
    成果の数値は、**各社や Anthropic が公表したもの**です。条件の違いがあるので、そのまま自分のチームの期待値にはできません。
    たとえば Stripe のページには、特定のAIツール単独の効果は切り分けていないという趣旨の記載があります。
    引用は、短い抜粋と要約にとどめています。詳しくは出典を見てください。

## 企業の事例

### Stripe

出典: [Stripe の事例（Claude Code）](https://claude.com/customers/stripe)

- 約1,370人のエンジニアが、全社で Claude Code を利用。
- Scala から Java への移行で、**1万行を4日で移行**。手作業なら約10人週と見積もられた作業。
- Anthropic と2〜3か月かけて、**署名つきのエンタープライズ版バイナリ**を作り、各PCに事前設定（ルールやトークン）つきで配布。（要約）
- 教育では、Claude を「あらゆる言語を知っているが、業務の文脈を持たない、新しい有能なエンジニア」として扱い、**業務の文脈を渡す**ことを伝えた。（要約）
- 各グループの中で、うまくいったパターンを共有した。（要約）

### 楽天（Rakuten）

出典: [Rakuten の事例（Claude Code）](https://claude.com/customers/rakuten)

- 新機能の市場投入までの期間が **79%短縮**（24営業日から5日）。
- 複雑なオープンソースの実装作業（vLLM）で、**7時間**の連続した自律作業。
- 用途は、単体テスト、API のモック、コンポーネント作成、バグ修正、ドキュメント。（要約）
- PR の AI レビューと、**並列セッション**の活用。（要約）
- 公式の記載：Claude Code は「安全上のガードレール」として働き、非エンジニアも、コードを直接編集せずにコーディングのプロジェクトへ貢献できる。（要旨）

### T-Mobile

出典: [T-Mobile の事例](https://claude.com/customers/t-mobile)

- **重大な問題の70%**を、リリース前の最初のレビュー段階で検出。
- 新機能（T-Life）の出荷が**2倍の速さ**。
- 単純な API 障害の原因特定の時間が **50%以上**短縮。
- 変更前に、Claude にシステムの**ナレッジグラフ**を作らせる。（要約）
- 本番障害の対応ループ（MIRA）では、トリアージのエージェントが修正のマージリクエストを作り、**エンジニアが毎回承認**する。ページ自身が「無人でのリリースではない」と説明している。（要旨）

### Ramp

出典: [Ramp の事例](https://claude.com/customers/ramp)

- 30日で **100万行以上**の AI 提案コードを実装。エンジニア全体の週次利用率は50%。
- 障害の調査時間が**最大80%減**（初期のトリアージ時間についての、早い段階の見込み）。
- **Datadog と Sentry を MCP で接続**して、障害対応に使う（構築を進めている段階）。（要約）
- テストを、通るまで繰り返し実行させる。ドキュメントの自動生成。（要約）
- 営業、リスク、経理などの非エンジニアが、自然言語で Snowflake に問い合わせる。（要約）

### Anthropic 社内のチーム

出典: [How Anthropic teams use Claude Code](https://claude.com/blog/how-anthropic-teams-use-claude-code)（2025年7月24日）

- インフラ：新しく入ったデータサイエンティストが、**コードベースと CLAUDE.md を読ませて**、データパイプラインの依存関係を把握する。（要約）
- セキュリティ：テスト駆動開発と、ドキュメントからの手順書づくり。障害の追跡が「3倍速く」。
- データ基盤：Kubernetes の障害で、**20分**を節約。
- 推論：調査時間が **80%削減**。
- グロースマーケティング：2つのサブエージェントを使った流れで、「何百もの広告を、数時間ではなく数分で」。

## 公式のベストプラクティス

### 検証の方法を渡す

出典: [Best practices](https://code.claude.com/docs/en/best-practices)

> Give Claude something it can run that comes back pass or fail.

合否がはっきり返ってくる**実行可能な確認方法**を渡す、という考え方です。

2026年12月のブログでは、さらに次の方法が紹介されています。

出典: [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)（2026年12月16日）

- **受け入れテストを先に書かせる**：「Before Claude changes any code, we can ask it to write down what "done" means as acceptance tests.」
- **`verify` という Skill に確認手順を書いておく**：コミットの前に、Claude Code が手順を思い出させてくれる。
- 長時間の作業は**クラウドのセッション**で動かす。ノートPCを閉じても続く。（要約）
- **新しいセッションの Claude に、PR をレビューさせる**。（要約）

### 作業の進め方

出典: [Common workflows](https://code.claude.com/docs/en/common-workflows)

- **プランモード**（`claude --permission-mode plan`）で、編集前に方針を確認する。
- **並列の作業ツリー**（`claude --worktree feature-auth`）で、ブランチごとに別のチェックアウトで進める。
- 調査は**サブエージェント**に任せ、ファイルの読み込みを本体の会話に持ち込まない。
- PR は `create a pr` で作成し、`claude --from-pr 1234` で、あとから同じセッションに戻れる。
- リファクタリングは、小さく、テストできる単位で進める。

## 事例から、このリポジトリへ

| 事例の工夫 | このサイトに当てはめると |
|---|---|
| 検証方法を渡す（公式） | `mkdocs build` が通ることを、Stop フックで確認する（[Hooks](hooks.md)） |
| 手順を Skill に（`verify`） | `/update-model-info` と `/review-site-changes`（[Skills](skills.md)） |
| 読み取り専用のレビュー担当 | `fact-checker` サブエージェント（[Skills](skills.md)） |
| チームの規約を CLAUDE.md に（Anthropic インフラ） | 「3形式を同じ内容にする」を書く（[CLAUDE.md](claude-md.md)） |
| 人の承認を残す（T-Mobile） | `git push` を許可リストに入れない（[設定](claude-md.md)） |
| PR の自動レビュー（楽天、Anthropic） | `claude-review.yml`（[GitHub Actions](github-actions.md)） |
| 外部ツールとの接続（Ramp） | 必要になったら `.mcp.json`（[MCP](mcp-plugins.md)） |

## 見つからなかったもの

調べた範囲では、**チームで共有している具体的な Skills 集**を、設定の中身つきで公開している事例は見つかりませんでした。
Skills の例は、公式サンプルと、このサイト向けに作った案が中心です。

## 出典一覧

- [How Anthropic teams use Claude Code](https://claude.com/blog/how-anthropic-teams-use-claude-code)
- [Stripe](https://claude.com/customers/stripe) / [Rakuten](https://claude.com/customers/rakuten) / [T-Mobile](https://claude.com/customers/t-mobile) / [Ramp](https://claude.com/customers/ramp)
- [Best practices](https://code.claude.com/docs/en/best-practices)
- [Common workflows](https://code.claude.com/docs/en/common-workflows)
- [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)
- 仕組みの詳細：[Skills](https://code.claude.com/docs/en/skills) / [Memory](https://code.claude.com/docs/en/memory) / [Subagents](https://code.claude.com/docs/en/sub-agents) / [Hooks guide](https://code.claude.com/docs/en/hooks-guide) / [Plugins](https://code.claude.com/docs/en/plugins) / [Settings](https://code.claude.com/docs/en/settings) / [GitHub Actions](https://code.claude.com/docs/en/github-actions) / [MCP](https://code.claude.com/docs/en/mcp)

*情報の取得時点: 2026年12月。*
