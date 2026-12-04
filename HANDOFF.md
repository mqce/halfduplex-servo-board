# 引き継ぎメモ: Feetech 半二重シリアルサーボ基板（ws2）

ローカル Cursor で続きの作業をするための引き継ぎです。最終コミット時点の設計を基準にしています。

## 目的・仕様

Feetech バスサーボ（SCS0009 / STS3032 など）を ESP32 などから制御するための、Waveshare 構成の半二重アダプタです。USB 電源分岐基板（`usbc-power-split-board`）の下流に置く前提です。電源入力は本基板の J4（KF301）へつなぎます。

| 項目 | 内容 |
|---|---|
| 基板サイズ | 24 × 28 mm、2 層、1 oz 想定 |
| 実装穴 | なし（t35u で 4 隅に M2 を追加したあと、t39u で小型化のため全廃） |
| 電源入力 | J4 KF301-5.0-2P。ピン1 = VSERVO（+）、ピン2 = GND。供給は 4–7.4 V（サーボ定格に合わせる） |
| サーボ出力 | J2 / J3 とも A2501WV-3P。ピン配列 1 GND / 2 VSERVO / 3 SDATA。2 ポート並列 |
| MCU 側 | J1 2.54 mm 1×4。シルクは G V T R（GND / VCC / TX / RX） |
| 回路 | Q1 MMBT3906 による TX 反転、U1 SN74LVC1G126（バスドライバ）、U2 SN74LVC1G125（RX ゲート）。SDATA/RX/TX に 10 kΩ プルアップ、TXEN に 20 kΩ プルダウン。IC ごと 100 nF、VSERVO に 22 µF |

## 部品表（JLCPCB）

在庫確認日: 2026-12-03 06:03 JST（`verify/stock_check.json`）。

| Ref | 部品 | LCSC | 区分 | 備考 |
|---|---|---|---|---|
| U1 | SN74LVC1G126DBVR | C7834 | Extended | SMT。Economic のフィーダー費用対象 |
| U2 | SN74LVC1G125DBVR | C23654 | Extended | 同上 |
| Q1 | MMBT3906 | C7420354 | Preferred | Economic ではフィーダー費用なし |
| J1 | 2.54 mm 1×4 ピンヘッダ | C32713270 | Extended（THT） | 手ハンダ可（その場合は BOM/CPL から外す） |
| J2, J3 | A2501WV-3P | C48579978 | Extended（THT） | 同上 |
| J4 | KF301-5.0-2P | C474881 | Extended（THT） | 同上。メーカー定格 17 A / 250 V、14–22 AWG |
| R1, R2, R4, R5 | 10 kΩ 0402 | C25744 | Basic | |
| R3 | 20 kΩ 0402 | C25765 | Basic | TXEN プルダウン |
| C1, C2 | 100 nF 0402 | C1525 | Basic | |
| C3 | 22 µF 25 V 1206 | C12891 | Basic | VSERVO バルク |

Economic PCBA の SMT Extended フィーダー費用は U1 と U2 のみ（目安 各約 $3.07）。THT コネクタはフィーダー費用ではなく手付け工賃が乗るので、自分でハンダする場合は BOM/CPL から外してください。

製造データは `fab/` にあります。

- `feetech-halfduplex-ws2-JLCPCB.zip` … ガーバー
- `feetech-halfduplex-ws2-BOM-JLCPCB.csv` / `...-CPL-JLCPCB.csv`
- `feetech-halfduplex-ws2-JLCPCB-all.zip` … 上記をまとめた発注用一式

CPL の回転（Copper が +270° 補正済み）: Q1 / U1 = 90°、U2 = 270°、J1 = 90°。発注前に JLC の実装プレビューで向きを必ず確認してください。

## 設計判断と理由

- 回路は既存の ws（Waveshare トポロジ）と同一。変えたのはコネクタと基板外形だけです。
- 電源入力を JST XH から KF301 ターミナルブロックへ変更（扱いやすいネジ端子、電源分岐基板のサーボ出力と同じ系統）。
- サーボ出力を 2 系統に並列化。J2/J3 中心間隔 12.4 mm で、A2501 ハウジングを横に並べて挿せます。
- t35u で 4 隅に M2 穴を開けましたが、左側の穴とコネクタの干渉が懸念されたため、t39u で穴を全廃し 36×28 mm から 24×28 mm に縮小しました。高さ 28 mm は上下のコネクタと中央の IC 配置で決まっています。
- 教訓: M2 穴を復活させる場合、穴中心からコネクタまで少なくとも約 3.5 mm 離すこと（ネジ頭・ワッシャー干渉）。
- VSERVO は当初 1.0 mm 配線で、2 個同時ストール（約 5 A 連続）には細いと判断し、塗りつぶしゾーン＋ロックした 3.0 mm の幹線に変更しました。J4→C3 の幹線は両層で約 6.6 mm、サーボ V ピン手前のくびれは約 2.5 mm（1 oz・20 °C 上昇想定で約 5–6 A）。メイン経路は 5 A を十分超えます。1 ポートに 5 A ストールが集中すると J3 側の最終 1 mm は余裕が薄めです。必要なら 2 oz 銅でマージンを増やせます。

## 現状とチェック結果

再確認日時: 2026-12-04 11:21 JST 頃（KiCad 10.0.8 `kicad-cli`、`--schematic-parity --refill-zones --severity-all`）。基板ファイルは変更していません。

| 項目 | 結果 |
|---|---|
| ERC | 違反 0 |
| DRC | 違反 0、未接続 0、schematic parity 0 |
| ネットリスト | `verify/compare_netlist.py` で intended と一致（PASS） |

画像は `images/`（3D 表裏、基板表裏、回路図）にあります。詳細な銅幅・クリアランスは `SPEC.md` と `verify/` を見てください。

## 既知の注意点

- 実機未検証です。1 Mbps 通信、コネクタの向き、電流容量は実機で確認が必要です。
- J4 フットプリントは JLCEDA 由来（パッド 2.2 mm、ドリル 1.4 mm、ピッチ 5.0 mm）。発注前にデータシートと照合してください。
- 1 ポートに 5 A ストールが乗る場合は、A2501WV-3P のピン電流定格も確認してください。
- サーボ電源は 7.4 V 以下を守ること。
- `verify/netlist.net` の `source` 行に、設計時の絶対パス（`/workspace/...`）が残っています。生成物なので動作には影響しません。再エクスポートするとローカルパスに更新されます。
- ライブラリテーブルは `${KIPRJMOD}/libs/...` の相対指定です。JLC/EasyEDA 由来のコネクタ（A2501、KF301）は `libs/` に同梱済みなので、追加の JLC ライブラリ導入は不要です。標準フットプリント（0402、SOT-23、ピンヘッダなど）と 3D モデル（`${KICAD10_3DMODEL_DIR}`）には KiCad 10 公式ライブラリが必要です。

## 次の TODO

1. JLC の実装プレビューで Q1/U1/U2 と J1–J4 の向きを確認する。
2. J4 フットプリントをデータシートと照合する。
3. 実機で 1 Mbps 通信と電源電圧を確認する。
4. 必要なら 2 oz 銅、または実装穴の再追加（穴中心からコネクタまで ≥ 3.5 mm）。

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
