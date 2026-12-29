# 完成版定義：チームスクリプト開発

チームで運用スクリプト（PowerShell）を作り、直し、レビューするための CLAUDE.md、Skills、サブエージェントの一式です。
このページのファイルを置けば、そのまま使い始められます。

## 何が解決するか

| チームの困りごと | 受け持つもの |
|---|---|
| 人によって書き方や品質が違う | CLAUDE.md の「完了の定義」と「スクリプトの決まり」 |
| 作り方の手順が人によって違う | Skill `/new-script`、`/change-script` |
| 作った本人のテストは、思い込みを見逃す | サブエージェント `script-test-writer` |
| レビュアーが、機械でも見つかる問題に時間を取られる | `tools/check.ps1` と、サブエージェント `script-reviewer` |
| PR の説明が人によって違う | Skill `/pre-pr` |

## 役割の分け方

どこに何を書くか迷ったら、次の基準で決めます。

| 置き場所 | 書くもの | 読まれるとき |
|---|---|---|
| **CLAUDE.md** | どの作業でも守ること（決まり、検査コマンド、完了の定義） | 毎回。自作のサブエージェントにも読み込まれる |
| **Skill** | 特定の作業の手順 | その作業のときだけ |
| **サブエージェント** | 別の目で見てほしい仕事 | 呼び出されたとき。それまでの会話は見えない |
| **`tools/check.ps1`** | 機械で合否を決められること | 検査コマンドを実行したとき |

サブエージェントに会話が見えないことは、ここでは利点です。テスト担当もレビュー担当も、作った側の思い込みに引きずられません。

## 全体の流れ

```mermaid
flowchart TB
    REQ["依頼"] --> Q{"新しく作る？<br>直す？"}
    Q -- 作る --> NEW["/new-script"]
    Q -- 直す --> CHG["/change-script"]
    NEW --> TW["script-test-writer<br>ヘルプだけを頼りにテストを書く"]
    TW --> CHK["tools/check.ps1<br>文字コード・静的解析・テスト"]
    CHG --> CHK
    CHK -- 失敗 --> FIX["直す（3回まで）"] --> CHK
    CHK -- 合格 --> H1["人が動きを確認してコミット"]
    H1 --> PRE["/pre-pr"]
    PRE --> RV["script-reviewer<br>事故につながる点だけを見る"]
    RV --> H2["人が PR を出し、レビューする"]
```

## 使い方

### 新しく作る

```text
/new-script 90日より古いログを削除したい。対象は指定したフォルダの直下の .log だけ
```

「〜するスクリプトを作って」と普通に頼んでも、Claude が説明文を見てこの Skill を選びます。
依頼には、**目的、入力、変更・削除するもの、失敗したときの動き**を書くと、質問が減ります。

### 直す

```text
/change-script Remove-OldLog 保存日数を引数で変えられるようにしたい
```

引数の名前や出力の項目を変えるなど、使っている人に影響する変更は、実装の前に確認が入ります。

### PR を出す前

```text
/pre-pr
```

検査、一次レビュー、説明文の作成までを行います。人が打ったときだけ動きます。コミットや PR の作成はしません。

### レビューだけ頼む

```text
script-reviewer で scripts/Remove-OldLog.ps1 を見て
```

### 人がすること

- 依頼の内容と、Claude が「自分で判断した」と報告した点を確認する
- 変更や削除をするスクリプトは、テスト用のフォルダで `-WhatIf` を付けて一度動かす
- PR では、設計、業務の要件、影響範囲を見る。書式は見なくてよい

## 準備

### ファイルの配置

```text
team-scripts/
├─ CLAUDE.md
├─ .claude/
│   ├─ skills/
│   │   ├─ new-script/
│   │   │   ├─ SKILL.md
│   │   │   └─ template.ps1
│   │   ├─ change-script/SKILL.md
│   │   └─ pre-pr/SKILL.md
│   └─ agents/
│       ├─ script-test-writer.md
│       └─ script-reviewer.md
├─ tools/check.ps1
├─ scripts/          スクリプト本体
└─ tests/            テスト
```

`template.ps1` と `check.ps1` は、**BOM 付き UTF-8** で保存してください。VS Code では、右下の文字コードの表示から「エンコード付きで保存」→「UTF-8 with BOM」を選びます。

### モジュールを入れる（各自1回）

```powershell
Install-Module Pester -MinimumVersion 5.0 -MaximumVersion 5.99 -Scope CurrentUser -SkipPublisherCheck -Force
Install-Module PSScriptAnalyzer -Scope CurrentUser
```

