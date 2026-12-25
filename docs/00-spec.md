# Spec

Every dimension, tolerance, material, and torque value in this repo lives here.
Other files reference this file instead of restating numbers. If you change a
number, change it here first.

## 1. Geometry (shop targets — confirm against your parts)

| Parameter | Target | Tolerance | Notes |
|---|---|---|---|
| Wheelbase | 1,050–1,150 mm | ±2 mm L/R match | Rear axle centerline to front kingpin centerline |
| Rear track | 900–1,000 mm | ±2 mm | Wheel-center to wheel-center |
| Front track | 860–960 mm | ±2 mm | Wheel-center to wheel-center = beam length + 2 × spindle offset |
| Kingpin beam length | 860–960 mm | ±1 mm | **Kingpin-center to kingpin-center**, not track |
| Rail spacing | 420–480 mm | ±1 mm | Inner face to inner face |
| Belly / floor clearance | 80–110 mm | — | Flat floor, loaded tyre sag |
| Lowest guard/sprocket clearance | ≥75–95 mm | — | Bump-gauge check |
| Caster | 10° positive | ±0.5° | Top of kingpin tilted rearward |
| Toe-in | 0–3 mm total | — | Final after tyres mounted |
| Full-lock tyre clearance | ≥15–20 mm | — | To rails, tie rods, sidewalls |
| Nerf bar outboard offset | 40–80 mm | ±3 mm symmetry | From hip/rail envelope |
| Rear bumper aft offset | 60–100 mm | ±3 mm symmetry | From tyre/sprocket envelope |

## 2. Materials

| Item | Material | Notes |
|---|---|---|
| Main frame tube | 25 × 25 × **2.0 mm** MS square | `L-MAIN`, `R-MAIN`, crossmembers, diagonals, nerf, bumper, firewall frame |
| Reinforced tube | 25 × 25 × **3.0 mm** MS square | **Only** `KINGPIN-BEAM`, `MOTOR-MOUNT-RAIL-L/R`, `AXLE-MOUNT-L/R` |
| Sheet | 1.5–2.0 mm MS | Floor, battery tray, firewall, chain guards |
| Plate | 4.0 mm MS | Gussets, motor plate, caliper mount, UCP206 pads, ground bosses |
| `WHEEL-CORE-PLATE` | **3.0 mm MS steel** | Carries 100% of steering torque. Aluminium only with through-bolts + nylocs (threads strip easily) |
| Rear axle | 30 mm keyed EN-8 | ~950–1,000 mm |
| Jackshaft | 20 mm keyed steel | ~300–400 mm |
| Steering column | **20 mm EN-8, keyed both ends** | Bearing bore = 20 mm |
| Tie rods | ~12 mm steel rod | Threaded ends for heim joints |
| 3D prints | PETG / ABS / ASA | **Never PLA.** Never structural steering/brake/axle/suspension |

## 3. Weld schedule (confirm on scrap first)

| Joint | Process | Filler / wire | Amperage | Tack spacing |
|---|---|---|---|---|
| 2.0 mm tube T-joint | TIG | 1.6 mm | 45–60 A | 5–8 mm every 50–80 mm |
| 2.0 mm tube T-joint | MIG | 0.8 mm | ~50–65 A | same |
| 3.0 mm tube T-joint | TIG | 1.6–2.4 mm | 70–90 A | same |
| 3.0 mm tube T-joint | MIG | 0.8–1.0 mm | ~75–95 A | same |
| 4 mm plate to tube | TIG/MIG | as above | 80–100 A | 8–10 mm every 40–60 mm |

Rules: opposing passes, let cool naturally (no water quench), grind mill scale 15–20 mm back from every seam, degrease with acetone. Stick welding 2.0 mm is burn-through-prone — practice on scrap or use 2.5 mm as a compromise.

## 4. Torque table (confirm against your hardware)

| Fastener | Target | Notes |
|---|---|---|
| UCP206 pillow-block bolts | 40–50 N·m | Grade 8.8 |
| Split-clamp axle collars | 25–30 N·m | Even, alternating |
| Wheel lug nuts | 80–100 N·m | Star pattern, staged |
| Caliper mount bolts | 25–35 N·m | Threadlocker |
| Motor mount bolts | 25–35 N·m | Nyloc + threadlocker |
| Sprocket carrier bolts | 25–35 N·m | Nyloc |
| Steering wheel core plate bolts | 10–15 N·m | Nyloc |

Threadlocker (blue) + nyloc on all critical mounts.

## 5. Electrical — wire gauge and fuses

| Circuit | Gauge | Fuse | Notes |
|---|---|---|---|
| 48V main pack → breaker | 10–16 mm² (8–6 AWG) | 80 A DC | Size to run length |
| Breaker → controller | match controller leads | — | Keep short |
| Motor phases | match controller leads | — | — |
| 48V → 12V buck input | 2.5 mm² (14 AWG) | 10 A | After main breaker |
| 12V lighting | 1.5 mm² (16 AWG) | 10 A | Shared |
| Telemetry 5V/GND/TX/RX | 0.5 mm² (20 AWG) | 1 A | 4-core coiled cable |
| Brake-light relay coil | 0.5 mm² (20 AWG) | 1 A | Flyback diode across coil |

Grounding: two `GROUND-BOSS` plates (4 mm, 30 × 30, bare metal, masked before paint) — one near controller, one near battery negative. Star ground to bosses, not through painted frame.

## 6. Chain, brake, and drivetrain method

- **Drivetrain ratios:** Stage 1 11T → 24T (~2.18:1); Stage 2 12T → 25T (~2.08:1); total reduction ~4.5:1.
- **Top-speed target:** 50 km/h.
- **Open item:** Confirm motor loaded RPM. If ~3,000 RPM is no-load and loaded RPM is ~2,750, reassess gearing; 11T → 24T with 12T → 23T gives ~4.18:1 (~4.2:1).
- **Chain tension:** 10–15 mm mid-span deflection measured with ~20 N thumb pressure.
- **Sprocket runout:** ≤1.0 mm, checked with dial indicator on sprocket face or feeler gauge against a straightedge.
- **Brake pedal ratio:** 4:1–6:1. Fluid: DOT 3/4. Bleed caliper farthest first, then master.
- **Axle endplay:** 0.2–0.8 mm between collars and bearings.
- **Bearing bore alignment:** ≤0.5 mm side-to-side.

## 7. Cut-to-fit rule

Cut **5 mm long**, sneak up on fit, never cut to final length on first pass. Applies to: diagonals, nerf anchors, bumper returns, kingpin brackets, column supports, jackshaft hangers, firewall frame.

## 8. Datum points (for check sheets)

- **D1:** Primary datum plane (floor/jig table)
- **D2:** Rear axle centerline
- **D3:** Front kingpin centerline
- **D4:** Steering column axis
- **D5:** Frame centerline (midpoint between rails)

Perpendicularity D2–D5 and D3–D5 within ±1 mm over 1 m. Rectangle diagonals within ±2 mm.