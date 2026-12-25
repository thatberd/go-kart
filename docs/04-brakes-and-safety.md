# Brakes & Hardware-First Safety Systems

## What Each Part Does

### 1. Single Rear Hydraulic Disc Brake (180–220 mm)
- **Foot master cylinder:** A small hydraulic pump pushed by your left foot brake pedal (sourced from a local motorcycle rear brake assembly).
- **Braided hydraulic hose (~1.8–2.0 m):** Carries incompressible brake fluid from the front pedal to the rear caliper without swelling under pressure.
- **Floating caliper & rotor:** Fluid pressure pushes a piston that pinches the brake pads against the spinning steel disc mounted on the 30 mm rear axle, slowing both rear wheels together.
- **Why rear-only for V1?** Keeps steering predictable (locking the rear lets you steer out of a slide, whereas locking front-only brakes makes the kart plow straight ahead) and avoids expensive dual-circuit plumbing and balance bars.

### 2. Pre-Charge Circuit (100 Ω 5W Resistor + Momentary Button)
- **What it does:** The BLDC controller has big internal capacitors. If you flip the main battery breaker straight on, those empty capacitors suck in a massive spark/inrush current that can weld the breaker contacts shut. Holding the pre-charge button for **2 seconds** safely fills the capacitors slowly through the 100 Ω resistor before you flip the main breaker on.

### 3. DC-Rated Master Breaker (63A–80A DC MCB)
- **What it does:** Mounted within arm's reach of the driver. Unlike a household AC breaker (which can arc and fail to open on DC), a **DC-rated MCB** safely breaks high-current battery power. This is also your final emergency shutoff if a controller MOSFET ever fails shorted and locks the motor ON.

### 4. Dual-Pole (2NC) Latching Mushroom E-Stop
- **What it does:** A big red slap-button that physically disconnects **both** the controller ignition wire **and** the throttle +5V supply at the same time—completely independent of any microcontroller or software.

### 5. Safety Philosophy (Open Kart — No Cage, No Belt)
- **Never** fit a seatbelt without a full triangulated roll cage. On an open kart, a lap belt traps the driver underneath the frame during a tip-over.
- **Required PPE:** Full-face helmet, gloves, knee pads, elbow pads, and closed-toe shoes.

**Open item:** Rerun the brake calculation at 50 km/h. Kinetic energy is ~29% higher at 50 km/h than at 44 km/h; no brake calculation is currently documented.