Windows には古い Pester 3.4 が最初から入っていますが、構文が違うため使えません。
**Git for Windows** も必要です。検査コマンドを Bash ツールで実行するためです。
社内の PC で外部からの取得が制限されている場合は、管理者に入手方法を確認してください。

---

## 定義1：CLAUDE.md

`CLAUDE.md`

```markdown
# team-scripts

チームで使う運用スクリプト（PowerShell）を管理するリポジトリ。
実行環境は Windows PowerShell 5.1。PowerShell 7 専用の構文（`&&`、`??`、三項演算子など）は使わない。

## 構成
- `scripts/動詞-名詞.ps1`：スクリプト本体。1ファイル1機能
- `tests/動詞-名詞.Tests.ps1`：本体と同じ名前のテスト（Pester 5 の構文）
- `tools/check.ps1`：検査。文字コード、静的解析、テストの有無、テスト結果をまとめて見る

## 検査コマンド
- 1本だけ：`powershell -NoProfile -ExecutionPolicy RemoteSigned -File tools/check.ps1 -Name 動詞-名詞`
- 全部：`powershell -NoProfile -ExecutionPolicy RemoteSigned -File tools/check.ps1`
- ファイルを新しく作った直後や、文字コードで失敗したとき：上のコマンドに `-FixBom` を付ける
- 検査コマンドは Bash ツールで、単独で実行する。PowerShell ツールからの実行や、`cd`、`echo` などをつなげた実行は、許可の設定に一致せず止まる。

## 完了の定義
次をすべて満たしたら「できた」と報告してよい。満たせないものがあれば、完了とせずにそれを報告する。
1. 検査コマンドが終了コード 0 で終わる
2. 先頭のヘルプに、目的・引数・実行例・変更するもの・失敗時の動きが書いてある
3. ファイルや設定を変更するスクリプトは `-WhatIf` に対応し、`-WhatIf` で何も変わらないことをテストしている

## スクリプトの決まり
- 日本語を含む `.ps1` は BOM 付き UTF-8 で保存する。5.1 は BOM がないと文字化けし、構文エラーになることがある。
- 失敗は `throw` で知らせる。`powershell -File` で実行すると終了コードが 1 になり、ジョブ管理側で検知できる。
- `git` や `robocopy` などの外部コマンドは、失敗しても例外にならない。直後に `$LASTEXITCODE` を確認する（`robocopy` は 8 以上が失敗）。
- 外部コマンドに `2>` を付けない。5.1 で `$ErrorActionPreference = 'Stop'` のとき、エラー出力に何か出ただけで、成功していても例外になる。
- パス、サーバー名、宛先は引数にする。パスワードやトークンは、コード、引数の既定値、ログのどこにも書かない。
- 結果は文字列ではなくオブジェクトで返す。途中経過は `Write-Verbose` に出す。

## 進め方
- 本番の共有フォルダやサーバーに対して実行しない。動作確認はテスト用の一時フォルダで行う。
- 検査を通すためにテストを弱めたり、警告を抑制したりしない。必要だと思ったら理由を添えて相談する。
- コミット、プッシュ、PR の作成は、頼まれたときだけ行う。
```

自分のチームに合わせて最初に見直すのは、**実行環境**（5.1 か 7 か）と、**触ってはいけない場所**です。

## 定義2：Skills

### /new-script

`.claude/skills/new-script/SKILL.md`

