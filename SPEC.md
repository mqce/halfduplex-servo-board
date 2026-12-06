# Feetech SCS/STS half-duplex adapter — ws2 (Waveshare topology, 2 servo ports, screw terminal)

## 2026-12-05 revision (review vs Waveshare Bus Servo Driver HAT A)

Board is **38 × 25 mm** (outline origin 100, 100). This board is the general-purpose adapter: 5 V from `usbc-power-split-board`, or a servo supply in the 4-7.4 V range printed on the board. Do not feed a full 2S charge (8.4 V) into the servos. The servo-rail bulk and the 9 V TVS live here. The power board stays a dedicated 5 V feed (PTC + SMAJ5.0A); its C1 is a small USB/ESP capacitor (**47 µF / ≥16 V**, DNP, recommended LCSC C45100 = 47 µF 50 V), not a second 470 µF stacked with C4.

| Change | Detail |
|---|---|
| J2, J3 | A2501WV-3P (JST XH, does not mate with Feetech 5264 cables) → **A2505WV-3P** (C225432, Molex 5267 / 22-03-5035 family). Pin 1 = GND, 2 = VSERVO, 3 = SDATA, matching the Feetech SCS0009 and STS3215 specs (5264-3P, 1 GND / 2 Vcc / 3 Signal). EasyEDA pad 1 is the +X end, which has the fab pin-1 mark. Front view, left to right, is S / V / G. |
| D1 | H5VSD3B (C20615806), bidirectional ESD, Vrwm 5 V, **1.5 pF**, SOD-323, SDATA to GND, next to J3. The power board does not protect this wire. |
| D2 | SMAJ9.0A (C283976), cathode on VSERVO. Vrwm 9 V, so a 2S pack at 8.4 V does not conduct it. SMAJ5.0A would. |
| C4 | AISHI SPZ1CM221E08O00RAXXX (C122241), 220 µF 16 V polymer, ESR 20 mΩ, radial 6.3 × 8 mm, pitch 2.5 mm. Positive (pad 1) faces J4. |
| C3 | Already 22 µF 25 V (C12891). No part change. |
| H1–H4 | NPTH M2, drill 2.2 mm, centres inset 3.5 mm from the outline. Excluded from BOM and CPL. |
| J1 | Front silk, under the header: GND, 3V3, ESP_TX, ESP_RX. ESP_TX is J1.3: connect the ESP's TX there (straight into U1.A). Back silk matches. VCC is the MCU I/O rail (3.3 V). 5 V on this pin pulls MCU_RX up to 5 V. |
| J4 silk | `4-7.4V` on both sides. Pin 1 is +. SCS0009's practical maximum is about 7.4 V, so the legend does not invite a full 2S charge (8.4 V). D2 still stands off 8.4 V. |
| Pads | J4, J2/J3 pins 1 and 2, J1 pin 1, C3 and C4 use thermal relief (0.7 mm spokes). SMD signal pads stay solid. Vias that sat in SMD pads are dog-boned so solder mask remains between the pad and the via. |
| Copper | VSERVO bar under the servo connectors is 2 mm on both layers, stitched with 0.3 mm drills. The J4 spine is 2 mm on B.Cu. GND pour stays 0.5 mm off the outline. |

A2505WV-3P is rated about 3 A per pin. Splitting the load across J2 and J3 is fine. Do not daisy-chain about 4 A through one port.

Before first power-up, unplugged, check continuity: the black wire of a Feetech 5264 cable (GND, pin 1) must beep to J4 pin 2, not to SDATA. Confirm the housing notch against a real 5264 cable before ordering.

Sections below this heading describe the 2026-12-03 24 × 28 mm / A2501 board except where a later sentence contradicts them.

Variant of ../feetech-halfduplex-ws (commit 0202cc6, unchanged). Requested 2026-12-03 (t35u):
"j4をよくあるターミナルブロックに変えて、出力を2系統にしたバージョンを作って。あとm2の穴を4隅に。"
Then t39u: "せっかくだけど、基板を小さくしたいのでネジ穴を全部無くして" — H1–H4 and their keepouts removed, outline shrunk.
Circuit is identical to ws (Q1 MMBT3906 TX inverter; U1 SN74LVC1G126 bus driver; U2 SN74LVC1G125 RX gate; 10k pull-ups on SDATA/RX/TX; 20k TXEN pull-down; 100 nF per IC; 22 uF bulk on VSERVO). Same LCSC numbers for all of these.

## Changes vs ws
| Item | ws | ws2 |
|---|---|---|
| J4 power in | JST XH B2B-XH-A (C158012) | **KF301-5.0-2P** screw terminal (C474881), pitch 5.0 mm, 1x2, THT, 17 A / 250 V (maker rating), wire 14–22 AWG (1.5 mm2), M2.5 screw. Pin 1 = VSERVO (+, left), pin 2 = GND. |
| Servo outputs | J2 only | **J2 and J3**, both A2501WV-3P (C48579978), 1 GND / 2 VSERVO / 3 SDATA, in parallel |
| Mounting | none | none (H1–H4 were added in t35u and **removed in t39u**) |
| Board | 22 x 18 mm | **24 x 28 mm** (was 36 x 28 mm with the M2 holes) |

