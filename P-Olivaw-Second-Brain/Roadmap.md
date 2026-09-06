---
title: Roadmap
type: note
status: stable
tags: [roadmap, status]
created: 2026-09-05
updated: 2026-09-05
---
# Roadmap

Where each phase stands on 2026-09-05. "Built" means the code is written, tested on the host,
compiles for its target and (for hub/dashboard) was exercised end to end with the simulator.
"Verified on hardware" is a separate column on purpose — it is the honest one.

| Phase | Deliverable | Built | Verified on hardware |
| --- | --- | --- | --- |
| 1 | `olivaw-fw` BLE car: drive, watchdog, E-stop, duty cap, battery telemetry, status LED | ✅ links for `xtensa-esp32-none-elf`, 327 KB image | ⬜ see [[Phase 1 bring-up checklist]] |
| 2 | `olivaw-pilot` Expo app: garage, joystick/d-pad drive, telemetry, E-stop, settings | ✅ `pnpm verify`, Metro export, iOS prebuild | ⬜ needs a dev build on a phone |
| 3 | Firmware `lidar` + `uplink` features: RPLIDAR C1 pump, Wi-Fi STA, MQTT publish/subscribe | ✅ compiles with both features | ⬜ coex + UART overrun behaviour unknown until measured |
| 4 | `olivaw-hub`: embedded broker, ingest, SLAM worker, PNG maps, HTTP/WS, record/replay, simulator, rerun sink | ✅ exercised via simulator, replay and a fake MQTT car | ⬜ real scans over Wi-Fi |
| 5 | `olivaw-dashboard`: live map, car card, metrics, commands, activity | ✅ rendered against the simulator in Chrome | — |
| 6 | This vault + diagrams | ✅ | — |

## Next, in order

1. Flash Phase 1, run the bring-up checklist, capture surprises in `Inbox/`.
2. Build the app on a phone, drive, tune deadzone/expo/slew in `config.rs` and Settings.
3. Wire the lidar and the 5 V buck; flash `--features lidar,uplink`; watch `UART_OVERRUN` in telemetry.
   If overruns appear under Wi-Fi load, move the UART reader to an `InterruptExecutor` (documented in `tasks/lidar.rs`).
4. Drive around the house with the hub recording; replay to tune `SlamConfig`.

## The extension track

- **Odometry prior**: expose `process_scan_with_guess` in `olivaw-slam` (the matcher already takes an initial guess) and feed it a dead-reckoned delta from the commanded L/R in telemetry. Better still: motors with encoders → [[olivaw-drive]] grows an `Odometry` module.
- **Jetson Nano + camera**: the Jetson becomes an MQTT client too (`olivaw/<car>/camera/...`); the hub gains a new `EventKind`. Nothing on the ESP32 changes.
- **Drone**: reuse [[olivaw-proto]], [[olivaw-battery]] (change the cell count and divider), the hub and the dashboard; replace [[olivaw-drive]] with a flight mixer and [[olivaw-board-esp32]] with the flight controller's board crate. → [[Add a new vehicle]]

## Connections

- [[Architecture overview]] — the picture these phases fill in
