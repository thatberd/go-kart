# Chassis, Body Guards & Front Steering

All dimensions, tolerances, and materials defer to `docs/00-spec.md`.

## What Each Part Does

### 1. Ladder Frame + Side Triangulation
- **Material:** 25 × 25 mm mild-steel (MS) square tubing, **2.0 mm wall standard**; **3.0 mm wall only** for `KINGPIN-BEAM`, `MOTOR-MOUNT-RAIL-L/R`, `AXLE-MOUNT-L/R`; 4.0 mm MS plate for gussets and brackets.
- **What it does:** Acts as the spine of the kart. A flat rectangle twists easily over uneven roads and speed bumps, so the diagonal side rails and 4 mm corner gussets lock the frame into triangles so it stays stiff under cornering and braking.

### 2. Side Nerf Bars & Rear Bumper
- **What they do:** Replace the protection of a roll cage without adding top-heavy weight.
  - **Nerf bars** surround the sides between the front and rear wheels so the wheels can't hook onto curbs, poles, or another kart (the #1 cause of flips in open-wheel karts).
  - **Rear bumper** shields the live rear axle, rear sprocket, brake rotor, and F1 brake light from low-speed bumps.

### 3. Floor Pan & Seat Firewall
- **Material:** 1.5–2.0 mm MS sheet.
- **What they do:** The floor pan keeps feet and debris out of the road and moving steering rods. The vertical firewall sheet behind the seat puts a physical metal barrier between the driver's back and the battery/controller/chain.

### 4. Kingpin Front Steering Assembly
- **Kingpin spindles (knuckles):** The vertical pivot mounts at each front corner that hold the front wheel hubs and turn left/right.
- **10° Positive Caster:** The top of the kingpin leans backward toward the driver by 10°. Just like shopping-cart wheels or bicycle forks, this makes the front wheels **self-center** naturally when you let go of the steering wheel and keeps the kart stable at 45 km/h. *(Note: More caster slightly increases steering effort at slow parking speeds.)*
- **Ackermann Geometry:** The steering arms on the spindles are angled inward so that when you turn, the **inside wheel turns sharper than the outside wheel**. Because the inside wheel travels a tighter circle, both tyres roll smoothly without scrubbing sideways.
- **Tie rods & Heim joints:** Steel rods with spherical ball-end joints connecting the steering column pitman arm to both front spindles, translating steering-wheel rotation into smooth wheel angles.
- **Steering column support bearing:** Keeps the steering shaft centered and eliminates wobble under hard cornering.

### 5. 3D-Printed Steering Wheel + 3 mm Metal Core Plate
- **What it does:** The 3D-printed shell holds the ergonomic grips and the ESP32 CYD display, while the **3 mm MS steel core plate** inside carries 100% of the physical steering torque. If you ever hit a hard bump, your hands won't snap plastic off the shaft.
- **Material note:** `WHEEL-CORE-PLATE` is **3.0 mm MS steel** (not aluminium) so threaded holes survive repeated disassembly and steering torque. Aluminium would save ~130 g but threads strip easily; use it only with through-bolts + nylocs.

### 6. Geometry definitions (see `docs/00-spec.md` §1 for numbers)
- **`KINGPIN-BEAM`** is sized to **kingpin-center spacing (860–960 mm)**, not track.
- **Front track** = beam length + 2 × spindle offset. Measure your spindles and confirm before welding.
- **Wheelbase** = rear axle centerline to front kingpin centerline (1,050–1,150 mm).
- **Rear track** = wheel-center to wheel-center (900–1,000 mm).

### 7. Steering path (committed)
- **Steering column:** 20 mm EN-8, keyed both ends.
- **Column support bearing:** 20 mm bore at `COL-SUPPORT-U`.
- **Pitman arm:** welded to the lower keyed end; length 80–120 mm, derived from spindle arm angle for Ackermann — confirm before welding.
- **Tie rods:** heim-jointed, 0–3 mm total toe-in.