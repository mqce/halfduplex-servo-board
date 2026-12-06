# 引き継ぎメモ: Feetech 半二重シリアルサーボ基板（ws2）

ローカル Cursor で続きの作業をするための引き継ぎです。最終コミット時点の設計を基準にしています。

## 目的・仕様

Feetech バスサーボ（SCS0009 / STS3032 など）を ESP32 などから制御するための、Waveshare 構成の半二重アダプタです。USB 電源分岐基板（`usbc-power-split-board`）の下流に置く前提です。電源入力は本基板の J4（KF301）へつなぎます。

| 項目 | 内容 |
|---|---|
| 基板サイズ | 38 × 25 mm、2 層、1 oz 想定。外形原点 (100, 100) |
| 実装穴 | 四隅に M2（ドリル 2.2 mm、中心は外形から 3.5 mm）。BOM / CPL には入れない |
| 電源入力 | J4 KF301-5.0-2P。ピン1 = VSERVO（+）、ピン2 = GND。シルクは表裏とも `4-7.4V`（SCS0009 の上限目安）。5 V の USB-C 分岐基板で使う。2S 満充電の 8.4 V はサーボに繋がない。レール保護は D2 SMAJ9.0A、バルクは C4 220 µF / 16 V |
| サーボ出力 | J2 / J3 とも A2505WV-3P（Molex 5267 互換、Feetech 5264 ケーブルが嵌合）。ピン配列 1 GND / 2 VSERVO / 3 SDATA。表面から見て左から S / V / G。2 ポート並列 |
| MCU 側 | J1 2.54 mm 1×4。表面・裏面とも GND / 3V3 / ESP_TX / ESP_RX。ESP_TX は J1.3 で、ESP の TX をストレートに挿す。VCC は MCU の I/O 電圧（3.3 V）専用。5 V を入れると MCU_RX が 5 V になり ESP32 を壊す |
| 信号保護 | D1 H5VSD3B（5 V、1.5 pF、双方向）を SDATA–GND に、J3 の近く |
| 電源保護 | D2 SMAJ9.0A（カソードが VSERVO）。2S の 8.4 V では導通しない。C4 は 220 µF / 16 V ポリマー（低 ESR）。C3 は 22 µF / 25 V のまま |
| 回路 | Q1 MMBT3906 による TX 反転、U1 SN74LVC1G126（バスドライバ）、U2 SN74LVC1G125（RX ゲート）。SDATA/RX/TX に 10 kΩ プルアップ、TXEN に 20 kΩ プルダウン。IC ごと 100 nF |

## 部品表（JLCPCB）

在庫確認日: 追加部品は 2026-12-05（JLC 実装在庫）。既存の抵抗・IC は 2026-12-03。

JLCPCB の見積では Extended が 7 種（U1、U2、J1、J2/J3、J4、D2、C4）で、フィーダー費用の目安は約 $21/注文です。D1 と Q1 は Preferred です。THT（J1、J2、J3、J4、C4）は手ハンダにするなら BOM/CPL から外してください。M2 穴（H1–H4）は BOM/CPL に入っていません。在庫は 2026-12-05 に 5 枚分を確認し、不足はありませんでした。

| Ref | 部品 | LCSC | 区分 | 備考 |
|---|---|---|---|---|
| U1 | SN74LVC1G126DBVR | C7834 | Extended | SMT。Economic のフィーダー費用対象 |
| U2 | SN74LVC1G125DBVR | C23654 | Extended | 同上 |
| Q1 | MMBT3906 | C7420354 | Preferred | Economic ではフィーダー費用なし |
| J1 | 2.54 mm 1×4 ピンヘッダ | C32713270 | Extended（THT） | 手ハンダ可（その場合は BOM/CPL から外す） |
| J2, J3 | A2505WV-3P | C225432 | Extended（THT） | 手ハンダ可。Molex 5267 互換。在庫確認 2026-12-05 |
| J4 | KF301-5.0-2P | C474881 | Extended（THT） | 同上。メーカー定格 17 A / 250 V、14–22 AWG |
| D1 | H5VSD3B | C20615806 | Preferred | SDATA の ESD。1.5 pF、Vrwm 5 V、双方向 |
| R1, R2, R4, R5 | 10 kΩ 0402 | C25744 | Basic | |
| R3 | 20 kΩ 0402 | C25765 | Basic | TXEN プルダウン |
| C1, C2 | 100 nF 0402 | C1525 | Basic | |
| C3 | 22 µF 25 V 1206 | C12891 | Basic | VSERVO の高周波側 |
| C4 | 220 µF 16 V ポリマー | C122241 | Extended（THT） | サーボ電源のバルク。低 ESR。手ハンダ可 |
| D2 | SMAJ9.0A | C283976 | Extended | VSERVO–GND。カソードが VSERVO |

