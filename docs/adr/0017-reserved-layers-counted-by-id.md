# ADR-0017: Reserved layers for daxial, with every layer setting counted by id

## Context

daxial でレイヤーを追加・削除・並べ替え・複製できるようにする（wadackel/daxial#188）。ZMK Studio の RPC は `add_layer` / `remove_layer` / `restore_layer` / `move_layer` を持ち、Save まで RAM に置き、Discard で保存済みの順序に戻す。ただし `add_layer` が有効にできるのは `status = "reserved"` のレイヤーだけで、dax6 には 1 枚もなかった。

また、`zmk-dax-modules` の設定は次のようにレイヤーを数えていた。

| 設定 | 変更前 |
|---|---|
| combo の `layers`、ポインターモードの `layers`、ジェスチャーの `profile_layers` / `profile_require`、マウスレイヤー | keymap 順の位置 |
| エンコーダー割当のスロット | `(センサー × レイヤー数 + layer id) × 2 + 方向` |
| ビルド時の確認 | `okay` でないレイヤーがあるとビルドを止める |

位置で数える設定は、レイヤーを動かすと黙って別のレイヤーを指す。ZMK は順序の変更にイベントを出さないので、ファームウェアが直すこともできない。エンコーダーのスロットはレイヤー数が増えると 2 つ目以降のセンサーの割当がずれる。

## Decision

- `zmk-dax-modules` の設定はすべて layer id で数える。ZMK の input-listener の override もすでに id で数えている。保存済みの値は変換しない（devicetree の順のままのキーボードでは位置と id が同じ数）
- エンコーダーのスロットを `(layer id × センサー数 + センサー) × 2 + 方向` にする。センサー数はボードで決まるので、レイヤーが増えてもスロットは動かない
- レイヤー並べ替えが有効なビルドでは、予約レイヤーを許す
- dax6 は予約レイヤーを 6 枚足して合計 16 枚にする。予約レイヤーは全キー `&trans`、エンコーダーは `dax_enc_trans`（回転を下のレイヤーへ素通しする）。上限は 31（レイヤーのマスクが INT32 の 0〜INT32_MAX）だが、1 枚ごとにキー数分の binding を RAM と flash に持つので 16 にとどめる
- 全レイヤーに `display-name` を付ける。名前のないレイヤーを daxial は位置で「Layer N」と表示するので、並べ替えや削除で別のレイヤーの表示名が変わる

予約レイヤーは keymap の末尾に置く。ZMK は有効なレイヤーから順に id を振るので、途中に置くと後ろのレイヤーの id が devicetree の順とずれる。

## Consequences

- daxial の「+ New layer」が予約レイヤーを使う。追加・並べ替えをしても combo、ポインターモード、ジェスチャー、マウスレイヤー、エンコーダー割当は同じレイヤーについていく（`zmk-dax-modules` の native_sim テスト `*/layers-moved`、`encoder/reserved-layers`）
- 保存済みのエンコーダー割当は、センサー 0 のレイヤー 0 以外はスロットの意味が変わる。書き込む前に daxial のデバッグ用テキストで割当を控え、書き込んだ後に入れ直す
- ADR-0016 の「`layers` は keymap 順の位置を数える」は、この変更で layer id を数えるようになった

## Status

Draft (2026-12-02)

## Superseded-by

-

---

Related learnings: -
