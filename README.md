# zmk-config-trackball40

自作の左右分割トラックボールキーボード（40キー＋5wayスティック×2、右手19mmボール）用の ZMK 設定です。

- マイコン：左右とも Seeed XIAO nRF52840 Plus（ZMK上のボード名は `xiao_ble`）
- 右手がセントラル（PCとつながる側）、センサー PMW3610（badjeff/zmk-pmw3610-driver を元に読み取りを直した物を src/ に入れてある）
- 基板：trackball40 v0.11

## ファームウェアの作り方
GitHub に push すると Actions が自動でビルドします。終わったら Actions → 最新の実行 → Artifacts からダウンロードします。

- `trackball40_right` … 右手用（ZMK Studio 対応）
- `trackball40_left` … 左手用
- `settings_reset` … ペアリング情報などの初期化用

## 書き込み方
1. XIAO を USB でつなぎ、リセットボタンを素早く2回押す → `XIAO-SENSE` などのドライブが出る
2. 対応する `.uf2` をドライブにコピー（左右それぞれ）
3. 左右がうまくつながらない時は、両方に `settings_reset` を書き込んでから、もう一度左右のファームを書き込む

## ピン割り当て（基板 v0.11 から読み取り）
| | 左手 | 右手 |
|---|---|---|
| ROW0-4 | D0-D4 | D0-D4 |
| COL0-5 | D5-D10 | COL0-2 = D5-D7, COL3 = D11, COL4 = D12 |
| センサー | - | SCLK D8 / SDIO D9 / CS D10 / MOTION D13 |
| スティック | ROW4 × 上COL0 下COL1 左COL2 右COL3 押COL4 | 同じ |

ダイオード方向は col2row。

## キーマップ
変更は `config/trackball40.keymap` を編集するか、右手をUSBでつないで ZMK Studio（https://zmk.studio）から変更できます（Adjustレイヤーの「Studio」キーでロック解除）。

- Adjust レイヤー：Lower（英数キー長押し）と Raise（Enter長押し）を同時に押す
- V長押し：Mouse（Y U H J=左クリック / I O K L=右クリック / P ;=中クリック）
- J か I 長押し＋ボール：スクロール（ボールを転がすだけではレイヤーは変わらない）
- 右スティック押し込み＝左クリック、左スティック押し込み＝Enter

## 組み立て後の調整
`boards/shields/trackball40/trackball40_right.overlay` で調整します。
- カーソルの向きが逆：`// swap-xy;` `// invert-x;` `// invert-y;` の `//` を外す
- カーソルの速さ：`cpi = <600>;` の数字（大きいほど速い、200〜3200）
- スクロールの速さ：`&zip_scroll_scaler 1 5` の 5（小さいほど速い）
