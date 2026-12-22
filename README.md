# TallySeam | 重なる期間の件数照合

[配布ZIPをダウンロード](./TallySeam-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


二枚の出荷作業票を足すと **92件**。でも、どちらにも6月3日の出荷が入っています。3日分が12〜18件なら、5日間で出荷したのは **74〜80件** です。TallySeamは、重なり方が複雑でも、手元の集計票だけから「何件とまで言えるか」を調べるツールです。

**30秒で試す**：ZIPをすべて展開し、フォルダー内の `index.html` をデスクトップブラウザーで開きます。インストール・ログイン・通信は不要です。アプリ画面は日本語です。

1. 最初のサンプルで「74 〜 80 件」と表示されます。日別例の各列は、その合計が実現する一つの配分です。
2. サンプル欄で「再確認後」を選びます。3日の件数を15と確定できたので、合計は **77件**（48＋44−15）になります。
3. 「件数を調べる期間」を6月3日だけに変え、「この条件で照合する」を押すと **15件**。入力を編集した後は、再照合するまで古い結果を保存できません。

### 自分の資料で使う

最初に「資料を収める全期間」を設定します。その後、ヘッダーを付けずに下の5列を貼り付け、全期間内から調べたい期間を指定します。サンプルを切り替えると、編集中の全入力が置き換わります。

| 資料名（重複不可） | 開始日 | 終了日 | 下限 | 上限 |
|---|---|---|---:|---:|
| 前半の作業票 | 2026-06-01 | 2026-06-03 | 48 | 48 |
| 後半の作業票 | 2026-06-03 | 2026-06-05 | 44 | 44 |
| 3日の手控え | 2026-06-03 | 2026-06-03 | 12 | 18 |

- 区切りはカンマ、または表計算からコピーしたタブ。両端の日を含みます。確定値は上下限に同じ数を入力。下限しか分からないときは最後の欄を空にし、カンマやタブは残します。
- 全期間は1〜366日。0〜500資料。入力する件数はそれぞれ0〜1,000万の整数。負の件数は扱いません。空行は無視し、セル内の改行は非対応です。
- 「確定」「取り得る範囲」「上限未確定」「同時に成立しない条件」を区別します。上限が定まらない場合は、件数を増やせる日を示します。矛盾の場合は同時に成立しない条件を1組示し、どれが誤記かは決めません。
- JSONは入力した資料名と条件、照合結果を含む記録、CSVは日別の成立例です。CSVの各数値は観測した実績ではありません。現在の入力を自動保存・復元する機能はありません。ブラウザーを閉じる前に、必要な記録を保存してください。

### どんな集計に使える？

同じ拠点・同じ定義・同じ日付基準で数え、日別の件数を足せることが前提です。出荷件数、同じ工程の処理件数などが対象です。日をまたぐユニーク来店者、在庫残高、平均、比率、累計値を各期間の件数として投入しないでください。ツールは異なる帳票間の定義のずれを検出できません。個別IDの照合や需要予測も行いません。

### CLI / テスト

Node.jsで同じエンジンをターミナルから使えます。以下は展開したフォルダー内で実行します。日付を2つだけ指定すると全期間が照合対象、さらに2つ指定すると照合対象の開始日・終了日になります。

```sh
node cli.js examples/handoff.csv 2026-06-01 2026-06-05
node cli.js examples/handoff.csv 2026-06-01 2026-06-05 2026-06-03 2026-06-03
npm test
python3 tests/oracle.py
```

CLIは正常な解で終了コード0、矛盾で1（証拠付きJSONを標準出力）、不正入力・使用法の誤りで2（標準エラー）。サンプルはすべて架空です。比較と使い分け（配布ZIP内: `docs/comparison.md`） · 仕組み・検証結果と限界（配布ZIP内: `docs/verification.md`） · [MITライセンス](LICENSE)

---

## English

**What it answers:** Given totals from partially overlapping date ranges, what is the lowest and highest possible count for a chosen interval? For example, two shipping reports count 48 shipments on June 1–3 and 44 on June 3–5. With 12–18 on the shared day, the five-day total is **74–80**, not 92. Confirm 15 on June 3 and the total becomes exactly **77**.

**Start:** Extract the whole ZIP, keep the files together and open `index.html` in a desktop browser. The interface is Japanese. The initial result is the worked example. The sample picker replaces all fields, including any edits. The app requires neither a server nor an account. It uses no external assets, does not auto-save and exports only on request.

**Your data:** Set the full horizon, paste one row per record, then choose a target subinterval and recalculate. Records are UTF-8 headerless CSV or tab-separated text: `label,start_date,end_date,lower,upper`. Use ISO dates; both ends are inclusive. Labels must be unique. Use equal bounds for exact totals and an empty final field for an unknown upper bound. Keep the trailing separator. Omit thousands separators. Up to 366 days, 500 records and 10,000,000 per input bound. Blank lines are ignored. Multiline cells are not supported.

**Reading the answer:** A feasible result is exact, bounded or unbounded above. Each finite endpoint comes with a feasible daily allocation; these are examples, not observed daily values. The JSON export includes input labels and bounds, the result, and a reasoning trail. The CSV includes dated daily allocations. Contradictions produce a named set of mutually incompatible conditions, not an accusation that a particular record is wrong.

**Scope:** A measurement must be additive across days and use the same population, date boundary, unit and definition in every report. Do not enter unique-person counts, account balances, averages or percentages. Records with mixed definitions may yield a plausible-looking but meaningless result.

**Developer entry points:** The CLI and test commands above use the same engine as the page. Node has no runtime package dependencies; the independent enumeration requires Python 3.10+. CLI exit codes are 0 for feasible, 1 for inconsistent, 2 for invalid input or usage. See comparison（配布ZIP内: `docs/comparison.md`）, verification（配布ZIP内: `docs/verification.md`） and [license](LICENSE).
