# Stage 00 — Prep, Print, and Cut

Read `docs/00-spec.md` first. All numbers below defer to it.

## Tools required

Chop saw or bandsaw, angle grinder, MIG/TIG/stick welder, digital angle finder, dial indicator, torque wrench, multimeter, brake bleeder, engineer's square, straightedge, clamps, acetone, paint marker.

## 0.1 Read and set up

1. Read `docs/01` through `docs/06` and `docs/00-spec.md`. Record actual part dimensions (battery casing, sprockets, spindles, tyres) on a whiteboard.
2. Establish the datum on the floor/jig table: primary plane, rear axle centerline, steering column axis, front kingpin centerline. Wheelbase 1,050–1,150 mm, rear track 900–1,000 mm, front track 860–960 mm. Perpendicularity ±1 mm over 1 m; rectangle diagonals ±2 mm.
3. Start 3D prints now (see 0.4). They run while you cut steel.

## 0.2 Master cut list — tubing

**25 × 25 mm MS square tube. Standard wall 2.0 mm. Rows marked (3.0 mm) are 3.0 mm wall — that piece only.**

| Mark | Description | Qty | Length (mm) | Wall | Notes |
|---|---|---|---|---|---|
| `L-MAIN` | Left main rail | 1 | 1,450–1,550 | 2.0 | Confirm wheelbase |
| `R-MAIN` | Right main rail | 1 | 1,450–1,550 | 2.0 | Match L within ±1 mm |
| `X-FRONT` | Front crossmember | 1 | 420–480 | 2.0 | Rail spacing |
| `X-REAR` | Rear crossmember | 1 | 420–480 | 2.0 | Matches X-FRONT |
| `X-MID-1` | Mid crossmember (seat front) | 1 | 420–480 | 2.0 | — |
| `X-MID-2` | Mid crossmember (seat rear) | 1 | 420–480 | 2.0 | — |
| `DIAG-L` | Left side diagonal | 1 | cut to fit | 2.0 | Measure after tack-up |
| `DIAG-R` | Right side diagonal | 1 | cut to fit | 2.0 | Match L within ±2 mm |
| `DIAG-SEAT-L` | Left seat brace diagonal | 1 | cut to fit | 2.0 | — |
| `DIAG-SEAT-R` | Right seat brace diagonal | 1 | cut to fit | 2.0 | Match L within ±2 mm |
| `NERF-L` | Left nerf bar | 1 | ~700–800 | 2.0 | 40–80 mm outboard |
| `NERF-R` | Right nerf bar | 1 | ~700–800 | 2.0 | Symmetry ±3 mm |
| `NERF-L-FRONT` | Left nerf front anchor | 1 | cut to fit | 2.0 | — |
| `NERF-L-REAR` | Left nerf rear anchor | 1 | cut to fit | 2.0 | — |
| `NERF-R-FRONT` | Right nerf front anchor | 1 | cut to fit | 2.0 | — |
| `NERF-R-REAR` | Right nerf rear anchor | 1 | cut to fit | 2.0 | — |
| `BUMPER-REAR` | Rear bumper main bar | 1 | ~900–1,000 | 2.0 | 60–100 mm aft |
| `BUMPER-REAR-L` | Rear bumper left return | 1 | cut to fit | 2.0 | — |
| `BUMPER-REAR-R` | Rear bumper right return | 1 | cut to fit | 2.0 | Symmetry ±3 mm |
| `KINGPIN-BEAM` | Front kingpin beam | 1 | 860–960 | **3.0** | Kingpin-center spacing |
| `KINGPIN-MOUNT-L` | Left kingpin bracket | 1 | cut to fit | 2.0 | 10° caster |
| `KINGPIN-MOUNT-R` | Right kingpin bracket | 1 | cut to fit | 2.0 | Match L ±1 mm |
| `COL-SUPPORT-U` | Upper column support | 1 | cut to fit | 2.0 | Aligned to wheel plane |
| `COL-SUPPORT-L` | Lower column support | 1 | cut to fit | 2.0 | Aligned to column axis |
| `MOTOR-MOUNT-RAIL-L` | Motor mount rail left | 1 | ~300–400 | **3.0** | Slotted |
| `MOTOR-MOUNT-RAIL-R` | Motor mount rail right | 1 | ~300–400 | **3.0** | Mirror |
| `AXLE-MOUNT-L` | Rear axle mount left | 1 | ~150–200 | **3.0** | UCP206 pad |
| `AXLE-MOUNT-R` | Rear axle mount right | 1 | ~150–200 | **3.0** | Mirror |
| `JACKSHAFT-HANGER-L` | Jackshaft hanger left | 1 | cut to fit | 2.0 | Parallel to axle ±0.5 mm |
| `JACKSHAFT-HANGER-R` | Jackshaft hanger right | 1 | cut to fit | 2.0 | Mirror |
| `FIREWALL-FRAME-L` | Firewall upright left | 1 | cut to fit | 2.0 | — |
| `FIREWALL-FRAME-R` | Firewall upright right | 1 | cut to fit | 2.0 | Mirror |
| `FIREWALL-FRAME-T` | Firewall top bar | 1 | 420–480 | 2.0 | Matches rail spacing |

Cutting rules: cut fixed-length pieces first; tack frame per Stage 01; then measure and cut all "cut to fit" pieces — **cut 5 mm long, sneak up, never to final on first pass**. Label every piece. Deburr and chamfer. Grind mill scale 15–20 mm back from seams. Degrease with acetone.

## 0.3 Master cut list — sheet, plate, shaft

**Sheet and plate**

