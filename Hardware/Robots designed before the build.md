---
title: Robots designed before the build
type: hardware
status: draft
tags: [robots, roadmap, makerkit]
created: 2026-12-11
updated: 2026-12-20
source: olivaw-makerkit/docs/robot-repo.md
---

# Robots designed before the build

Four roadmap robots have a complete repository written before any part was printed or wired. Each one says
"Designed and simulated. Not built yet." and tags every number that depends on a real part with `[measure]`.
The runbook is each repo's README; this note only says what exists and what to distrust.

| Repo | Roadmap | Hardware | Distrust first |
| --- | --- | --- | --- |
| `estel` (E.S.T.E.L., formerly `pendulo`) | P1 | 2 NEMA 17 + TMC2209 (to buy), ESP32, MPU-6500, 3S | TMC2209 registers checked against a library, not a chip |
| `olivaw-drone` | P4, step one | ESP-Drone S3 clone kit, 1S LiPo (to buy) | assumed the wrong kit; kept for the shared flight core |
| `olivaw-minidrone` | P4, the kit that arrived | XW_Z1 V2.0 solder kit: ESP32 DevKit, MPU-6500, 8520 motors, 1S LiPo | part placement in the manual is drawn by function; the silkscreen is the authority |
| `zancudo` | P8 | 12 STS3215, ESP32, MPU-6500, 3S | servo sign tables and bus answer delay; trot is weak in simulation |
| `olivaw-rover` | P2 | 4 JGA25-370, 2 BTS7960, Jetson Nano, C1, Astra Pro | slip model and EKF noise; BLE links through a workaround |

## Rules when the bench disagrees

- Correct `hardware/params.toml` first, then regenerate: firmware constants, fixtures, CAD, manual. Never hand-edit
  a generated file.
- Print the fit test of each robot before anything else.
- Drone: our firmware never flies free before the tether rig passes. Zancudo: one leg on the bench before four.

## Connections

- [[Document and film a robot]]: the manual and video of each repo come from this playbook.
- [[Add a new vehicle]]: the rover keeps the car's BLE and MQTT contracts, so the hub and the app work unchanged.

## Open questions

- BLE on the classic ESP32 does not link on the esp-hal 1.2.2 crate set. ESTEL uses the car's 1.1 set; the rover
  adds three ROM symbols by hand. Which one becomes the house answer is decided on a real chip.
