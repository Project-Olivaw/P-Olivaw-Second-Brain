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

1. Once: `./scripts/setup.sh` (espup, the `esp` toolchain, espflash).
2. `cd olivaw-fw && ./scripts/flash.sh` (Phase 1). Lidar: `./scripts/flash.sh lidar`. Uplink: copy
   `olivaw-car/secrets.example.toml` to `secrets.toml`, fill Wi-Fi + broker, `./scripts/flash.sh lidar,uplink`.
3. Hold BOOT if espflash cannot enter the bootloader; release after "Connecting…".
4. Expect (verified 2026-09-07 on the real board, 327 KB image, 6 s flash):
   `olivaw-car 0.1.0 starting` → `COEX Version 2.0.0` → `ble: advertising as OLIVAW-CAR` →
   `drive: DriveConfig {…}` → a telemetry line every 5 s → `heap: ~16 KB used, ~107 KB free` every 30 s.
5. Monitor only: `./scripts/monitor.sh`; with a transcript: `LOG=boot.log ./scripts/monitor.sh`.

## Traps

- `espflash --monitor` needs a real TTY; from a script or an agent it dies with "Failed to initialize
  input reader". Wrap it in `script -q <log> …` (what `LOG=` in `monitor.sh` does).
- The first lines after reset are the ROM's 74880-baud boot banner and show as garbage at 115200;
  the app log starts at `I (27) boot:`.
- `--baud 921600` flashes 4× faster; espflash warns about it, and it has worked every time on the CP2102 DevKit.

- Flash the **release** profile; dev is `opt-level = "s"` but still slower and larger.
- Motors must be powered from the battery, not USB, or the drive task logs L298N errors that mean nothing.
- The monitor is the only place `UART_OVERRUN`, heap stats and Wi-Fi errors are visible.

## Connections

- [[Phase 1 bring-up checklist]] — what to check once it boots
