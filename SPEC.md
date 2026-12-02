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
Each hole has a 4.2 mm-dia copper keepout (rule area on F.Cu/B.Cu: no pour, tracks, vias), plus the footprint's own 5 mm courtyard. Nearest pad is 2.64 mm from the hole wall (H4–J1.4); nearest via is 2.21 mm (H1 stitch). Holes are schematic symbols H1–H4 (in_bom=no, not in CPL) so DRC parity stays 0.
Screw head clearance: copper pour stops at r = 2.08 mm (checked in the fill polygons).

## Layout
J2 and J3 on the top edge, J4 (wire entry facing the bottom edge) bottom-left, J1 bottom-right. Circuit in the middle. Back silkscreen: G V S per servo port, + / − and "4-7.4V" at J4, G V T R at J1.
Net classes: GND/VCC Power 0.5 mm, VSERVO ServoPower (3.0 mm, locked spine/bar tracks plus copper zones), signals 0.2 mm. VSERVO filled pour on F.Cu (L-shaped, solid pad connections) and on B.Cu (spine under J4 plus pad islands at J2/J3 V pins). GND pour on both layers, 14 vias (stitch vias next to J2.1, J3.1, J4.2, C3.2, and along the left edge). J4.2 / J2.1 / J3.1 / J1.1 / C3.2 have solid (no thermal relief) zone connections.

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

## Servo current (t36u, 1 oz / 35 µm, ~20 °C rise, IPC-2152-ish)
The 1.0 mm VSERVO traces were too thin for ~5 A continuous (2× STS3032 stall). This revision (same circuit/BOM, still 36×28 mm) carries VSERVO in a filled copper zone with solid THT pad connections, plus locked 3.0 mm spine/bar tracks (2.4 mm drops into the J2/J3 V pins). The autorouter is not used on VSERVO.

Measured minimum copper width along the path (fill + pads + tracks, 0.05 mm raster):

| Segment | F.Cu | B.Cu | Notes |
|---|---|---|---|
| J4.1 → bar / C3 (spine) | **6.60 mm** | **6.60 mm** | x = 106.5–113.1 mm, both layers |
| Bar under J2–J3 | **3.70 mm** (y = 104.5–108.2) | (GND highway, no VSERVO bar) | 19 mm long on F.Cu |
| Approach to each V pin | **2.50 mm** | J2 / J3 pad islands (~1.9 mm pad) | Limited by 2.5 mm-pitch neighbours (J2.1/J2.3, J3.1/J3.3) |

GND return (B.Cu plane, plus F.Cu remnants): J4.2 sits in a **17.2 mm** run; mid-board plane typically 15–22 mm (a 4 mm corridor also runs along the right edge of the VSERVO spine). Path J2.1 → J3.1 / plane is a **10–17 mm** highway at y ≈ 105.5–108; tightest GND is **5.00 mm** at the J2.1 pad row (between the H1 keepout and the VSERVO finger). J3.1 pad row is **7.40 mm**.

Estimated current (IPC-2152-ish / conservative, 1 oz external, ~20 °C rise — about 2.5–3 A per mm, consistent with the previous 1.0 mm ≈ 2.5–3 A note; two layers add in parallel when they share the path):

- Spine J4 → C3 / bar: 6.6 + 6.6 mm ≈ **15 A+**
- Bar to J3: 3.7 mm F.Cu ≈ **7–8 A**
- Pinch at each servo V pin: 2.5 mm F.Cu ≈ **5–6 A**; J2 also has a 2.5 mm B.Cu finger + 1.9 mm pad. J3’s B.Cu side is mainly the 1.9 mm pad island.
- GND return: 5.0 mm min at J2.1 ≈ **10 A+**; the rest of the plane is wider.

The main path comfortably exceeds 5 A. The geometry-limited 2.5 mm pinch at the A2501 V pins is about 5 A per port on F.Cu; two ports sharing ~2.5 A each is comfortable. If one port were to take the full 5 A stall, J3 is at the edge of a 20 °C rise on that last millimetre (1 oz, one layer). J4 itself is rated 17 A. Servo supply must stay <= 7.4 V. Ordering 2 oz copper would add margin at the pin pinch.

## Verification (KiCad 10.0.8 kicad-cli, 2026-12-03 JST)
ERC 0 · DRC --schematic-parity --refill-zones --severity-all: 0 violations / 0 unconnected / 0 parity ·
netlist pin-for-pin 8/8 nets PASS (verify/netlist_compare.txt) · PCB pad nets 41/41 (verify/pcb_padnets.txt) ·
edge clearance: zone fills 0.30 mm from the board edge (JLC/KiCad minimum); tracks 1.19 mm (MCU_RX), pads >= 1.65 mm; holes 2.4 mm edge-to-hole-wall; hole-to-pad 2.64 mm, hole-to-via 2.21 mm (verify/edge_clearance.txt) · exported netlist class VSERVO = ServoPower 3.0 mm.
Open items: check CPL rotation of Q1/U1/U2 (+270° correction applied by Copper: Q1/U1 → 90°, U2 → 270°) and J1/J2/J3/J4 orientation in JLC's preview; J4 footprint is JLCEDA's (pads 2.2 mm / drill 1.4 mm, pitch 5.0) — compare with the datasheet before ordering; verify 1 Mbps on hardware; confirm A2501WV-3P pin current rating if a single port may see a 5 A stall.
