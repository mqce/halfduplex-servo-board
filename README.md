# Feetech 半二重シリアルサーボ基板（ws2）

![基板表面](images/ws2_3d_top.png)

Feetech SCS/STS バスサーボ（SCS0009 / STS3215 など）を ESP32 などから制御する、半二重アダプタです。
電源は J4（ターミナルブロック）へつなぎます。給電は 4-7.4 V で、2S 満充電の 8.4 V は繋ぎません。

KiCad 10 で `feetech-halfduplex-ws2.kicad_pro` を開きます。JLC / EasyEDA 由来の部品ライブラリは `libs/` に同梱しています。標準フットプリント（0402、SOT-23、ピンヘッダ、M2 穴など）と 3D モデルには KiCad 10 公式ライブラリが必要です。

## 仕様

| 項目 | 内容 |
|---|---|
| 基板 | 38 × 25 mm、2 層 |
| 実装穴 | 四隅に M2（ドリル 2.2 mm、外形から 3.5 mm 内側） |
| 電源入力 | J4 KF301-5.0-2P |
| サーボ出力 | J2 / J3 とも A2505WV-3P（Molex 5267 互換、5264 ケーブルが嵌合）。 |
| MCU 側 | GND / 3V3 / ESP_TX / ESP_RX。ESP の TX は ESP_TXへストレートに挿す。VCC は 3.3 V 専用 |
| 信号保護 | D1 H5VSD3B（5 V、1.5 pF、双方向） |
| 電源保護 | D2 SMAJ9.0A（カソードが VSERVO）。C4 は 220 µF / 16 V ポリマー、正極が J4 側。C3 は 22 µF / 25 V |
| 回路 | Q1 SS8550 で TX を反転。U1 SN74LVC1G126 がバスを駆動し、U2 SN74LVC1G125 が RX をゲートする。SDATA / RX / TX は 10 kΩ プルアップ、TXEN は 20 kΩ プルダウン。IC ごとに 100 nF |


製造データは `fab/` にあります。

- `feetech-halfduplex-ws2-JLCPCB.zip` … ガーバー
- `feetech-halfduplex-ws2-BOM-JLCPCB.csv` / `feetech-halfduplex-ws2-CPL-JLCPCB.csv`
- `feetech-halfduplex-ws2-JLCPCB-all.zip` … 発注用一式


## 確認

KiCad 10 の `kicad-cli` を PATH に入れ、リポジトリ根で実行します。

```bash
kicad-cli sch erc --format json -o verify/erc.json feetech-halfduplex-ws2.kicad_sch
kicad-cli pcb drc --format json --schematic-parity --refill-zones --severity-all \
  -o verify/drc.json feetech-halfduplex-ws2.kicad_pcb
kicad-cli sch export netlist --format kicadsexpr -o verify/netlist.net feetech-halfduplex-ws2.kicad_sch
python3 verify/compare_netlist.py verify/netlist.net
```

## 注意点

- 通電前に、Feetech ケーブルの黒（GND）が J4 のピン2 と導通し、SDATA とは導通しないことをテスターで確認する。
- J1 に 5 V を入れない。VCC は 3.3 V。5 V を入れると MCU_RX が 5 V になる。
- SDATA の High 維持は 10 kΩ だけなので、サーボが多い場合やケーブルが長い場合は 1 Mbps の波形が崩れる。
- J4 フットプリントは JLCEDA 由来（パッド 2.2 mm、ドリル 1.4 mm、ピッチ 5.0 mm）。発注前にデータシートと照合する。
- サーボへの給電は 4-7.4 V。SCS0009 の公称は 4.8-6.8 V、上限目安は約 7.4 V。
- 発注前に、Q1 / U1 / U2 と J1–J4 の向き、実物の 5264 ケーブルのハウジング向きを確認する。