| Mark | Description | Material | Qty | Size (mm) | Notes |
|---|---|---|---|---|---|
| `FLOOR-PAN` | Floor pan | 1.5–2.0 MS sheet | 1 | ~450 × 1,400 | Cut to rail spacing + overlap |
| `BATTERY-TRAY` | Battery tray | 1.5–2.0 MS sheet | 1 | ~350 × 300 × 80 deep | **Test-fit actual pack; re-cut if different casing** |
| `FIREWALL` | Seat firewall | 1.5–2.0 MS sheet | 1 | ~450 × 400 | Metal barrier |
| `CHAIN-GUARD-S1` | Stage 1 chain guard | 1.5–2.0 MS sheet | 1 | ~300 × 150 × 100 deep | Fully encloses #428 |
| `CHAIN-GUARD-S2` | Stage 2 chain guard | 1.5–2.0 MS sheet | 1 | ~350 × 180 × 100 deep | Fully encloses #428 |
| `GUSSET-CORNER` | Corner gusset | 4.0 MS plate | 4 | ~60 × 60 triangle | — |
| `GUSSET-NERF` | Nerf gusset | 4.0 MS plate | 4 | ~50 × 50 triangle | 2 per side |
| `GUSSET-BUMPER` | Bumper gusset | 4.0 MS plate | 4 | ~50 × 50 triangle | 2 per side |
| `GUSSET-SEAT` | Seat brace gusset | 4.0 MS plate | 4 | ~50 × 50 triangle | — |
| `MOTOR-PLATE` | Motor mount plate | 4.0 MS plate | 1 | ~200 × 150 | Slotted |
| `CALIPER-MOUNT` | Brake caliper mount | 4.0 MS plate | 1 | ~100 × 80 | Shim as needed |
| `UCP206-PAD-L` | Bearing pad left | 4.0 MS plate | 1 | ~120 × 80 | Drilled to UCP206 |
| `UCP206-PAD-R` | Bearing pad right | 4.0 MS plate | 1 | ~120 × 80 | Mirror |
| `GROUND-BOSS` | Ground boss | 4.0 MS plate | 2 | ~30 × 30 | Bare metal, masked before paint; one near controller, one near battery negative |
| `WHEEL-CORE-PLATE` | Steering wheel core | **3.0 MS steel** | 1 | ~200 × 120 | Carries 100% steering torque |

**Shaft and round stock**

| Mark | Description | Material | Qty | Length (mm) | Notes |
|---|---|---|---|---|---|
| `AXLE` | Rear live axle | 30 mm keyed EN-8 | 1 | ~950–1,000 | Keyways cut |
| `JACKSHAFT` | Jackshaft | 20 mm keyed steel | 1 | ~300–400 | Keyways cut |
| `STEERING-COLUMN` | Column shaft | **20 mm EN-8, keyed both ends** | 1 | ~500–600 | Bearing bore 20 mm |
| `TIE-ROD-L` | Left tie rod | ~12 mm steel rod | 1 | ~300–350 | Threaded ends |
| `TIE-ROD-R` | Right tie rod | ~12 mm steel rod | 1 | ~300–350 | Match L ±1 mm |
| `SPACER-RAIL` | Rail spacers | Scrap MS | 4 | ~50 × 50 × 20 | Tack-up only |

## 0.4 3D-printed parts

**Print rules (one box — no duplication):**
1. PETG, ABS, or ASA only. **Never PLA.**
2. **Never print structural steering, brake, axle, suspension, or load-bearing mounts.** `WHEEL-CORE-PLATE` is 3 mm MS steel for exactly this reason.
3. `WHEEL-SHELL`: ≥4 perimeters, ≥40% infill. Test-fit CYD and core plate before final assembly.
4. Orient prints so layer lines are not perpendicular to the main load path.
5. Test-fit all prints before welding/painting; reprint if tolerances are off.

| Mark | Part | Qty | Material | Notes |
|---|---|---|---|---|
| `WHEEL-SHELL` | Steering wheel shell | 1 | PETG/ABS/ASA | Cosmetic/ergonomic only; backed by metal core |
| `CYD-BEZEL` | CYD retainer | 1 | PETG | Optional if shell has clips |
| `NTC-CLIP` | NTC probe P-clip | 1 | PETG/ABS | Clear of chain oil |
| `CABLE-CLIP` | Coiled-cable strain relief | 2–4 | PETG | Slack at full lock |
| `HALL-MOUNT` | A3144 Hall mount | 1 | PETG/ABS | 1–3 mm air gap |
| `MAGNET-CARRIER` | Magnet carrier ring | 1 | PETG/ABS | Press-fit to hub; 4–6 magnets evenly spaced |
| `TOGGLE-BEZEL` | R/N/D toggle bezel | 1 | PETG | 3-position ON-OFF-ON DPDT |
| `E-STOP-COLLAR` | E-stop collar | 1 | PETG/ABS | Only if E-stop lacks panel nut |
| `WIRE-GROMMET` | Printed grommet (backup) | as needed | TPU/PETG | Rubber preferred at 2 mm steel |

**Verification:** fixed tubing pairs ±1 mm; diagonals ±2 mm; battery tray fits actual pack; prints test-fit; welder tested on scrap.

## 0.5 Print quick reference

Mandatory: `WHEEL-SHELL` (backed by 3 mm steel `WHEEL-CORE-PLATE`).
Recommended: `CYD-BEZEL`, `NTC-CLIP`, `CABLE-CLIP`, `HALL-MOUNT`, `MAGNET-CARRIER`, `TOGGLE-BEZEL`, `E-STOP-COLLAR` (conditional), `WIRE-GROMMET` (backup only).
Never print: structural steering, brake, axle, suspension, load-bearing mounts.