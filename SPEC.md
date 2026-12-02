# Feetech SCS/STS half-duplex adapter — ws2 (Waveshare topology, 2 servo ports, screw terminal, 4x M2)

Variant of ../feetech-halfduplex-ws (commit 0202cc6, unchanged). Requested 2026-12-03 (t35u):
"j4をよくあるターミナルブロックに変えて、出力を2系統にしたバージョンを作って。あとm2の穴を4隅に。"
Circuit is identical to ws (Q1 MMBT3906 TX inverter; U1 SN74LVC1G126 bus driver; U2 SN74LVC1G125 RX gate; 10k pull-ups on SDATA/RX/TX; 20k TXEN pull-down; 100 nF per IC; 22 uF bulk on VSERVO). Same LCSC numbers for all of these.

## Changes vs ws
| Item | ws | ws2 |
|---|---|---|
| J4 power in | JST XH B2B-XH-A (C158012) | **KF301-5.0-2P** screw terminal (C474881), pitch 5.0 mm, 1x2, THT, 17 A / 250 V (maker rating), wire 14–22 AWG (1.5 mm2), M2.5 screw. Pin 1 = VSERVO (+, left), pin 2 = GND. |
| Servo outputs | J2 only | **J2 and J3**, both A2501WV-3P (C48579978), 1 GND / 2 VSERVO / 3 SDATA, in parallel |
| Mounting | none | **H1–H4: M2 holes, 2.2 mm NPTH**, 3.5 mm in from each edge (see below) |
| Board | 22 x 18 mm | **36 x 28 mm** |

## Mounting holes (board origin = top-left corner, x right, y down)
H1 (3.5, 3.5) · H2 (32.5, 3.5) · H3 (3.5, 24.5) · H4 (32.5, 24.5) mm; drill 2.2 mm NPTH (NPTH.drl), KiCad footprint MountingHole_2.2mm_M2.
Each hole has a 4.2 mm-dia copper keepout (rule area on F.Cu/B.Cu: no pour, tracks, vias), plus the footprint's own 5 mm courtyard. Nearest pad/track is >= 2.6 mm from the hole wall. Holes are schematic symbols H1–H4 (in_bom=no, not in CPL) so DRC parity stays 0.
Screw head clearance: copper pour stops at r = 2.08 mm (checked in the fill polygons).

## Layout
J2 and J3 on the top edge, J4 (wire entry facing the bottom edge) bottom-left, J1 bottom-right. Circuit in the middle. Back silkscreen: G V S per servo port, + / − and "4-7.4V" at J4, G V T R at J1.
Net classes: GND/VCC Power 0.5 mm, VSERVO ServoPower (all VSERVO tracks 1.0 mm, B.Cu), signals 0.2 mm. GND pour on both layers, 7 vias.

## Parts (JLC stock checked directly 2026-12-03 06:03 JST, verify/stock_check.json)
| Ref | Part | LCSC | JLC class | JLC stock |
|---|---|---|---|---|
| U1 | SN74LVC1G126DBVR | C7834 | Extended | 56,112 |
| U2 | SN74LVC1G125DBVR | C23654 | Extended | 95,580 |
| Q1 | MMBT3906 | C7420354 | Preferred (Extended, no feeder fee on Economic) | 479,477 |
| J1 | 1x4 2.54 header | C32713270 | Extended (THT) | 96,780 |
| J2, J3 | A2501WV-3P | C48579978 | Extended (THT) | 3,516 |
| J4 | KF301-5.0-2P | C474881 | Extended (THT) | 39,669 |
| R1,R2,R4,R5 | 10k 0402 | C25744 | Basic | 27.3 M |
| R3 | 20k 0402 | C25765 | Basic | 2.95 M |
| C1,C2 | 100nF 0402 | C1525 | Basic | 36.1 M |
| C3 | 22uF 25V 1206 | C12891 | Basic | 3.34 M |
Feeder fee on Economic PCBA: only U1 and U2 are SMT Extended (about $3.07 each). THT connectors (J1, J2, J3, J4) carry no feeder fee but a hand-soldering labour fee (about $3.58/order + per-joint); they can be soldered by hand instead (then drop them from BOM/CPL).
Alternative terminal blocks with stock (not used): C474952 KF128-5.08-2P-AA (5.08 mm, 24 A, 30,508), C5371917 DG301-5.0-02P-12-00A(H) (6,056).

## Servo current note
J4 terminal is rated 17 A, but the VSERVO copper is 1.0 mm on 1 oz (about 2.5–3 A at ~20 °C rise); GND is a pour. For stalled STS3032 x 2 order 2 oz copper, or tin the VSERVO track. Servo supply must stay <= 7.4 V.

## Verification (KiCad 10.0.8 kicad-cli, 2026-12-03 JST)
ERC 0 · DRC --schematic-parity --refill-zones --severity-all: 0 violations / 0 unconnected / 0 parity ·
netlist pin-for-pin 8/8 nets PASS (verify/netlist_compare.txt) · PCB pad nets 41/41 (verify/pcb_padnets.txt) ·
edge clearance: min copper-to-edge 1.19 mm (track), pads >= 1.65 mm; holes 2.4 mm edge-to-hole-wall; hole-to-pad >= 2.64 mm (verify/edge_clearance.txt) · exported netlist class VSERVO = ServoPower.
Open items: check CPL rotation of Q1/U1/U2 (+270° correction applied by Copper) and J1/J2/J3/J4 orientation in JLC's preview; J4 footprint is JLCEDA's (pads 2.2 mm / drill 1.4 mm, pitch 5.0) — compare with the datasheet before ordering; verify 1 Mbps on hardware.
