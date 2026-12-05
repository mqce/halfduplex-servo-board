# Feetech 半二重シリアルサーボ基板（ws2）

Feetech SCS/STS バスサーボ（SCS0009 / STS3215 など、5264 系ケーブル）用の、Waveshare 構成の半二重アダプタです。基板サイズは 38 × 25 mm で、四隅に M2 のネジ穴があります。サーボ出力は Molex 5267 互換の A2505WV-3P が 2 ポート（ピン 1 = GND、2 = VSERVO、3 = SDATA）、電源入力は KF301 ターミナルブロックです。5 V の USB-C 分岐基板でも使えます。電源シルクは表裏とも `4-7.4V` で、SCS0009 の上限目安（約 7.4 V）を超える 2S 満充電（8.4 V）を繋がないための表示です。基板の SMAJ9.0A は 8.4 V では導通しません。サーボ電源には SMAJ9.0A（D2）と 220 µF / 16 V の低 ESR バルク（C4）を載せ、SDATA には低容量 ESD（D1）があります。J1 の VCC は MCU の I/O 電圧（3.3 V）専用です。5 V を入れると MCU_RX が 5 V になります。表面シルクの ESP_TX / ESP_RX は、ESP の TX / RX をそのまま挿すピンです。

続きの作業や設計の経緯、部品表、チェック結果、注意点は [HANDOFF.md](HANDOFF.md) を見てください。回路とレイアウトの詳細は [SPEC.md](SPEC.md) にあります。

KiCad 10 で `feetech-halfduplex-ws2.kicad_pro` を開いてください。JLC コネクタのライブラリは `libs/` に同梱しています。発注用一式は `fab/feetech-halfduplex-ws2-JLCPCB-all.zip` です。
