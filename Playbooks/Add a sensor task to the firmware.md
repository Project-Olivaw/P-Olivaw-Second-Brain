---
title: Add a sensor task to the firmware
type: playbook
status: stable
tags: [firmware, embassy, sensor]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-car/src/tasks]
---
# Add a sensor task to the firmware

An IMU, an ultrasonic ranger, a bumper: the pattern is the same one the battery task uses.

## Steps

1. **Maths first, on the host.** New `no_std` crate in `olivaw-fw` (or a module in an existing one) with the conversions and thresholds as named config, tests included.
2. **Board.** Add the pins to `olivaw-board-esp32/src/pins.rs`, a small `<sensor>.rs` that turns peripherals into a typed handle, a field on `Board`.
3. **Shared state.** Add the fields the rest of the car needs to `CarState` in `shared.rs`; if it must change driving, add a `DriveEvent` variant rather than touching motors directly.
4. **Task.** `src/tasks/<sensor>.rs`, one `#[embassy_executor::task]`, a `Ticker` or an interrupt-driven `await`, `with_state` writes, never `await` while holding the state lock.
5. **Spawn** in `main.rs` behind a cargo feature if it is optional hardware.
6. **Telemetry.** New fields need a new telemetry version (byte 0) in [[olivaw-proto]], then the app decoder and the hub JSON follow; the fixture test forces you to.
7. `cargo test` (root) and `cargo clippy --features …` in `olivaw-car`.

## Traps

- ADC2 dies with Wi-Fi; UART FIFOs are 128 bytes with no DMA on the classic ESP32.
- The task pool is sized per task type by the macro; spawning twice needs `pool_size`.

## Connections

- [[Firmware task model]] — the pattern
- [[Small crates, small files]] — why step 1 comes first