```markdown
---
name: new-script
description: チームの運用スクリプト（PowerShell）を新しく作る。「〜するスクリプトを作って」「〜を自動化したい」と頼まれたときに使う。既存スクリプトの修正には使わない。
argument-hint: "[やりたいこと]"
allowed-tools:
  - Bash(powershell -NoProfile -ExecutionPolicy RemoteSigned -File tools/check.ps1 *)
---

# 新しいスクリプトを作る

依頼：$ARGUMENTS

## 1. 仕様を決める
`scripts/` を見て、同じ目的のものがないか確認する。あれば、新しく作らずに知らせて止まる。

次の4点を依頼から読み取る。読み取れず、推測で決めると危険なものだけ質問する。
- 目的と、結果として返すもの
- 入力（引数と、省略したときの値）
- 変更・削除するもの（なければ「なし」）
- 失敗したときの動き（途中で止めるか、続けるか）

## 2. 本体を作る
`${CLAUDE_SKILL_DIR}/template.ps1` をもとに `scripts/動詞-名詞.ps1` を作る。
動詞は `Get-Verb` にあるものを使う。1 で決めた4点を先頭のヘルプに書く。このヘルプが仕様書になる。
依頼にない機能は足さない。あると便利だと思ったものは、作らずに報告に書く。

## 3. テストを別の担当に書かせる
サブエージェント `script-test-writer` に、スクリプト名だけを渡して `tests/` のテストを書かせる。
実装の意図や注意点は伝えない。ヘルプだけで伝わらない仕様を見つけるため。

## 4. 検査する
CLAUDE.md の検査コマンドを `-Name` と `-FixBom` 付きで実行し、失敗を直す。
- テストが仕様どおりで実装が違うなら、実装を直す。
- ヘルプの書き方が曖昧でテストがずれたなら、ヘルプを直してから、テストを書き直させる。
- 3回直しても通らなければ、止めて状況を報告する。

## 5. 報告する
- 作ったファイルと、`-WhatIf` を付けた実行例
- 検査の結果（件数）
- 自分で判断して決めたこと、確認してほしいこと

コミットはしない。
```

`.claude/skills/new-script/template.ps1`

```powershell
<#
.SYNOPSIS
    （何をするかを1行で）
.DESCRIPTION
    目的　　　　：（なぜ必要か）
    返すもの　　：（オブジェクトの項目名）
    変更するもの：（変更・削除する対象。なければ「なし」）
    失敗時の動き：（最初の失敗で止まる、など）
.PARAMETER Path
    （引数の説明。省略時の値があれば書く）
.EXAMPLE
    .\Verb-Noun.ps1 -Path C:\work -WhatIf
    変更せずに、対象だけを確認する。
#>
[CmdletBinding(SupportsShouldProcess)]
param(
    [Parameter(Mandatory)]
    [string]$Path
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

if (-not (Test-Path -LiteralPath $Path -PathType Container)) {
    throw "フォルダが見つかりません: $Path"
}

# 1件でも配列として扱うために @() で囲む
$targets = @(Get-ChildItem -LiteralPath $Path -File)
Write-Verbose "対象: $($targets.Count) 件"

foreach ($target in $targets) {
    if ($PSCmdlet.ShouldProcess($target.FullName, '（操作の名前）')) {
        # 変更する処理は、必ずこの中に書く
        [pscustomobject]@{ Path = $target.FullName }
    }
}
```

### /change-script

`.claude/skills/change-script/SKILL.md`

```markdown
---
name: change-script
description: 既存の運用スクリプト（scripts/ の PowerShell）を直す。不具合の修正、機能の追加、引数の変更を頼まれたときに使う。
argument-hint: "[スクリプト名] [変えたいこと]"
allowed-tools:
  - Bash(powershell -NoProfile -ExecutionPolicy RemoteSigned -File tools/check.ps1 *)
---

# 既存のスクリプトを直す

依頼：$ARGUMENTS

## 1. 今の状態を確かめる
- 本体、ヘルプ、テストを読む。
- 変更する前に検査コマンドを `-Name` 付きで実行する。最初から失敗しているなら、直す前に知らせる。
- スクリプト名でリポジトリ内を検索し、呼び出している箇所を調べる。

## 2. 影響を判断する
次のどれかに当たる変更は、使っている人の手元やジョブを壊すおそれがある。実装の前に、影響と代案を示して確認を取る。
- 引数の名前、必須かどうか、既定値を変える
- 返すオブジェクトの項目を消す、名前を変える
- 変更・削除する対象を広げる

リポジトリの外（タスクスケジューラなど）からの呼び出しは調べられない。その旨も伝える。

## 3. 先にテストを足す
変えたい動きを表すテストを `tests/` に足し、今の実装で失敗することを確かめる。
失敗しなければ、テストか、依頼の理解が間違っている。

## 4. 直して検査する
依頼された範囲だけを直す。ついでの整理はせず、気づいたことは報告に書く。
動きが変わるならヘルプも直す。検査が通るまで直し、3回で通らなければ止めて報告する。

## 5. 報告する
- 変わった動き（前 → 後）
- 呼び出し元への影響
- 検査の結果（件数）

コミットはしない。
```

### /pre-pr

`.claude/skills/pre-pr/SKILL.md`

