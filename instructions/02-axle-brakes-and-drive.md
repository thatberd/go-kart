# Stage 02 — Live Axle, Brakes, and Two-Stage #428 Drive

Numbers defer to `docs/00-spec.md`. Torque table §4, chain/brake method §6.

## 2.1 Rear live axle and pillow blocks

1. Clean `UCP206-PAD-L/R` faces. Shim only as needed so bearing bores align within ≤0.5 mm side-to-side.
2. Slide `AXLE` (30 mm keyed EN-8) through both bearings. Fit keyed hubs and keys (keys seat fully, no rocking). Install split-clamp collars outside each bearing; set axial endplay 0.2–0.8 mm; tighten collars evenly to 25–30 N·m alternating.
3. Verify free hand rotation, no radial wobble, collars flush against both UCP206 bearings. UCP206 bolts to 40–50 N·m.

## 2.2 Single rear hydraulic disc brake

1. Bolt the 180–220 mm rotor to the axle hub in a star pattern, staged tightening. Check runout — no visible wobble.
2. Mount `CALIPER-MOUNT` (4 mm plate, drilled to caliper pattern; shim to center). Center caliper over disc; pads contact evenly; disc spins free without drag. Caliper bolts to 25–35 N·m with threadlocker.
3. Route braided line with rubber-lined P-clips, away from #428 chains and hot motor surfaces; gentle curves, no kinks. Bleed until firm, no bubbles, no leaks. **Bleed caliper farthest first, then master. DOT 3/4 fluid. Pedal ratio target 4:1–6:1.**
4. Wire the brake pedal switch (microswitch or banjo pressure switch) to drive the 12V MOSFET/relay directly as hardware fallback for the F1 brake light and motor brake cut-off.

**Verification:** axle locks firmly under pedal load, releases with zero drag. Pedal firm, no leaks. Brake light and motor cut-off respond to pedal switch.

## 2.3 Two-stage #428 jackshaft assembly

1. Measure and cut `JACKSHAFT-HANGER-L/R` to fit. Mount parallel to the 30 mm axle within ±0.5 mm over their length.
2. Fit `JACKSHAFT` (20 mm keyed) with Stage 1: 11T motor → 24T jackshaft input (~2.18:1); Stage 2: 12T jackshaft output → 28T–30T rear axle (~2.33–2.50:1). Total ~1:5.1–1:5.5.
3. Sight sprocket faces with a straightedge — runout ≤1.0 mm (dial indicator on face, or feeler gauge against straightedge). Adjust sprocket position or shim hangers.
4. Fit both #428 chains with master clips oriented to rotation (closed end faces travel direction). Adjust tension via slotted plates to 10–15 mm mid-span deflection at ~20 N thumb pressure. Tighten all bolts (sprocket carrier 25–35 N·m, nyloc).

**Verification:** one full axle turn shows even tension, no tight spots, no side-load clicking. Master clips correct. Runout ≤1.0 mm.

## 2.4 Chain guards, seat, and 4.00-8 wheels

1. Bolt `CHAIN-GUARD-S1` and `CHAIN-GUARD-S2` over both stages — fully enclosed, no exposed teeth or links. Verify ≥75–95 mm lowest guard/sprocket clearance and 80–110 mm belly/floor-pan clearance on a flat floor (fit `FLOOR-PAN` now if not already). Check no rub on chains/sprockets.
2. Mount the seat low with unobstructed exit (no belt/harness). Check clearance from column, pedals, firewall; confirm clean exit in a tip-over.
3. Mount 4.00-8 6-ply tyres on 8-inch 4-lug rims (inner tubes if specified), inflate per sidewall. Torque lugs in a star pattern, staged, to 80–100 N·m.

**Verification:** bump gauge clears lowest guard. Full lock keeps ≥15–20 mm tyre clearance. Lugs torqued in star pattern. Fill check sheet §3.