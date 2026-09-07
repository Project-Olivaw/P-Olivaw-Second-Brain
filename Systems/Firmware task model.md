---
title: Firmware task model
type: system
status: stable
tags: [firmware, embassy, esp32]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-car/src]
---
# Firmware task model

The car runs one Embassy task per concern on the `esp-rtos` scheduler (which esp-radio needs).
Tasks own their hardware and talk only through `shared.rs`; `main.rs` only initialises and spawns.
Every number lives in `config.rs`.

```mermaid
sequenceDiagram
  participant P as phone (BLE)
  participant B as ble task
  participant D as drive task (50 Hz)
  participant M as L298N
  participant T as telemetry task (5 Hz)
  P->>B: write "300,300\n"
  B->>D: DRIVE_CMD.signal(cmd)
  loop every 20 ms
    D->>D: watchdog → E-stop? → inhibit? → governor → slew
    D->>M: set(left,right) | brake
    D->>T: STATE.left/right/flags
  end
  T-->>B: TELEMETRY watch (19 bytes)
  B-->>P: notify telemetry, battery level
  Note over D: no frame for 500 ms → coast
```

## The tasks

| Task | Owns | Period | Talks via |
| --- | --- | --- | --- |
| `ble` | TrouBLE GATT server | event-driven | `DRIVE_CMD` signal, `control::dispatch`, `TELEMETRY` watch |
| `drive` | motors | 20 ms | `DRIVE_EVENTS` channel (E-stop, clear, cap, link lost, inhibit) |
| `battery` | ADC1 | 500 ms | `STATE`, `DRIVE_EVENTS::Inhibit` on critical |
| `telemetry` | — | 200 ms | snapshots `STATE` → `TELEMETRY` |
| `status_led` | GPIO2 | pattern | reads `STATE.flags` |
| `lidar` (feature) | UART1 | byte-driven | `LIDAR_CTL` signal in, `SCANS` channel out (drop-oldest) |
| `wifi` + `mqtt` (feature) | radio | event-driven | `TELEMETRY`, `SCANS`, `UPLINK_CTL`; `cmd` topic → `DRIVE_CMD` / dispatch |

## Safety, in order of who wins

1. Battery critical → `Inhibit(true)` → coast, keep listening.
2. E-stop (BLE control, MQTT cmd or dashboard) → brake, latched until `Clear`.
3. Watchdog: 500 ms without a frame → coast. BLE disconnect trips it immediately.
4. Governor: duty cap (default 550 ‰) scales both sides so the arc survives.
5. Slew: ≤ 60 ‰ per tick, so a stall spike cannot brown-out the 5 V rail.

## Traps already paid for

- `embassy-executor 0.10`: the task constructor returns `Result<SpawnToken>`; `must_spawn` is gone.
- `esp-radio` blobs need `-Wl,-Tlinkall.x` in `rustflags` or you get hundreds of "dangerous relocation" lines and undefined `_rtc_*` symbols.
- `esp-println` must stay on 0.17 because `esp-backtrace 0.19` pins it.
- TrouBLE treats `[u8; N]` values as variable-length (0..=N), so short ASCII drive frames are accepted as-is.

## Connections

- [[olivaw-drive]] — the pipeline the drive task runs
- [[BLE GATT protocol]] — what the ble task exposes
- [[Toolchain]] — the crate versions this depends on
- [[Add a sensor task to the firmware]] — how to add a seventh task
