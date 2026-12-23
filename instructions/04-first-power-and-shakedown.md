# Stage 04 — First Power-Up and Shakedown

## 4.1 Battery hookup and first power-up

1. Seat the 48V 30Ah LiFePO4 pack (80A+ cont. / 120A peak BMS) in `BATTERY-TRAY` with breaker OPEN. Secure against movement. Connect pack leads; check polarity twice.
2. Hold the 100 Ω 5W pre-charge button 2 seconds; close the master breaker. Confirm CYD boots and renders Speed, Gear (R/N/D), Battery V, RPM, TEMP/fault frames. Rear wheels propped off ground.
3. Off-ground spin test: gentle throttle, confirm motor and wheels turn. Re-check toe/lock (0–3 mm toe-in, ≥15–20 mm lock clearance).
4. Low-speed lot brake test. Post-run torque/temp check.
5. Assemble the steering wheel: bolt `WHEEL-CORE-PLATE` (3 mm MS steel) inside `WHEEL-SHELL` (10–15 N·m, nyloc); retain the CYD with `CYD-BEZEL`; confirm the core plate carries all torque and hands cannot snap plastic off the shaft.

**Verification:** E-stop kills drive immediately. No CYD resets, chain rub, or overheating after first run. Steering wheel core plate carries torque.

## 4.2 First 10 minutes card (carry this to the first drive)

1. Hold pre-charge 2 s → flip breaker. CYD boots?
2. Slap E-stop → drive and throttle dead? Reset.
3. Brake at walking pace → locks firmly, releases clean? Brake light on?
4. Full lock left and right → ≥15–20 mm tyre clearance?
5. Roll forward 10 m → no chain rub, no unusual noise?
6. Stop → check axle collars, lug nuts, sprocket bolts (re-torque if loose).
7. Check motor and controller temp by hand — warm is fine, hot is not.
8. Confirm Neutral locks out throttle.

## 4.3 Known limitations (V2 candidates)

- Rear-only brake: long stopping distance at 44–48 km/h. Don't skip low-speed brake tests.
- Voltage-based SOC is flat between 20–80% on LiFePO4; add a shunt/coulomb counter for real SOC.
- No suspension; 6-ply tyres are stiff and low-grip — steering and brake tuning are conservative by design.
- `WHEEL-CORE-PLATE` is MS steel; aluminium would save ~130 g but threads strip easily.