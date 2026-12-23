# Drivetrain, Jackshaft & Rear Axle

All dimensions, tolerances, torque values, and methods defer to `docs/00-spec.md`.

## What Each Part Does

### 1. 48V 2000W BLDC Motor & Controller
- **Motor (~3,000 RPM):** A brushless DC motor spins with high efficiency and low maintenance—no brushes to wear out.
- **Controller:** Acts as the throttle brain. It takes your foot-pedal signal (Hall-effect sensor, 0.8V–4.2V) and pulses three-phase power to the motor windings.
- **Hall-effect foot throttle:** Uses a magnet and sensor instead of a physical wire cable, giving smooth, dirt-resistant throttle response.

### 2. Two-Stage #428 Jackshaft Transmission
Instead of connecting the motor straight to a huge 48T rear sprocket (which would hang *below* the tyre radius and smash into speed bumps), the build uses an intermediate **20 mm jackshaft** on two pillow-block bearings:
- **Stage 1 (Primary):** 11T motor sprocket → 24T jackshaft input sprocket (**~2.18:1**)
- **Stage 2 (Secondary):** 12T jackshaft output sprocket → 28T–30T rear axle sprocket (**~2.33:1 to 2.50:1**)
- **Total reduction:** **~1:5.1 to 1:5.5**
- **What it does:**
  1. Keeps the rear axle sprocket **much smaller** so it stays well clear of the asphalt and speed bumps.
  2. Gives punchier launch torque so the motor and controller pull fewer amps off the line and run cooler.
  3. Uses **slotted mounting plates** so you can slide the motor and jackshaft slightly to dial in chain tension.

### 3. Chain Guard & #428 Chain
- **What it does:** Transfers torque from the motor → jackshaft → rear axle. The sheet-metal chain guard completely encloses both chains so clothing, fingers, or flung rocks can never get pulled into the sprockets.
- **Tension and runout:** 10–15 mm mid-span deflection at ~20 N thumb pressure; sprocket runout ≤1.0 mm (dial indicator on face, or feeler gauge against straightedge). See `docs/00-spec.md` §6.

### 4. 30 mm Live Rear Axle & Bearings
- **30 mm keyed EN-8 steel shaft (~950–1,000 mm):** A "live" axle means both rear wheels, the rear sprocket, and the brake rotor are all locked to the same spinning bar via square keyways.
- **UCP206 pillow-block bearings (×2):** Bolt-on bearing blocks that hold the spinning axle to the rear frame. Bearing bores align within ≤0.5 mm side-to-side; bolts to 40–50 N·m.
- **Split-clamp outer shaft collars (×2):** Clamp tightly around the 30 mm axle right next to the outside of each bearing. They prevent the axle from sliding left or right under hard cornering loads. *(Split-clamp collars grip evenly around the whole shaft and don't walk loose like plain set-screw collars.)* Axial endplay 0.2–0.8 mm; collars to 25–30 N·m alternating.
- **Keyed wheel hubs (×2):** Connect the 4-lug auto-rickshaw steel rims to the keyed 30 mm shaft.

### 5. 4.00-8 6-Ply Tyres & 4-Lug Steel Rims
- **What they do:** Auto-rickshaw wheels (~400 mm outer diameter) are cheap, locally available, and take rough roads well. The stiff 6-ply rubber compound prioritizes durability over racing-slick grip, which is why the brake and steering geometry are tuned conservatively.
- **Lug torque:** 80–100 N·m, star pattern, staged.

### 6. Drivetrain method reference
- Torque values, axle endplay, bearing alignment, chain tension, and runout methods: see `docs/00-spec.md` §4 and §6.
- Cut-to-fit rule (cut 5 mm long, sneak up): see `docs/00-spec.md` §7.
