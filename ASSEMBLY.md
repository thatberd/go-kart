# Assembly Guide — Index

This file is a table of contents. The build sequence lives in `instructions/`;
subsystem rationale and specs live in `docs/`; all canonical numbers live in
`docs/00-spec.md`.

## Build order

| Stage | File | Covers | now
|---|---|---|
| 00 | `instructions/00-prep-print-and-cut.md` | Tools, datum setup, master cut lists, 3D print rules |
| 01 | `instructions/01-frame-and-steering.md` | Ladder frame, nerf bars, bumper, kingpin, caster, Ackermann, column, tie rods, final weld/coating |
| 02 | `instructions/02-axle-brakes-and-drive.md` | Live axle, pillow blocks, hydraulic brake, jackshaft, chains, guards, wheels |
| 03 | `instructions/03-powertrain-and-telemetry.md` | Motor, firewall, E-stop, breaker, pre-charge, sensors, MCU, CYD harness |
| 04 | `instructions/04-first-power-and-shakedown.md` | Battery hookup, first power-up, shakedown, first-10-minutes card, V2 notes |
| 05 | `instructions/05-check-sheets.md` | Fill-in dimensional, steering, post-weld, torque, and pre-drive sheets |

## Reference docs

- `docs/00-spec.md` — **Canonical numbers.** Read this first. Every dimension, tolerance, material, torque, wire gauge, and weld setting.
- `docs/01-overview.md` — Goals, layout, high-level specs
- `docs/02-chassis-and-steering.md` — Frame, guards, kingpin, Ackermann, caster
- `docs/03-drivetrain-and-axle.md` — Motor, jackshaft, axle, bearings
- `docs/04-brakes-and-safety.md` — Brake, E-stop, breaker, pre-charge, PPE
- `docs/05-electrical-and-telemetry.md` — Battery, lighting, MCU, CYD
- `docs/06-bom-and-pre-drive-checklist.md` — BOM (checklist moved to `instructions/05`)

## 3D print quick reference

Mandatory: `WHEEL-SHELL` (backed by 3 mm MS steel `WHEEL-CORE-PLATE`).
Recommended: `CYD-BEZEL`, `NTC-CLIP`, `CABLE-CLIP`, `HALL-MOUNT`, `MAGNET-CARRIER`, `TOGGLE-BEZEL`, `E-STOP-COLLAR` (conditional), `WIRE-GROMMET` (backup only).
Never print: structural steering, brake, axle, suspension, load-bearing mounts.