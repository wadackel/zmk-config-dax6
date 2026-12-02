# ADR-0018: Pointer speed as curves in absolute units, with the sensor resolution picked by the firmware

## Context

トラックボールの速さは、センサーの解像度（`dax_trackball` の `cpi`、既定は `res-cpi = <1400>`）× 有効なモードすべての倍率（`dax,input-processor-pointer` の `scale-multiplier` / `scale-divisor`）の積だった。Precision を ×1/3、別のモードを ×1/10 にすると ×1/30 になり、×1/3 が何 CPI なのかは別の場所の解像度で変わる。スクロールの速さは `tb_scroll` の 1/64 だった。ファームウェアに加速は無い。

wadackel/daxial#193 で、モードの速さを絶対値のカーブ（ボールの速さ → CPI、またはスクロールのステップ/インチ）で決めることにした。その実装が `zmk-dax-modules` の wadackel/zmk-dax-modules#18（`1192f562`）で、倍率の設定と `dax_trackball` を消し、チェーンの最後に置く `dax,input-processor-speed` を足した。このリポジトリはその版ではビルドできないので、設定を合わせる（#193 の Part 2）。

- 一次ソース: wadackel/daxial#193、wadackel/zmk-dax-modules#18 の本文（"What the configs need (Part 2)"）、`zmk-dax-modules` の `dts/bindings/input_processors/dax,input-processor-speed.yaml`
- PAW3222 のドライバーは `res_cpi / 38` を切り捨ててレジスタに書く（`zmk-driver-paw3222/src/paw3222.c` の `paw32xx_set_resolution`）。`res-cpi = <1400>` は実際には 36 × 38 = 1368 CPI だった

## Decision

`zmk-dax-modules` を `1192f562` に上げ、速さを `tb_speed`（`dax,input-processor-speed`）のカーブで決める。既定値は今の手触りに合わせて平らにする。

| 項目 | 変更前 | 変更後 |
|---|---|---|
| ポインターの速さ | センサーの解像度（設定 `dax_trackball/cpi`、既定 `res-cpi` の 1400 = 実 1368） | 基準のポインターのカーブ `pointer-curve = <0 1400>`（設定 `base_pointer_curve`） |
| スクロールの速さ | `tb_scroll` の `scale-divisor = <64>` | 基準のスクロールのカーブ `scroll-curve = <0 219>`（21.9 ステップ/インチ = 1400 / 64、設定 `base_scroll_curve`） |
| センサーの解像度 | 設定 | ファームウェアがポインターのカーブの最高点から選ぶ（既定値では 1406 CPI）。`&tb_speed { sensor = <&trackball>; }` |
| モードの速さ | 倍率（掛け合わさる） | モードごとのカーブ（無ければ変えない）。勝ったモードのものだけが効く |
| チェーンの最後 | `tb_mode_5`（Android は WHEEL の反転） | `tb_speed`（Android では WHEEL の反転の前。binding は「すべてのチェーンの最後、すべての `dax,input-processor-pointer` の後」と書くが、反転は符号を変えるだけで前後の出力は同じなので、daxs と同じく反転の前に置いた） |
| ジェスチャーの大きさ | センサーの数で `stroke-size = <300>` | 同じ値を `stroke-cpi = <1400>` で数え、センサーの解像度に換算する |
| `CONFIG_ZMK_TRACKBALL_SETTINGS`、`track-remainders` | あり | 削除（モジュールから消えた） |

既定値の 1400 と 219 は #193 の「今日の値で平ら」に従い、名目の 1400 を使った。実際に動いていた 1368（と 1368 / 64 = 21.4）に合わせる案もあったが、#193 と zmk-dax-modules#18 は 1400 と 219 を指定しており、ポインターとスクロールの比（1/64）も保てるので採らなかった。

## Consequences

- 既定値のポインターは 1406 CPI で読んで 1400 に縮めるので、以前の 1368 より 2.3% 速い。スクロールは 2.5% 速い（21.4 → 21.9 ステップ/インチ）。ジェスチャーのストロークはボール上で 2.4% 短い（300 / 1368 インチ → 301 / 1406 インチ）
- ADR-0012 の「`tb_scroll`（`y-invert`、1/64）で向き・倍率を実行時に変えられる」と「PAW3222 の CPI 設定をモジュールに持たせる」を覆した。向きの実行時設定はそのまま残る
- 保存済みの倍率と CPI は引き継がない。新しいファームウェアでは、すべてのカーブが既定値から始まる
- native_sim のテストは `1192f562` で全部通る。`trackball-scroll` 系は縦の入力を 128 から 130 にした（1/64.2 では 128 が 1.99 ノッチになり、`-fixed` の 2 と分かれる）。モードの倍率を使っていた `trackball-mode-android` と `gestures-mode` は、モジュールのテスト用の書き込み（`CONFIG_ZMK_DAX_POINTER_TEST_CURVES`）でモードにカーブを与える形にした
- `dax6_R` のビルド（`xiao_ble//zmk`）: FLASH 336296 B、RAM 125880 B

## Status

Draft (2026-12-03)

## Superseded-by

-

## Follow-ups (任意)

- dax6 の実機で確かめる: 書き込み直後の手触り、センサーが 1406 CPI になること、daxial の Trackball 画面に平らな基準のカーブ（1400 と 21.9）が出ること

---

Related learnings: -
