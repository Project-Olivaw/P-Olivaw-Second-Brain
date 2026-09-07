---
title: RPLIDAR C1 notes
type: hardware
status: stable
tags: [lidar, rplidar, uart]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-lidar/documentation, olivaw-lidar-pump]
---
# RPLIDAR C1 notes

5 V, 3.3 V-TTL UART at **460800 8N1**, ~5000 samples/s at 10 Hz (≈ 500 points per rotation),
12 m range. The motor is internal and starts with `SCAN` — there is no PWM pin to drive, unlike the
A-series; `SetMotorPwm` is a no-op for it.

## The cable (XH2.54-5P, from the lead's own colours)

| Wire | Pin | Goes to |
| --- | --- | --- |
| red | VCC | 5 V rail from the buck (not the L298N 5V pin) |
| yellow | TX (lidar → you) | ESP32 **GPIO27** (UART1 RX) |
| green | RX (you → lidar) | ESP32 **GPIO25** (UART1 TX) |
| black | GND | common ground |
| (5th) | MOTOCTL | unused on the C1, leave open |

3.3 V TTL on both sides, no level shifter. Spin-up pulls ~0.5 A for a second; put 470–1000 µF
across VCC/GND at the lidar plug.

## The stream

`0xA5 0x20` (SCAN) → a 7-byte response descriptor → endless 5-byte nodes
(`[quality:6][!S][S] · [angle_low:7][C=1] · angle_high · dist_low · dist_high`). `S` marks a new
rotation. `olivaw-lidar`'s `protocol` module parses fixed arrays; `olivaw-lidar-pump` turns a
byte stream into rotations with one-byte resync on garbage.

## On the ESP32

- 128-byte RX FIFO, no DMA: at 25 KB/s it fills in ~5 ms. The UART is configured with a 64-byte
  threshold and a 4-symbol idle timeout, and the reader pulls 256-byte chunks.
- Overruns show up as `RxError::FifoOverflowed` → `UART_OVERRUN` flag + `uart_overruns` counter.
  If they appear under Wi-Fi load, move the `read_async → Pipe` copy into an
  `esp_rtos::embassy::InterruptExecutor` (software interrupt 2) — documented in `tasks/lidar.rs`.
- The USB-serial adapter that ships with the C1 is not needed on the car: wire TX/RX straight to the ESP32.

## On the hub

Angles are clockwise degrees; the hub negates y when converting. A rotation is ~3.5 KB as postcard.

## Connections

- [[olivaw-lidar-pump]] — the module
- [[MQTT topics and payloads]] — how rotations travel