D1 は Preferred なのでフィーダー費用はありません。THT を自分でハンダする場合は、J1、J2、J3、J4 を BOM/CPL から外してください。

製造データは `fab/` にあります。

- `feetech-halfduplex-ws2-JLCPCB.zip` … ガーバー
- `feetech-halfduplex-ws2-BOM-JLCPCB.csv` / `...-CPL-JLCPCB.csv`
- `feetech-halfduplex-ws2-JLCPCB-all.zip` … 上記をまとめた発注用一式

CPL の回転（Copper が SOT-23 に +270° 補正）: Q1 / U1 = 90°、U2 = 270°、J1 = 90°。D1 / J2 / J3 / J4 = 0°。D2 と C4 は 180°（カソードと + が J4 側を向く）。発注前に JLC の実装プレビューで向きを必ず確認してください。

## 設計判断と理由

- 信号回路は既存の ws（Waveshare トポロジ）と同じです。電源側に D2 と C4 を足し、M2 穴を四隅に戻したうえで、部品を詰め直して 38 × 25 mm にした。
- 電源入力を JST XH から KF301 ターミナルブロックへ変更（扱いやすいネジ端子、電源分岐基板のサーボ出力と同じ系統）。
- サーボ出力は A2505WV-3P（5264 ケーブルが嵌る）。J2/J3 は回転 0 のまま上辺に並べ、ケーブルは上に出る。ピン1（GND）が右側になるため、シルクは S / V / G。
- この基板を汎用側にした。5 V 専用電源でもサーボ用の 4-7.4 V でも使えるよう、SMAJ9.0A と 220 µF / 16 V を載せた。シルクは 4-7.4V。電源基板側の C1 はサーボのバルクではなく、USB/ESP 用の **47 µF / ≥16 V**（DNP・手ハンダ、推奨 C45100 = 47 µF 50 V、穴は従来どおり φ6.3 / P2.5）。
- J1 の VCC は 3.3 V 限定。裏面シルクを「3V3」にした。
- M2 穴は四隅の中心を外形から 3.5 mm 内側に置いた。サーボコネクタは上辺に横並び（中心間隔 12.4 mm、回転 0）のままなので、穴とコートヤードの 3.5 mm が幅を 38 mm にしている。高さ 25 mm はコネクタ、回路、端子台を重ねた寸法。
- VSERVO はコネクタ下の横棒が両層 2 mm で、0.3 mm のビアで表裏をつないでいる。J4 から C4 の分岐までは裏面 3 mm。2 ポートに分かれる前提で、1 本のポートにストール電流を集中させない。必要なら 2 oz 銅でマージンを増やせる。

## 現状とチェック結果

再確認日時: 2026-12-05（KiCad 10.0.8、Copper verify。ERC 0 エラー、DRC 0 エラー、未接続 0、schematic parity 0。`verify/compare_netlist.py` は PASS）。基板は 38 × 25 mm。D2 と C4 と四隅の M2 穴を含む。残る DRC 警告は、この PC の KiCad ライブラリテーブルがプロジェクト外の標準ライブラリを指していないことと、シルクの重なりで、配線の問題ではない。

| 項目 | 結果 |
|---|---|
| ERC | 違反 0 |
| DRC | 違反 0、未接続 0、schematic parity 0 |
| ネットリスト | `verify/compare_netlist.py` で intended と一致（PASS） |

