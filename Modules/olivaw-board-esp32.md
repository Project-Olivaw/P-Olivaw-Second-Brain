---
title: olivaw-board-esp32
type: module
status: stable
tags: [module, esp32, board]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-board-esp32]
---
# olivaw-board-esp32

The HAL on top of the HAL: the pin map and `Board::init(Peripherals)` returning typed parts —
`CarMotors` (LEDC 1 kHz 8-bit + L298N), `BatteryAdc` (ADC1 GPIO34), the status LED, the lidar
UART (feature), and the untouched radio/timer peripherals for the binary to give to esp-rtos and
esp-radio. No policy: no rates, no caps, no watchdog.

## What a new vehicle reuses

The shape. Another ESP32 vehicle copies the crate and changes `pins.rs`; the firmware tasks keep
compiling because they only see `CarMotors`, `BatteryAdc`, `Uart`.

## What it must replace

Everything inside, per board. A non-ESP board (RP2040, STM32) writes its own `olivaw-board-*` with
the same public types.

## Where the code lives

`Project-Olivaw/olivaw-fw/olivaw-board-esp32/src/{pins,board,motors,battery,lidar_uart,led}.rs`

## Connections

- [[Pin map]] — the wiring it encodes
- [[Small crates, small files]] — why hardware and logic are separate crates
