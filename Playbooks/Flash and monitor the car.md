---
title: Flash and monitor the car
type: playbook
status: stable
tags: [flash, espflash]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/README.md]
---
# Flash and monitor the car

`cargo run` in `olivaw-car` builds, flashes over USB and opens the serial monitor at
`ESP_LOG=info`. The runner is `espflash flash --monitor --chip esp32`.

## Steps

1. `. ~/export-esp.sh`
2. `cd olivaw-fw/olivaw-car`
3. Phase 1: `cargo run --release`. Lidar: `--features lidar`. Uplink: copy `secrets.example.toml`
   to `secrets.toml`, fill Wi-Fi + broker, `--features lidar,uplink`.
4. Hold BOOT if espflash cannot enter the bootloader; release after "Connecting…".
5. Expect: `olivaw-car 0.1.0 starting` → `drive: DriveConfig {…}` → `ble: advertising as OLIVAW-CAR` → a telemetry line every 5 s.

## Traps

- Flash the **release** profile; dev is `opt-level = "s"` but still slower and larger.
- Motors must be powered from the battery, not USB, or the drive task logs L298N errors that mean nothing.
- The monitor is the only place `UART_OVERRUN`, heap stats and Wi-Fi errors are visible.

## Connections

- [[Phase 1 bring-up checklist]] — what to check once it boots