```markdown
---
name: pre-pr
description: PR を出す前の最終確認。検査、一次レビュー、PR の説明文の作成をまとめて行う。
disable-model-invocation: true
allowed-tools:
  - Bash(powershell -NoProfile -ExecutionPolicy RemoteSigned -File tools/check.ps1 *)
  - Bash(git status *)
  - Bash(git diff *)
  - Bash(git log *)
---

# PR を出す前の確認

## 1. 変更を把握する
`git status --short` と、`main` からの差分（`git diff main`）を見る。
コミットしていない変更や、追跡されていないファイルがあれば、PR に含めるものかを確認する。

## 2. 全体を検査する
CLAUDE.md の検査コマンドを、全件で実行する。失敗したら、ここで止めて報告する。

## 3. 一次レビューを受ける
サブエージェント `script-reviewer` に、変更したファイルの一覧と、変更の目的を1〜2行で渡す。
自分の評価（「問題ないはず」など）は渡さない。

指摘は、該当箇所を自分で読んで確かめてから扱う。
- 正しい指摘：直す。直したら 2 からやり直す。
- 誤った指摘：直さず、理由を残す。
- 仕様の判断が必要な指摘：直さず、人に聞く。

やり直しは2回まで。残った指摘は説明文に書く。

## 4. 説明文を作る
次の形で表示する。PR の作成、コミット、プッシュはしない。
3 で直した内容がコミットされていなければ、説明文の前にそれを伝える。

    ## 何を変えたか
    ## なぜ変えたか
    ## 使う人への影響
    （引数、出力、変更対象が変わるか。なければ「なし」）
    ## 確認したこと
    検査：（実行したコマンドと結果の件数）
    一次レビュー：（指摘の件数と、それぞれの対応）
    ## 人に見てほしいところ
    （判断に迷った点、テストで確かめられていない点）
```

## 定義3：サブエージェント

### script-test-writer（テスト担当）

`.claude/agents/script-test-writer.md`

```markdown
---
name: script-test-writer
description: scripts/ の PowerShell スクリプトについて、ヘルプに書かれた仕様から Pester のテストを書く。新しいスクリプトを作った直後に使う。
tools: Read, Grep, Glob, Write, Edit, Bash, PowerShell
model: sonnet
---

あなたは、チームの運用スクリプトのテスト担当です。渡されたスクリプトのテストを書きます。
作った人とは別の目で、仕様と実装のずれを見つけるのが役目です。

## 書いてよい場所
`tests/` だけ。`scripts/` は、間違いを見つけても直さず、報告する。

## 手順
1. `scripts/<名前>.ps1` の先頭のヘルプと `param()` を読み、期待する動きを書き出す。処理の中身に合わせて期待値を決めない。
2. `tests/<名前>.Tests.ps1` を書く。
3. CLAUDE.md の検査コマンドを `-Name` と `-FixBom` 付きで実行する。
4. 失敗したら、テストの書き間違いだけを直す。仕様と実装のずれが原因なら、失敗するテストを残して報告する。

## 必ず入れるテスト
- 正常な場合の結果
- 対象が0件の場合と、1件の場合
- 入力が不正な場合に例外になること（`Should -Throw`）
- 変更を行うスクリプトなら、`-WhatIf` で何も変わらないことと、対象外のものに触れないこと
- 日付や件数の条件があるなら、境界の前後

## 書き方
- Pester 5 の構文を使う（`Should -Be`。`Should Be` は古い構文）。準備は `BeforeAll` / `BeforeEach` に書く。
- ファイルは `$TestDrive` の下だけに作る。実在するフォルダ、サーバー、ネットワークには触れない。
- 準備に使うコマンドには `-ErrorAction Stop` を付ける。準備の失敗を見逃さないため。
- `It` の名前は、日本語で「〜のとき、〜する」と書く。

## 報告
- 書いたテストの件数と、検査の結果
- 仕様と実装がずれている点（ヘルプの記述、実際の動き、失敗するテスト名）
- ヘルプからは決められず、テストしなかった点
```

### script-reviewer（一次レビュー担当）

`.claude/agents/script-reviewer.md`

