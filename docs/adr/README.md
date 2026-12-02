# Architecture Decision Records (ADR)

`dax6` のファームウェア / ビルド環境 / tooling に関するアーキテクチャ意思決定を軽量ADRとして記録するディレクトリ。

## 位置づけ

- **ADR**: なぜその決定に至ったか（判断根拠・代替案・トレードオフ）
- **`AGENTS.md`**: 現在の確定仕様・挙動・手順（"what/how"）
- **`docs/encoder-tuning-learnings.md`** 等: 試行錯誤の過程・学びの記録

ADRは決定の凍結ポイントを残し、AGENTS.md はその決定を反映した最新仕様を保持する。役割分担は [ADR-0001](./0001-adopt-adrs.md) を参照。

## 起票ルール

起票が必要な条件、更新運用は `AGENTS.md` の「ADR運用ルール」節を参照。

## テンプレート

新規ADRは [`_template.md`](./_template.md) をコピーして作成する。ファイル名は `NNNN-<slug>.md`（4桁連番 + 英小文字ハイフン）。

## Index

| # | タイトル | Status | 日付 |
|---|---|---|---|
| [0001](./0001-adopt-adrs.md) | Adopt ADRs for architectural decisions | Draft | 2026-07-11 |
| [0002](./0002-migrate-trackball-driver-to-paw3222.md) | Migrate trackball driver from PMW3610 to PAW3222 | Draft | 2026-06-18 |
| [0003](./0003-pin-west-yml-revisions-to-shas.md) | Pin west.yml module revisions to commit SHAs | Draft | 2026-02-17 |
| [0004](./0004-encoder-parameter-selection.md) | Encoder parameter selection (tap-ms / triggers-per-rotation / SCRL_VAL) | Draft | 2026-01-31 |
| [0005](./0005-macgesture-cursor-leak-workaround.md) | MacGesture cursor leak workaround via zip_xy_scaler | Superseded | 2026-06-20 |
| [0006](./0006-hold-tap-use-standard-mt.md) | Use standard &mt for hold-tap (supersedes Karabiner-style kht) | Draft | 2026-02-28 |
| [0007](./0007-migrate-build-env-to-nix.md) | Migrate build environment from Docker to Nix | Draft | 2026-01-25 |
| [0008](./0008-in-house-keymap-editor.md) | In-house keymap editor (structural limitations of ZMK Studio) | Superseded | 2026-06-25 |
| [0009](./0009-migrate-from-dax3.md) | Inherit firmware assets from dax3 to bootstrap dax6 | Draft | 2026-07-20 |
| [0010](./0010-ble-profile-driven-os-overlay-layer.md) | BLE profile driven OS overlay layer (Android) | Draft | 2026-08-21 |
| [0011](./0011-dya-studio-support.md) | DYA Studio support via cormoran ZMK fork and runtime sensor rotate | Draft | 2026-10-11 |
| [0012](./0012-migrate-to-zmk-main.md) | Migrate to ZMK main and adopt runtime settings modules | Draft（combo の部分は 0015、倍率と CPI の部分は 0018 で Superseded） | 2026-10-11 |
| [0013](./0013-retire-tools-tester.md) | Retire tools/tester in favor of daxial | Draft | 2026-10-11 |
| [0014](./0014-own-gesture-module.md) | Replace zmk-mouse-gesture with a layer-selected gesture processor | Draft | 2026-10-11 |
| [0015](./0015-dax-runtime-combo.md) | Runtime-editable combos matched by ZMK's combo code | Draft | 2026-10-17 |
| [0016](./0016-scroll-layer-as-a-runtime-setting.md) | Scroll layer as a runtime setting of the Scroll processor | Draft | 2026-11-30 |
| [0017](./0017-reserved-layers-counted-by-id.md) | Reserved layers for daxial, with every layer setting counted by id | Draft | 2026-12-02 |
| [0018](./0018-pointer-speed-as-curves.md) | Pointer speed as curves in absolute units, with the sensor resolution picked by the firmware | Draft | 2026-12-03 |