画像は `images/`（3D 表裏、基板表裏、回路図）にあります。詳細な銅幅・クリアランスは `SPEC.md` と `verify/` を見てください。

## 既知の注意点

- 実機未検証です。1 Mbps 通信、コネクタの向き、電流容量は実機で確認が必要です。
- 通電前に、Feetech ケーブルの黒（GND）が J4 のピン2（GND）と導通し、SDATA とは導通しないことをテスターで確認する。EasyEDA の A2505 フットプリントはパッド1にピン1マークがある。Molex 5267 の回路1表示と一致する想定だが、実物での確認が最終確認になる。
- J1 に 5 V を入れない。VCC は 3.3 V。
- SDATA の High 維持は 10 kΩ だけなので、サーボを多数つなぐかケーブルが長いと 1 Mbps の波形が崩れる。ESD は 1.5 pF を選んである。
- J4 フットプリントは JLCEDA 由来（パッド 2.2 mm、ドリル 1.4 mm、ピッチ 5.0 mm）。発注前にデータシートと照合してください。
- A2505WV-3P のピン定格はおおよそ 3 A。負荷は J2 と J3 に分ける。1 本のポートにデイジーチェーンで 4 A 近く流さない。
- サーボへの給電はシルクどおり 4-7.4 V。SCS0009 の公称は 4.8-6.8 V、上限目安は約 7.4 V。D2 は SMAJ9.0A なので 8.4 V では導通しないが、2S 満充電をこの基板へ繋がない。SMAJ5.0A は使わない。
- J4、J2/J3 の G と V、J1 の GND、C3、C4 はサーマルリリーフ付き。パッド上のビアは 0.3 mm 以上離してマスクが残るようにしてある。
- 裏面の VSERVO ベタは表面の幹線とステッチングビアで並列になっている。行き止まりのままではない。
- `verify/netlist.net` の `source` 行に、設計時の絶対パス（`/workspace/...`）が残っています。生成物なので動作には影響しません。再エクスポートするとローカルパスに更新されます。
- ライブラリテーブルは `${KIPRJMOD}/libs/...` の相対指定です。JLC/EasyEDA 由来のコネクタ（A2501、KF301）は `libs/` に同梱済みなので、追加の JLC ライブラリ導入は不要です。標準フットプリント（0402、SOT-23、ピンヘッダなど）と 3D モデル（`${KICAD10_3DMODEL_DIR}`）には KiCad 10 公式ライブラリが必要です。

## 次の TODO

1. JLC の実装プレビューで Q1/U1/U2 と J1–J4 の向きを確認する。
2. J4 フットプリントをデータシートと照合する。
3. 実機で 1 Mbps 通信と電源電圧を確認する。
4. 必要なら 2 oz 銅。実装穴は四隅に戻してある。

## ローカルでのチェック方法

KiCad 10 の `kicad-cli` を PATH に入れ、リポジトリ根で実行します。

```bash
kicad-cli sch erc --format json -o verify/erc.json feetech-halfduplex-ws2.kicad_sch
kicad-cli pcb drc --format json --schematic-parity --refill-zones --severity-all \
  -o verify/drc.json feetech-halfduplex-ws2.kicad_pcb
kicad-cli sch export netlist --format kicadsexpr -o verify/netlist.net feetech-halfduplex-ws2.kicad_sch
python3 verify/compare_netlist.py verify/netlist.net
```

`--refill-zones` だけでは基板ファイルは上書きされません。ゾーンを書き戻すときだけ `--save-board` を付けてください。

## リポジトリに含むもの / 含まないもの

含む: KiCad ソース（`.kicad_pro/.kicad_sch/.kicad_pcb` など）、`libs/`（シンボル・フットプリント・3D）、`fab/`、`images/`、`intended_netlist.json`、`verify/`、`SPEC.md`、本メモ、README。

含まない: `.copper/` スナップショット、`copper-out/`、`log.jsonl`、`*.lck`、`*.kicad_prl`。履歴上に古い `log.jsonl` が残っている場合がありますが、最新ツリーからは外してあります。
