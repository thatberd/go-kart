# go-kart

An open-source, low-slung electric go-kart.
Built from locally sourced 25 × 25 × 2 mm mild-steel square tubing, 4.00-8 auto-rickshaw wheels, a 48V 2000W BLDC jackshaft chain drive, kingpin front steering, a single rear hydraulic disc brake, 12V lighting with an F1-style brake light, and a wired ESP32 CYD steering-wheel telemetry dashboard.

## Safety Philosophy

- **Open Kart, No Belt:** Pure low-slung open-wheel layout with side nerf bars and a wide rear bumper. No roll cage and no seatbelt, keeping center of gravity low and allowing clean rider separation in a tip-over.
- **Hardware-First Cutoffs:** Dual-pole (2NC) mushroom E-stop, pre-charged DC-rated master breaker within arm's reach, enclosed #428 chain guards, battery firewall, and hardware-triggered brake lighting.

## Key Specifications

| Parameter | Specification |
| --- | --- |
| **Chassis & Steering** | Triangulated 25 × 25 × 2 mm MS ladder frame, side nerf bars, rear bumper, kingpin front beam (Ackermann + 10° positive caster) |
| **Wheels & Tyres** | 4× 4.00-8 6-ply pneumatic tyres (~400 mm OD) on 8-inch 4-lug steel rims |
| **Powertrain & Drive** | 48V 2000W BLDC motor (~3,000 RPM) + 48V 30Ah LiFePO4 (80A+ cont. / 120A peak BMS) + two-stage #428 jackshaft (~1:5.1–1:5.5) |
| **Axle & Brakes** | 30 mm keyed EN-8 live axle (UCP206 + split-clamp collars) + single rear hydraulic disc brake (180–220 mm) |
| **Lighting & Cockpit** | 48V-to-12V 10A isolated buck + F1 brake light; 3D-printed wheel (3 mm core) + ESP32 CYD over 4-core UART cable |
| **Targets** | 44–48 km/h top speed, ~55–70 kg curb weight (without driver) |

## Documentation

- [Canonical Spec](docs/00-spec.md) — **Single source of truth for all numbers**
- [Overview & Specs](docs/01-overview.md)
- [Chassis & Steering](docs/02-chassis-and-steering.md)
- [Drivetrain & Axle](docs/03-drivetrain-and-axle.md)
- [Brakes & Safety](docs/04-brakes-and-safety.md)
- [Electrical & Telemetry](docs/05-electrical-and-telemetry.md)
- [BOM](docs/06-bill-of-materials.md)
- [Assembly Index](ASSEMBLY.md) — links into `instructions/`
- [Stage 00 — Prep, Print, Cut](instructions/00-prep-print-and-cut.md)
- [Stage 01 — Frame & Steering](instructions/01-frame-and-steering.md)
- [Stage 02 — Axle, Brakes, Drive](instructions/02-axle-brakes-and-drive.md)
- [Stage 03 — Powertrain & Telemetry](instructions/03-powertrain-and-telemetry.md)
- [Stage 04 — First Power & Shakedown](instructions/04-first-power-and-shakedown.md)
- [Check Sheets](instructions/05-check-sheets.md)

## License

CERN-OHL-P v2 (hardware) and MIT (firmware).
