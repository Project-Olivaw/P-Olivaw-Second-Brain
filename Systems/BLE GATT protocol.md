---
title: BLE GATT protocol
type: system
status: stable
tags: [ble, protocol]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-car/src/tasks/ble.rs, olivaw-proto]
---
# BLE GATT protocol

The car advertises as `OLIVAW-CAR` with one custom service plus the standard Battery Service. The
service UUID is the one the Hands-On-Robotics car used, so nRF Connect scripts still work. The phone
requests MTU 185, but every frame fits the default 23-byte MTU on purpose.

| Characteristic | UUID | Props | Payload |
| --- | --- | --- | --- |
| Drive | `12345678-1234-5678-1234-56789abcdef1` | write, write w/o response | ASCII `"<left>,<right>"` per-mille `-1000..=1000`, optional `\n` |
| Telemetry | `…def2` | read, notify (5 Hz) | 19 bytes, little-endian, version byte `1` first |
| Control | `…def3` | write, write w/o response | opcode + payload (below) |
| Battery Level | `0x180F` / `0x2A19` | read, notify (every 5 s) | percent |

## Telemetry v1 layout

`ver u8 · flags u8 · battery_mv u16 · battery_pct u8 · left i16 · right i16 · uptime_s u32 ·
rssi_dbm i8 · lidar u8 · wifi u8 · mqtt u8 · max_duty_permille u16` — 19 bytes. Link bytes:
0 off, 1 starting, 2 up, 3 fault. Flags: `E_STOP 1 · LOW_BATTERY 2 · CRITICAL_BATTERY 4 ·
BLE_CONNECTED 8 · WATCHDOG_STALE 16 · UART_OVERRUN 32`.

The byte fixture `[1, 0x0A, 0xA8, 0x2C, 63, 0x06, 0xFF, 0xE8, 0x03, 0x40, 0xE2, 0x01, 0x00, 0xBD, 2, 1, 0, 0x26, 0x02]`
is asserted in three places: `olivaw-proto` (`layout_is_stable`), the app decoder test and — via
JSON — the hub. Change the layout → bump the version byte → update all three.

## Control opcodes

`0x01` E-stop · `0x02` clear · `0x10/0x11` lidar on/off · `0x20/0x21` uplink on/off ·
`0x30 lo hi` set max duty (u16 LE per-mille).

## Behaviour to rely on

- Disconnect → drive task gets `LinkLost` immediately; motors coast without waiting 500 ms.
- The phone streams zeros while centred; silence means "link dead", not "stop".
- One central at a time.

## Connections

- [[olivaw-proto]] — the encoder/decoder both ends use
- [[Firmware task model]] — the ble task and its neighbours
- [[2026-09-05 BLE GATT over Bluetooth SPP]] — why not the Dabble/SPP path of the original video
- [[2026-09-05 Per-mille text drive frames]] — why the drive frame is ASCII