## Layout
J2 and J3 on the top edge (centres 12.4 mm apart, so the A2501 housings can mate side by side), J4 (wire entry facing the bottom edge) bottom-left, J1 bottom-right. Circuit in the middle. No mounting holes. Outline is 24×28 mm, tight to the connector courtyards (copper-to-edge ≥ 0.3 mm). Height stays 28 mm because J2/J3 at the top, J4’s body at the bottom, and the IC cluster between them were already packed. Back silkscreen: G V S per servo port, + / − and "4-7.4V" at J4, G V T R at J1.
Net classes: GND/VCC Power 0.5 mm, VSERVO ServoPower (3.0 mm, locked spine/bar tracks plus copper zones), signals 0.2 mm. VSERVO filled pour on F.Cu (L-shaped, solid pad connections) and on B.Cu (spine under J4 plus pad islands at J2/J3 V pins). GND pour on both layers, 12 vias (the two left-edge stitches were removed with the leftover margin; stitches remain next to J2.1, J3.1, J4.2 and C3.2). J4.2 / J2.1 / J3.1 / J1.1 / C3.2 have solid (no thermal relief) zone connections.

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
The 1.0 mm VSERVO traces were too thin for ~5 A continuous (2× STS3032 stall). The t36u revision (same circuit/BOM) carries VSERVO in a filled copper zone with solid THT pad connections, plus locked 3.0 mm spine/bar tracks (2.4 mm drops into the J2/J3 V pins). The autorouter is not used on VSERVO.

Measured minimum copper width along the path (fill + pads + tracks, 0.05 mm raster):

| Segment | F.Cu | B.Cu | Notes |
|---|---|---|---|
| J4.1 → bar / C3 (spine) | **6.60 mm** | **6.60 mm** | x = 106.5–113.1 mm, both layers |
| Bar under J2–J3 | **3.70 mm** (y = 104.5–108.2) | (GND highway, no VSERVO bar) | 19 mm long on F.Cu |
| Approach to each V pin | **2.50 mm** | J2 / J3 pad islands (~1.9 mm pad) | Limited by 2.5 mm-pitch neighbours (J2.1/J2.3, J3.1/J3.3) |

GND return (B.Cu plane, plus F.Cu remnants, after the t39u shrink): J4.2 sits in a **16.3 mm** run; mid-board plane typically 11–16 mm (a ~4 mm corridor also runs along the right edge of the VSERVO spine). Path J2.1 → J3.1 / plane is a **15.4 mm** highway at y ≈ 105.5; tightest GND is **4.25 mm** at the J2.1 pad row (between the left edge and the VSERVO finger). J3.1 pad row is **7.40 mm**.

Estimated current (IPC-2152-ish / conservative, 1 oz external, ~20 °C rise — about 2.5–3 A per mm, consistent with the previous 1.0 mm ≈ 2.5–3 A note; two layers add in parallel when they share the path):

- Spine J4 → C3 / bar: 6.6 + 6.6 mm ≈ **15 A+**
- Bar to J3: 3.7 mm F.Cu ≈ **7–8 A**
- Pinch at each servo V pin: 2.5 mm F.Cu ≈ **5–6 A**; J2 also has a 2.5 mm B.Cu finger + 1.9 mm pad. J3’s B.Cu side is mainly the 1.9 mm pad island.
- GND return: 4.25 mm min at J2.1 ≈ **8–10 A**; the rest of the plane is wider.

The main path comfortably exceeds 5 A. The geometry-limited 2.5 mm pinch at the A2501 V pins is about 5 A per port on F.Cu; two ports sharing ~2.5 A each is comfortable. If one port were to take the full 5 A stall, J3 is at the edge of a 20 °C rise on that last millimetre (1 oz, one layer). J4 itself is rated 17 A. Servo supply must stay <= 7.4 V. Ordering 2 oz copper would add margin at the pin pinch.

## Verification (KiCad 10.0.8 kicad-cli, 2026-12-03 JST, t39u shrink)
ERC 0 · DRC --schematic-parity --refill-zones --severity-all: 0 violations / 0 unconnected / 0 parity ·
netlist pin-for-pin 8/8 nets PASS (verify/netlist_compare.txt) · PCB pad nets 41/41 (verify/pcb_padnets.txt) ·
edge clearance: zone fills 0.30 mm from the board edge (JLC/KiCad minimum); nearest via 0.80 mm (GND stitch at J2.1); pads ≥ 1.13 mm (J1.4); tracks 1.19 mm (MCU_RX) (verify/edge_clearance.txt) · VSERVO = ServoPower 3.0 mm · no mounting holes in schematic, PCB, BOM or CPL.
Open items: check CPL rotation of Q1/U1/U2 (+270° correction applied by Copper: Q1/U1 → 90°, U2 → 270°) and J1/J2/J3/J4 orientation in JLC's preview; J4 footprint is JLCEDA's (pads 2.2 mm / drill 1.4 mm, pitch 5.0) — compare with the datasheet before ordering; verify 1 Mbps on hardware; confirm A2501WV-3P pin current rating if a single port may see a 5 A stall.
