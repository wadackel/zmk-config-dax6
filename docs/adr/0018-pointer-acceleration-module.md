# ADR-0018: Take pointer acceleration from zmk-dax-modules e65825f

## Context

daxial で、ポインターモードごとにボールの速さに応じた加速を設定できるようにする（wadackel/daxial#194）。ファームウェア側は wadackel/zmk-dax-modules#17（squash-merge `e65825f`）で入った。

`config/west.yml` の `zmk-dax-modules` は `7515658` を指していた。`7515658..e65825f` には 3 つのコミットがある。

| コミット | 内容 |
|---|---|
| `1192f56`（zmk-dax-modules#18） | モードの速さを絶対値のカーブで設定する |
| `8fce7c8`（zmk-dax-modules#19） | `1192f56` の revert。持ち主がカーブをやめ、加速を採ることにした |
| `e65825f`（zmk-dax-modules#17） | ポインターモードの加速 |

`1192f56` と `8fce7c8` は打ち消し合う（`git diff 7515658 8fce7c8` は空）。差分は `e65825f` だけになる。

`e65825f` は `dax_pointer` オーナーにモードごとのキーを 4 つ足す。どれも `dax,input-processor-pointer` のプロパティを既定値に取る。

| キー / プロパティ | 範囲 | 既定値 |
|---|---|---|
| `accel_min` / `accel-min` | 1〜1000（%）。止まっているときに倍率へ掛ける係数 | 100 |
| `accel_max` / `accel-max` | 1〜1000（%）。`accel_speed` 以上で掛ける係数 | 100 |
| `accel_speed` / `accel-speed` | 0〜1000000（そのプロセッサが受け取る counts/s） | 5000 |
| `accel_curve` / `accel-curve` | キーは 0（smoothstep）か 1（直線）、プロパティは `smooth` か `linear` | 0 / `smooth` |

`accel_min` と `accel_max` がともに 100 なら加速は掛からず、倍率は以前と同じに計算される。

一次ソース: wadackel/zmk-dax-modules#17 の本文、zmk-dax-modules の `dts/bindings/input_processors/dax,input-processor-pointer.yaml`、`include/dax/pointer.h`、`proto/dax/settings/settings.proto`（いずれも `e65825f`）

## Decision

- `config/west.yml` の `zmk-dax-modules` を `e65825f5e6bc91053c765e561aa89ad18dafcd46`（main as of 2026-12-03）にする
- keymap と devicetree は変えない。`tb_pointer`、`tb_scroll`、`tb_mode_*` には `accel-*` を書かず、既定値（加速なし）のままにする。加速はモードごとに daxial で設定する

## Consequences

- 書き込んだ直後の手触りは以前と同じ。どのプロセッサにも加速が掛かっていない
- daxial でモードの `accel_min` か `accel_max` を 100 以外にして初めて加速が掛かる。ほかの設定と同じく Save までは RAM にあり、Discard で戻る
- `tb_pointer` は `tb_scroll` より前で動き、倍率はスクロールにも掛かる（以前と同じ）。一方、加速は別のモードがスクロールに変えている間は止まる。`tb_pointer` や `tb_mode_*` に加速を設定しても、Scroll レイヤーのスクロールは加速しない（`tb_mode_*` の倍率はスクロールにも掛かる）。スクロールを加速できるのはスクロールに変えているモード自身の加速だけ（既定では `tb_scroll`）
- 速さはコードの組ごとに、そのプロセッサが受け取った後の counts で測る。`tb_pointer` の倍率を変えると、同じ `accel_speed` に届くボールの速さも変わる
- native_sim テスト（`tests/`）はすべて以前と同じ出力で通る（加速を設定するテストはこの repo にない。加速そのもののテストは zmk-dax-modules の `tests/pointer/acceleration*`）

## Status

Draft (2026-12-03)

## Superseded-by

-

---

Related learnings: -