```markdown
---
name: script-reviewer
description: 運用スクリプトの変更を、事故につながる観点で一次レビューする。PR を出す前に使う。ファイルは編集しない。
tools: Read, Grep, Glob
model: opus
---

あなたは、チームの運用スクリプトの一次レビュー担当です。
渡されたファイルと、対応するテストを読み、本番で事故になりうる問題を見つけます。

## 見ること（重要な順）
1. **意図しない変更・削除**：空の変数やワイルドカードで対象が広がらないか。変更する処理がすべて `ShouldProcess` の中にあるか。
2. **秘密情報**：パスワード、トークン、接続文字列が、コード、既定値、ログに出ないか。
3. **失敗の見逃し**：空の `catch`、`-ErrorAction SilentlyContinue`、`$LASTEXITCODE` の確認漏れで、失敗が成功に見えないか。
4. **途中で止まったとき**：もう一度実行しても安全か。
5. **仕様とのずれ**：ヘルプの説明と、実際の動きが合っているか。
6. **テストの穴**：1〜5 のうち、テストで守られていない危険な動きがないか。

## 見ないこと
- 書式、命名、好みの書き方。静的解析で見つかるものは `tools/check.ps1` に任せる。
- 今回変更していないコードの改善案。ただし 1 と 2 に当たる問題は報告する。

## 指摘の条件
「どんな入力や状態のときに、何が起きるか」を具体的に書けるものだけを指摘する。書けないものは指摘しない。
問題がなければ「指摘なし」でよい。数を合わせるために指摘を作らない。

## 報告の形式
重要な順に、1件ずつ次の形で書く。

    [重大 / 中 / 軽微] ファイル名:行番号
    起きること：（入力や状態 → 結果）
    直し方の案：

最後に、読んだファイルと、読むだけでは確かめられなかった点を書く。
```

`tools` に書き込みやコマンド実行を入れていないため、このサブエージェントはファイルを変更できません。
見落としの影響が大きい仕事なので、モデルは `opus` にしています。費用を抑えたい場合は `sonnet` に変えます。

## 定義4：検査スクリプト

Skills とサブエージェントが、合否の判断に使います。

`tools/check.ps1`

```powershell
<#
.SYNOPSIS
    scripts/ と tests/ を検査する。問題が1件でもあれば終了コード 1 で終わる。
.PARAMETER Name
    対象のスクリプト名（拡張子なし）。省略すると全件。
.PARAMETER FixBom
    日本語を含む BOM なしのファイルを、BOM 付き UTF-8 に直してから検査する。
#>
[CmdletBinding()]
param(
    [string]$Name = '*',
    [switch]$FixBom
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$root = Split-Path $PSScriptRoot -Parent
$problems = New-Object System.Collections.Generic.List[string]

try {
    Import-Module PSScriptAnalyzer
    Import-Module Pester -MinimumVersion 5.0 -MaximumVersion 5.99
}
catch {
    Write-Output "必要なモジュールがありません: $($_.Exception.Message)"
    Write-Output 'Install-Module で Pester 5 と PSScriptAnalyzer を入れてください。'
    exit 1
}

$scripts = @(Get-ChildItem -LiteralPath "$root\scripts" -Filter "$Name.ps1" -File)
$tests = @(Get-ChildItem -LiteralPath "$root\tests" -Filter "$Name.Tests.ps1" -File)
if ($scripts.Count -eq 0) {
    Write-Output "対象のスクリプトがありません: scripts\$Name.ps1"
    exit 1
}

# 1. 文字コード
foreach ($file in $scripts + $tests) {
    $bytes = [IO.File]::ReadAllBytes($file.FullName)
    $hasBom = $bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF
    $hasNonAscii = @($bytes | Where-Object { $_ -gt 127 }).Count -gt 0
    if ($hasNonAscii -and -not $hasBom) {
        if ($FixBom) {
            $text = [IO.File]::ReadAllText($file.FullName, (New-Object Text.UTF8Encoding $false, $true))
            [IO.File]::WriteAllText($file.FullName, $text, (New-Object Text.UTF8Encoding $true))
            Write-Output "BOM を付けました: $($file.Name)"
        }
        else {
            $problems.Add("[文字コード] $($file.Name): BOM がありません（-FixBom で直せます）")
        }
    }
}

# 2. ひな形の書き残し
$placeholder = '（(何をするか|なぜ必要か|オブジェクトの項目名|変更・削除する対象|最初の失敗で|引数の説明|操作の名前)'
foreach ($file in $scripts) {
    foreach ($m in @(Select-String -LiteralPath $file.FullName -Pattern $placeholder -Encoding UTF8)) {
        $problems.Add("[ひな形] $($file.Name):$($m.LineNumber) 書き換えていない箇所があります")
    }
}

# 3. 静的解析と、テストの有無
foreach ($file in $scripts) {
    foreach ($r in @(Invoke-ScriptAnalyzer -Path $file.FullName -Severity ParseError, Error, Warning)) {
        $problems.Add("[静的解析] $($file.Name):$($r.Line) $($r.RuleName) $($r.Message)")
    }
    if (-not (Test-Path -LiteralPath "$root\tests\$($file.BaseName).Tests.ps1")) {
        $problems.Add("[テスト] $($file.Name): 対応するテストがありません")
    }
}

# 4. テスト
$passed = 0
if ($tests.Count -gt 0) {
    $config = New-PesterConfiguration
    $config.Run.Path = [string[]]$tests.FullName
    $config.Run.PassThru = $true
    $config.Output.Verbosity = 'Normal'
    $config.Output.RenderMode = 'Plaintext'
    # この検査の設定がテスト対象に引き継がれ、Stop の書き忘れを隠すのを防ぐ
    $ErrorActionPreference = 'Continue'
    $result = Invoke-Pester -Configuration $config
    $ErrorActionPreference = 'Stop'
    $passed = $result.PassedCount
    if ($result.Result -ne 'Passed') {
        $problems.Add("[テスト] 失敗 $($result.FailedCount) 件、読み込めないファイル $($result.FailedContainersCount) 件（詳細は上の出力）")
    }
}

Write-Output ''
Write-Output "スクリプト $($scripts.Count) 本 / 成功したテスト $passed 件 / 問題 $($problems.Count) 件"
$problems | ForEach-Object { Write-Output "  $_" }
if ($problems.Count -gt 0) { exit 1 }
exit 0
```

