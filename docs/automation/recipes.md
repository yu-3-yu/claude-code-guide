# このリポジトリ向けのレシピ

このサイト（`claude-code-models`）で使える、自動化の具体例です。

!!! warning "動作未確認の例です"
    公式ドキュメントのオプションを組み合わせて作った案です。**実行して検証していません。**
    最初は小さな対象で試し、`--max-turns` と `--max-budget-usd` を小さく設定してください。

## レシピ1：差分の要約（コミットメッセージ案）

変更内容から、コミットメッセージの案を作ります。**読み取り専用**で、ファイルは変更しません。

```powershell
git diff --staged | claude -p "この差分から、日本語のコミットメッセージ案を1つ作って。1行目は50文字以内。" --disallowedTools "Edit,Write,Bash" --max-turns 3
```

- 標準入力から差分を渡す形は、公式の例（`git log ... | claude -p ...`）と同じです。
- 出力は案です。そのままコミットせず、人が確認してから使います。

## レシピ2：数値の整合性チェック

[Skills のページ](../team/skills.md)の `fact-checker` と同じ点検を、コマンドで実行します。

```powershell
$prompt = "docs/models/ と html-samples/ に書かれたモデル名、料金、プランの数値が一致しているか確認して。食い違いを、ファイル名つきの一覧で報告して。ファイルは編集しないで。"
claude -p $prompt --allowedTools "Read,Grep,Glob" --disallowedTools "Edit,Write,Bash" --max-turns 15 --max-budget-usd 1 --output-format json
```

結果を、スクリプトで処理する例です。

```powershell
$r = claude -p $prompt --allowedTools "Read,Grep,Glob" --disallowedTools "Edit,Write,Bash" --max-turns 15 --max-budget-usd 1 --output-format json | ConvertFrom-Json
if ($r.is_error) { Write-Error "チェックに失敗しました"; exit 1 }
$r.result
Write-Host ("推定費用: {0} USD" -f $r.total_cost_usd)
```

## レシピ3：PR 前の確認をまとめて実行する

コミット前に、ビルドと整合性チェックを続けて実行する PowerShell スクリプトの例です。

`scripts/precheck.ps1`

```powershell
# 1. サイトがビルドできるか
mkdocs build -d _check
if ($LASTEXITCODE -ne 0) { Write-Error "ビルドに失敗しました"; exit 1 }

# 2. 数値の整合性（読み取り専用）
$prompt = "docs/models/ と html-samples/ の料金・モデル名が一致しているか確認して。食い違いだけを一覧で報告して。"
$r = claude -p $prompt --allowedTools "Read,Grep,Glob" --disallowedTools "Edit,Write,Bash" --max-turns 15 --max-budget-usd 1 --output-format json | ConvertFrom-Json
if ($r.is_error) { Write-Error "整合性チェックに失敗しました"; exit 1 }
$r.result
```

## レシピ4：GitHub Actions で毎週チェックする

毎週月曜に、公式ページとの食い違いを調べて、**Issue にまとめる**ワークフローの案です。
サイトの情報が古くなっていないかを、定期的に見張ります。

`.github/workflows/weekly-check.yml`

```yaml
name: Weekly info check

on:
  schedule:
    - cron: "0 0 * * 1"   # 毎週月曜 0:00 (UTC)
  workflow_dispatch:

jobs:
  check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      issues: write
      id-token: write
    steps:
      - uses: actions/checkout@v6
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            docs/models/ に書かれたモデル名と料金を、次の公式ページと比べてください。
            - https://platform.claude.com/docs/en/about-claude/models/overview
            - https://claude.com/pricing
            食い違いがあれば、内容を GitHub の Issue にまとめてください。
            ファイルは編集しないでください。
          claude_args: |
            --model sonnet
            --max-turns 10
```

注意点は次のとおりです。

- **コードを直接直さず、Issue にまとめるだけ**にして、人が確認してから更新します（[Skills の `/update-model-info`](../team/skills.md) で更新する流れ）。
- `ANTHROPIC_API_KEY` は、リポジトリの**シークレット**に登録します。ワークフローに直接書かないでください。
- 実行のたびに、API の利用料がかかります。`--max-turns` で抑えます。
- GitHub の定期実行は、**デフォルトブランチ**からだけ動きます。public リポジトリでは、**60日間動きがないと無効**になります。
- 公式ページの内容や構造が変わると、比較の精度が落ちます。結果は参考情報として扱います。

## レシピ5：Hooks と組み合わせる

[Hooks](../team/hooks.md) で、Stop のときに `mkdocs build` を走らせる設定を入れておくと、
非対話実行でも、**ビルドが通らない状態では終わらない**ようにできます。

ただし、`--bare` を付けると Hooks は**読み込まれません**。Hooks に頼る場合は、`--bare` を使わないでください。

## 自動化を広げる順番

1. まず、**読み取り専用**の `claude -p`（レシピ1、2）で、手元で慣れる。
2. 結果をスクリプトで処理する（レシピ3）。
3. 定期実行に広げる（レシピ4）。このときも、**Issue に報告するだけ**から始める。
4. 編集まで任せる場合は、**PR を作らせて、人が確認する**形にする。
