# ADR-0016: Scroll layer as a runtime setting of the Scroll processor

## Context

トラックボールがスクロールになるレイヤーは、`trackball_listener` の `scroll_override`（`layers = <6>`）で決まっていた。ZMK の input-listener の override の `layers` はビルド時の値で、実行時には変えられない。

daxial の Trackball 画面には Scroll プロセッサ（`tb_scroll`）の Layers があるが、`tb_scroll` は `scroll_override` の中でしか走らないため、そこで別のレイヤーを選んでもスクロールにはならなかった（狭めることしかできない）。X/Y を WHEEL に変える `zip_xy_to_scroll_mapper` も同じ override に固定されていた。

`dax,input-processor-pointer` は `xy-to-scroll` と `active-layers`（keymap 順の位置のビットマスク）を持ち、どちらも `dax_pointer` の実行時設定（`xy_to_scroll`、`layers`）になっている。

## Decision

スクロールへの変換を `tb_scroll` 自身に持たせ、base chain に置く。

| 項目 | 変更前 | 変更後 |
|---|---|---|
| `tb_scroll` の入力 | `INPUT_REL_HWHEEL` / `INPUT_REL_WHEEL` | `INPUT_REL_X` / `INPUT_REL_Y` |
| X/Y → WHEEL の変換 | `zip_xy_to_scroll_mapper` | `tb_scroll` の `xy-to-scroll` |
| スクロールのレイヤー | `scroll_override` の `layers = <6>` | `tb_scroll` の `active-layers = <(1 << 6)>` |
| base chain | `<&tb_pointer>, <&dax_gestures>` | `<&tb_pointer>, <&tb_scroll>, <&dax_gestures>` |
| `android_override` | `process-next` 付き、WHEEL の反転だけ | `process-next` なし、base chain と同じ処理に反転を挟む |

override は base chain より先に走る（`input_listener.c` の `filter_with_input_config`）。`process-next` の override で反転すると `tb_scroll` が WHEEL を作る前になるため、Android の override はチェーン全体を持つ。

代替案として、スクロールのレイヤーごとに override を並べる、`zmk-dax-modules` に専用の listener を足す、も考えたが、前者は実行時に変えられず、後者は既存のプロセッサで足りるので採らなかった。

## Consequences

- daxial の Trackball 画面で Scroll の Layers を選ぶと、そのレイヤーでスクロールになる。Layers を空にすると全レイヤーでスクロールになる（設定の意味どおり）
- 出力は変更前と同じ。`tests/trackball-scroll` の期待値は変えずに通り、`tests/trackball-scroll-android` で Android の縦反転を確かめた
- `dax_pointer` のスロット 1（Scroll）の既定値が変わる（`xy_to_scroll` が true、`layers` が `1 << 6`）。キーボードに保存済みの値があれば、それが優先される
- daxs に同じ変更を入れて実機で確かめた（2026-12-01）。書き込み後の Scroll は `xy_to_scroll` が true、`layers` が `64`。Scroll レイヤーを押している間だけスクロールになり、`layers` を Mouse レイヤーに替えると Mouse レイヤーでスクロールし、Scroll レイヤーではカーソルが動いた
- `layers` は keymap 順の位置を数えるので、ZMK Studio でレイヤーを並べ替えると、スクロールするレイヤーも位置で付いていく（レイヤー ID ではない）。ADR-0017 で layer id を数えるように変わった

## Status

Draft (2026-11-30)

## Superseded-by

-

## Follow-ups (任意)

- dax6 の実機で確かめる
- Android のプロファイルで縦スクロールが逆になることを実機で確かめる（今はシミュレーターのテストだけ）

---

Related learnings: -
