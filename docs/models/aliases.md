# 別名と切り替え方

## モデルの別名（エイリアス）

モデル名の代わりに、次の別名を指定できます。

| 別名 | 内容 |
|---|---|
| `default` | アカウントごとの既定モデルに戻す |
| `best` | `opus` と同じモデル |
| `fable` | 最も難しく、長時間かかる作業向けの Fable モデル |
| `opus` | コーディングや複雑な複数ステップ作業の推奨スタート地点 |
| `sonnet` | 範囲が明確な、軽めの作業向け |
| `haiku` | 単純な作業向けの高速・効率的なモデル |
| `sonnet[1m]` | `sonnet` が Sonnet 4.6 のとき、100万トークンのコンテキストで使う |
| `opus[1m]` | 長いセッション向けに、100万トークンのコンテキストで Opus を使う |
| `opusplan` | プランモードでは `opus`、実行時は `sonnet` に切り替える特別モード |

### Anthropic API 利用時の対応先

| 別名 | 対応モデル |
|---|---|
| `opus` | Opus 5.6 |
| `sonnet` | Sonnet 5.6 |
| `haiku` | Haiku 5.5 |

!!! note
    AWS・Google Cloud・Bedrock・Microsoft Foundry 経由では、`haiku` は Haiku 4.5 になります。

## モデルの切り替え方

=== "セッション中"

    ```text
    /model sonnet
    ```

    引数なしの `/model` で選択画面が開きます。選んだモデルは既定値としても保存されます。

=== "起動時"

    ```powershell
    claude --model opus
    ```

    その起動のみ有効です。

=== "環境変数"

    ```powershell
    $env:ANTHROPIC_MODEL = "opus"
    claude
    ```

    その起動のみ有効です。

=== "設定ファイル"

    ```json
    {
      "model": "opus"
    }
    ```

    恒久的に有効です。

現在のモデルは `/status` で確認できます。

## 出典

- [Claude Code ドキュメント: Model configuration](https://code.claude.com/docs/en/model-config)