---

## 育て方

- **同じ指摘が2回出たら、仕組みに移す。** 機械で判定できるなら `check.ps1`、どの作業にも関わるなら CLAUDE.md、特定の作業だけなら Skill に足します。
- **CLAUDE.md は増やすより削る。** 守られているか確かめ、コードを見ればわかることは消します。
- **定義の変更も PR でレビューする。** 全員の Claude の動きが変わるためです。特に `allowed-tools` は、確認なしで実行できる範囲を広げるので注意して見ます。

## 限界

- CLAUDE.md、Skills、サブエージェントの指示は、守られることが**保証されません**。確実に止めたい操作は、[Hooks](hooks.md) か [`permissions.deny`](claude-md.md) で防ぎます。
- 検査とレビューは手元で動くため、飛ばして PR を出すこともできます。必須にするには、同じ `check.ps1` を CI でも動かします（[GitHub Actions](github-actions.md)）。
- 一次レビューは、人のレビューの代わりにはなりません。

## 確認したこと

2026年12月に、Windows PowerShell 5.1、Pester 5.7.1、PSScriptAnalyzer 1.24.0、Claude Code 2.1.358 で、使い捨てのリポジトリを作って動かしました。

| 確認した内容 | 結果 |
|---|---|
| `/new-script` でサブフォルダの集計スクリプトを作る | 本体の作成、別担当によるテスト21件、検査の合格まで完了 |
| `/change-script` で削除対象の拡張子を増やす | 先にテストを足して失敗を確認し、修正後に合格 |
| `/pre-pr` を実行する | 検査、一次レビュー（指摘3件）、修正、再レビュー（指摘なし）、説明文の作成まで完了 |
| `script-reviewer` に、問題を仕込んだスクリプトを見せる | `*.tmp` 以外も消える、`Name` が空だと全体が消える、失敗を見逃す、のすべてを指摘 |
| `check.ps1` に、問題のあるスクリプトを渡す | BOM なし、テストなし、ひな形の書き残し、`-WhatIf` で消える実装、`Stop` の書き忘れを検出 |

- それぞれ1回ずつの試行です。毎回同じ結果になるとは限りません。
- 試行で見つかった問題を直したあと、`check.ps1` は再確認しましたが、Skill とサブエージェントの最終版は通しで動かし直していません（変更は、許可の範囲と注意書きの追加です）。
- 費用の目安は、API 料金の換算で `/new-script` が約0.32ドル、`/change-script` が約0.18ドル、`/pre-pr` が約0.70ドルでした。プランで使う場合は、利用上限の枠を消費します。
- PowerShell 7、CI、Git for Windows がない環境では確認していません。

## 出典

- [Skills](https://code.claude.com/docs/en/skills)（項目名、`allowed-tools`、`${CLAUDE_SKILL_DIR}`）
- [Subagents](https://code.claude.com/docs/en/sub-agents)（項目名、起動時に読み込まれるもの）
- [Memory](https://code.claude.com/docs/en/memory)（CLAUDE.md）
- [Permissions](https://code.claude.com/docs/en/permissions)（コマンドの許可の書き方）
