---
title: Pin map
type: hardware
status: stable
tags: [pins, esp32]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-board-esp32/src/pins.rs]
---
# Pin map

The source of truth is `olivaw-board-esp32/src/pins.rs`; this note explains the *why*.

| Function | GPIO | Why |
| --- | --- | --- |
| Right motor EN (PWM, LEDC ch0) | 22 | reference wiring (Hands-On-Robotics module 07) |
| Right motor IN1 / IN2 | 16 / 17 | reference wiring |
| Left motor EN (PWM, LEDC ch1) | 23 | reference wiring |
| Left motor IN3 / IN4 | 18 / 19 | reference wiring |
| Battery sense | 34 | ADC1_CH6, input-only; **ADC2 is unusable while Wi-Fi runs** |
| Lidar RX (← C1 TX) | 27 | plain GPIO-matrix pin, no strapping role |
| Lidar TX (→ C1 RX) | 25 | plain GPIO-matrix pin (also DAC1, harmless) |
| Status LED | 2 | onboard LED; a strapping pin, fine as an output |

## Never

- GPIO 6–11: flash.
- GPIO 0 / 5 / 12 / 15: strapping — pulling them at boot changes boot mode or flash voltage.
- GPIO 34–39: input-only; never an output.
- Any ADC2 channel for anything that must read while Wi-Fi is up.

## Connections

- [[Wiring diagram]] — the same pins as a picture
- [[olivaw-board-esp32]] — the crate that owns them
