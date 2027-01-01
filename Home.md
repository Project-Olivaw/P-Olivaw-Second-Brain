---
title: Home
type: note
status: stable
tags: [moc]
created: 2026-09-05
updated: 2026-12-25
---
# Home

Project Olivaw is robotics in pure Rust, built one verifiable layer at a time: a Bluetooth car on
an ESP32, a phone to drive it, a lidar streaming over Wi-Fi/MQTT to a hub that runs SLAM, and a
dashboard that shows the car moving through the house. Every layer is a small repo with small
files, so the next vehicle (a Jetson-equipped rover, a drone) reuses modules instead of code.

Start with [[Do and Don't]] — the rules — and [[Roadmap]] — where each phase stands.

## The system

- [[Architecture overview]] — the whole data path in one diagram, and which repo owns each box
- [[Firmware task model]] — what runs on the ESP32 and how the tasks talk
- [[BLE GATT protocol]] — the phone ↔ car contract
- [[MQTT topics and payloads]] — the car ↔ hub contract
- [[Hub pipeline]] — broker, ingest, SLAM worker, API, record/replay, simulator
- [[Dashboard data flow]] — WebSocket events into a canvas map
- [[Toolchain]] — the pinned Rust/Expo versions and why they are pinned together

## The hardware

- [[BOM]] · [[Pin map]] · [[Wiring diagram]] · [[Power and the 3S pack]] · [[RPLIDAR C1 notes]] · [[Jansen walker|POTRO]]

## The reusable modules

- [[olivaw-twin]] (simulate, record and compare any robot) · [[buho]] (B.U.H.O., the USB desk owl and its SDK) · [[vigia]] (its small sibling: one servo, one display) · [[scarab]] (S.C.A.R.A.B., six legs without servos) · [[Lazaro]] (P12, the RL get-up robot) · [[olivaw-proto]] · [[olivaw-drive]] · [[olivaw-battery]] · [[olivaw-lidar-pump]] · [[olivaw-board-esp32]] · [[Hub ingest and SLAM worker]]

## Doing things

- [[Set up the ESP toolchain]] → [[Flash and monitor the car]] → [[Phase 1 bring-up checklist]] → [[Add the battery divider]]
- [[Run the hub and dashboard with the simulator]] · [[Record and replay a session]]
- [[Add a sensor task to the firmware]] · [[Add a new vehicle]] · [[Document and film a robot]] · [[Edit a short video from phone clips]]
- [[Simulate, record, correct]]: before and after every first movement
- [[Robots designed before the build]] — estel (formerly pendulo), olivaw-drone, zancudo, olivaw-rover: what exists and what to distrust first

## Why things are the way they are

- Decisions: [[2026-09-05 esp-hal no_std over ESP-IDF]] · [[2026-09-05 esp-hal 1.1 line, not 1.2]] · [[2026-09-05 BLE GATT over Bluetooth SPP]] · [[2026-09-05 Embedded rumqttd broker]] · [[2026-09-05 React dashboard plus rerun]] · [[2026-09-05 Per-mille text drive frames]] · [[2026-09-05 One repo per piece]] · [[2026-09-06 Fleet-ops design language]] · [[2026-11-27 Fixed-point policies on the S2]] · [[2026-12-24 One log for simulation and robot]] · [[2027-01-01 One desk software, several bodies]]
- Principles: see [[Do and Don't]] · [[Simulated is not measured]] · [[Two calculations before you believe one]]
- Raw lessons waiting to be compiled: `Inbox/`

## Repos

| Repo | What | Verify |
| --- | --- | --- |
| `olivaw-fw` | ESP32 firmware workspace | `cargo test` · `cd olivaw-car && cargo clippy --features lidar,uplink` |
| `olivaw-pilot` | Expo BLE controller | `pnpm verify` |
| `olivaw-hub` | broker + SLAM + API | `cargo test && cargo clippy --all-targets` |
| `olivaw-dashboard` | React ops view | `pnpm verify` |
| `olivaw-twin` | simulator, recorder, viewer for every robot | `scripts/verify.sh` |
| `buho` | USB desk owl: body, firmware, daemon, SDK | `scripts/verify.sh` |
| `scarab` | six-legged walker without servos: linkage, CAD, prints, manual | `scripts/verify.sh` |
| `olivaw-lidar` / `olivaw-slam` / `olivaw-cli` | the older libraries the above build on | their own READMEs |
