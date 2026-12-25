# Electrical Power, 12V Lighting & Telemetry

All wire gauges, fuses, grounding, and relay wiring defer to `docs/00-spec.md` §5.

## What Each Part Does

### 1. 48V 30Ah LiFePO4 Battery Pack & BMS
- **LiFePO4 chemistry:** Much safer against thermal runaway than standard Li-ion and tolerates rough handling/vibration well.
- **BMS (80A+ continuous / 120A peak):** The Battery Management System protects the pack from over-charging, over-discharging, short circuits, and cell imbalance. Oversizing the BMS prevents nuisance power cutoffs during hard launches.

### 2. 48V-to-12V 10A Isolated DC-DC Converter + 10A Fuse
- **What it does:** Safely steps down the main 48V pack voltage (wired *after* the master DC breaker) to power standard 12V automotive lighting.
- **Rule:** Never tap individual battery cells for 12V—that permanently unbalances the pack and ruins it.
- **Wiring:** 2.5 mm² (14 AWG) input from after main breaker, 10 A fuse; 1.5 mm² (16 AWG) 12V lighting bus, 10 A fuse. See `docs/00-spec.md` §5.

### 3. Headlights, F1 Brake Light & Hardware Fallback
- **Dual 12V LED projector pods:** Front visibility.
- **F1-style rear brake/rain light:** High-visibility triangle/vertical red LED array triggered by the brake pedal switch (microswitch or banjo pressure switch).
- **Hardware fallback:** The pedal switch drives the 12V relay (or MOSFET gate via 1 kΩ + 10 kΩ divider) directly so the brake light and motor brake cut-off still work immediately even if the telemetry firmware freezes.
- **Relay wiring:** Pedal switch → 12V relay coil (0.5 mm² / 20 AWG, 1 A fuse) → brake light + controller brake-cut input. **Flyback diode across the relay coil.** See `docs/00-spec.md` §5.

### 4. Local Sensor MCU + ESP32 CYD Dashboard
- **Architecture:** A small local microcontroller near the battery/controller reads the raw sensors and sends clean serial (UART) packets over a **4-core coiled spiral cable** (`5V`, `GND`, `TX`, `RX`, 20 AWG) to the **ESP32-2432S028R (CYD)** 2.8" TFT on the steering wheel (±90° lock).
- **EMI Protection:** Series **1 kΩ resistors** on TX/RX lines and a **100 µF electrolytic + 100 nF ceramic capacitor** across 5V/GND right behind the CYD prevent motor switching noise from rebooting the screen.
- **Fusing:** 1 A on the telemetry 5V feed. See `docs/00-spec.md` §5.

### 5. Displayed Metrics
- **Speed (km/h):** A3144 Hall-effect sensor reading **4–6 magnets** mounted on the rear axle hub/sprocket carrier (away from brake rotor heat and metallic dust). Air gap 1–3 mm.
- **Motor RPM:** Calculated from wheel pulse frequency multiplied by the total two-stage chain ratio (~4.5:1); update this scaling in the not-yet-written firmware.
- **Battery Voltage (V) & Sag:** Calibrated resistor voltage divider (0–3.3V ADC input with Zener protection) + moving average filter. *(Note: LiFePO4 voltage stays flat between 20% and 80% SOC, so raw voltage is shown directly unless an external shunt/coulomb counter is added.)*
- **Gear Indicator (R / N / D):** 3-position ON-OFF-ON DPDT toggle switch that physically locks out throttle power in Neutral (`N`).

### 6. Grounding and main power
- **Main pack → breaker:** 10–16 mm² (8–6 AWG), 80 A DC fuse, sized to run length.
- **Breaker → controller:** match controller leads, keep short.
- **Grounding:** star ground to two 4 mm MS `GROUND-BOSS` plates (one near controller, one near battery negative), bare metal, masked before paint. Do not ground through painted frame.
- **Pre-charge:** 100 Ω 5W + momentary button, 2 seconds before closing the master breaker. See `docs/04-brakes-and-safety.md` and `docs/00-spec.md` §5.
