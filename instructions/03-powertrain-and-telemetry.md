# Stage 03 — Powertrain, Hardware Cutoffs, and Telemetry

Numbers defer to `docs/00-spec.md`. Wire/fuse table §5, torque §4.

## 3.1 Motor, firewall, and cutoffs

1. Measure and cut `FIREWALL-FRAME-L/R/T` to fit; weld into frame. Fit `FIREWALL` sheet as a physical metal barrier between the 30Ah LiFePO4 bay and cockpit/chains. Fit `BATTERY-TRAY` (test-fit actual pack, 5–10 mm clearance per side; re-cut before welding if casing differs).
2. Bolt the 48V 2000W BLDC motor to `MOTOR-PLATE` (4 mm, slotted) on `MOTOR-MOUNT-RAIL-L/R` (3.0 mm wall). Align motor sprocket to jackshaft input within ≤1.0 mm; adjust via slots. Motor mount bolts 25–35 N·m, nyloc + threadlocker.
3. Install grommets (rubber preferred; printed `WIRE-GROMMET` only as backup) at every 2 mm steel pass-through. No wire through raw steel.
4. Mount the dual-pole (2NC) mushroom E-stop and 63A–80A DC-rated MCB within arm's reach. Wire per `docs/04` and wire table §5:
   - Pre-charge: 100 Ω 5W + momentary button
   - 2NC enable cutoff: cuts controller ignition + throttle +5V simultaneously
   - Isolated 48V-to-12V 10A buck after main breaker, 10A fuse
   - F1 brake light circuit: pedal switch → 12V relay coil (or MOSFET gate via 1 kΩ + 10 kΩ divider) → brake light + controller brake-cut input. **Flyback diode across relay coil.**
   - Star ground to two `GROUND-BOSS` plates (controller-side and battery-negative-side), not through painted frame.
5. **Pre-hookup check:** multimeter confirms no continuity short from positive bus or phase leads to MS chassis. Fuses installed and rated. Polarity checked twice.

**Verification:** no short to chassis. E-stop cuts both circuits. Pre-charge wired. All fuses installed. Brake-light relay wired with flyback diode.

## 3.2 Sensors, local MCU, and EMI-aware harness

1. Bond the 10k NTC probe to the motor stator housing with thermal paste; secure with printed `NTC-CLIP` (clear of chain oil). Wire the 10k Ω (1%) divider, ADC clamp, 48V sense divider, and Hall RPM input to the local MCU.
2. Mount the A3144 Hall sensor in printed `HALL-MOUNT` at 1–3 mm air gap from the 4–6 magnets in printed `MAGNET-CARRIER` on the rear axle hub/sprocket carrier (away from brake rotor heat and metallic dust).
3. Twist UART TX/RX/GND pairs. Keep low-voltage telemetry away from parallel BLDC phase wires. Route the 4-core coiled cable to the 320 × 240 ESP32 CYD with strain-relief slack at full lock; anchor with printed `CABLE-CLIP`s. Install series 1 kΩ resistors on TX/RX and 100 µF electrolytic + 100 nF ceramic across 5V/GND behind the CYD.
4. Mount the R/N/D 3-position ON-OFF-ON DPDT toggle in printed `TOGGLE-BEZEL`; wire to physically lock out throttle power in Neutral.
5. Check logic levels at the CYD UART header with a multimeter before plugging in the display.

**Verification:** clean 3.3V logic at UART header. Strain relief at full lock. Telemetry separated from phase wires. Hall air gap 1–3 mm. Neutral locks out throttle.