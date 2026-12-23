# Stage 01 — Frame Fabrication and Front Steering

Numbers defer to `docs/00-spec.md`. Weld settings per §3 there. Datum points per §8.

## 1.1 Ladder frame and triangulation tack-up

1. Spacer-support `L-MAIN` and `R-MAIN` on the datum surface at 420–480 mm rail spacing (inner face to inner face). Identical spacers both sides; check parallelism at three points within ±1 mm.
2. Position `X-FRONT`, `X-REAR`, `X-MID-1`, `X-MID-2` at 90°. Clamp, check square, tack outside corners first (5–8 mm tacks), then inside corners. Tack spacing per weld schedule.
3. **Now measure and cut** `DIAG-L`, `DIAG-R`, `DIAG-SEAT-L`, `DIAG-SEAT-R` to fit. Cut 5 mm long, sneak up. Tack diagonals and seat braces. Re-check squareness after each tack — heat pulls the frame.
4. Press each corner for rock. Shim any corner lifting >1 mm and re-tack. Repeat until 0 mm perceptible rock and left/right wheelbase matches within ±2 mm.
5. Tack the four 4 mm `GUSSET-CORNER` and `GUSSET-SEAT` plates.

**Verification:** all four corners flat, 0 mm rock, wheelbase matched, diagonals ±2 mm. Do not proceed until this passes. Fill in check sheet `instructions/05` §1.

## 1.2 Nerf bars and rear bumper

1. Position `NERF-L`/`NERF-R` 40–80 mm outboard of the hip/rail envelope, smooth angled ends. Measure and cut anchors. Tack two anchors per side plus 4 mm `GUSSET-NERF` plates.
2. Position `BUMPER-REAR` 60–100 mm aft of the tyre/sprocket envelope. Measure and cut returns. Tack two points per side plus 4 mm `GUSSET-BUMPER` plates. Leave room for caliper, chain guard, F1 brake light.
3. Check left/right symmetry from centerline within ±3 mm (guards don't set geometry, so looser than frame).

**Verification:** symmetry ±3 mm; no interference with drivetrain, brake, or light.

## 1.3 Kingpin brackets, caster, and Ackermann

1. Position `KINGPIN-BEAM` (3.0 mm wall) at the front kingpin centerline. **Beam length = kingpin-center spacing, not track.** Front track = beam length + 2 × spindle offset — measure your spindles and confirm.
2. Set kingpin mounts to 10° positive caster (top tilted rearward) with a digital angle finder. Angle steering arms toward the rear axle centerline for Ackermann.
3. Measure and cut `KINGPIN-MOUNT-L` to fit; tack. Install spindle; verify spindle height for ~400 mm OD tyres and full-lock frame clearance.
4. Measure and cut `KINGPIN-MOUNT-R` mirrored; tack. Match left side within ±1 mm in position, caster, and spindle height.
5. Install kingpins, thrust washers, spindles. Check free rotation, zero binding. Ream/file any burr or spatter in the bore.

**Verification:** full lock keeps ≥15–20 mm clearance from rails, tie rods, tyre sidewalls. Spindles rotate freely.

## 1.4 Steering column and tie rods

**Committed path:** 20 mm EN-8 keyed column → welded pitman arm → heim-jointed tie rods. Column support bearing mounts at `COL-SUPPORT-U`.

1. Measure and cut `COL-SUPPORT-U` and `COL-SUPPORT-L` to fit. Position aligned to the wheel plane and the datum column axis; tack. Check with a straightedge along the column axis. The 20 mm bearing bore sits in `COL-SUPPORT-U`.
2. Install `STEERING-COLUMN` (20 mm EN-8, keyed both ends). Weld the pitman arm to the lower keyed end. Pitman arm length: measure from spindle arm angle for Ackermann; typical 80–120 mm. Confirm before welding.
3. Install `TIE-ROD-L`/`TIE-ROD-R` with heim joints. Thread ends evenly; set initial 0–3 mm total toe-in; snug jam nuts (final torque after tyres mounted).
4. Check smooth rotation, no axial slop.

**Verification:** wheel centers straight with no axial slop. Equal thread engagement. Toe-in 0–3 mm. Fill check sheet §2.

## 1.5 Final welding, cleanup, and coating

1. Weld all structural joints in opposing passes per weld schedule. Let cool naturally — no water quench.
2. Grind burrs off nerf bars and bumper; smooth all sharp edges.
3. Mask `UCP206` bearing seats, motor mount faces, and `GROUND-BOSS` faces. Prime and paint per manufacturer cure times.
4. Weld/tack `GROUND-BOSS` plates in bare metal before paint; mask their faces. Two bosses: one near controller, one near battery negative.
5. Apply blue threadlocker + nyloc on all critical mounts before final assembly (see torque table §4).

**Verification:** fasteners pass through all holes by hand. No paint in bearing seats, motor mount faces, or ground bosses. Post-weld dimensional check — fill check sheet §3.