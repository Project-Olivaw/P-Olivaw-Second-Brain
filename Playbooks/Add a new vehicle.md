---
title: Add a new vehicle
type: playbook
status: stable
tags: [vehicle, drone, jetson, reuse]
created: 2026-09-05
updated: 2026-09-05
source: [Modules/]
---
# Add a new vehicle

A drone, a bigger rover with encoders, a Jetson-equipped car: reuse the modules, replace the
board and the mixer, keep the contracts.

## Steps

1. **Contracts stay.** [[olivaw-proto]] frames and [[MQTT topics and payloads]] with a new `car_id`; the hub creates the vehicle on first message; the dashboard shows it as a new chip.
2. **Reuse** [[olivaw-battery]] (change cells, divider, thresholds), the `DriveController` shell from [[olivaw-drive]] (watchdog, E-stop, cap, slew), [[olivaw-lidar-pump]] if it carries an RPLIDAR, the hub and the dashboard as they are.
3. **Replace** the board crate (copy [[olivaw-board-esp32]], change `pins.rs` and the parts) and the mixer (`Motors` impl for ESCs/TB6612; a flight mixer for a drone).
4. **New sensors** follow [[Add a sensor task to the firmware]]; new streams (camera from a Jetson) add an `EventKind` to [[Hub ingest and SLAM worker]] and a `WsEvent`.
5. **New repo** per the [[2026-09-05 One repo per piece]] decision only when the firmware is a different binary; a second car of the same kind is a config change.
6. Write the vehicle's own `Phase 1 bring-up checklist` note before flashing.

## Traps

- Encoders: add an `Odometry` module to `olivaw-drive` and the `process_scan_with_guess` extension in `olivaw-slam` (see [[Roadmap]]) — do not fork the SLAM worker.
- A 4S pack through the same divider exceeds the ADC range: recompute `Divider`.

## Connections

- [[Roadmap]] — the extension track this playbook serves
