---
title: olivaw-battery
type: module
status: stable
tags: [module, battery, no-std]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-battery]
---
# olivaw-battery

Integer-only battery maths: `Divider` (resistor ratio), `AdcModel` (two-point raw → mV),
`cell_percent` / `pack_percent` (LiPo open-circuit table), `BatteryMonitor` (Ok/Low/Critical with
debounce and hysteresis). Zero dependencies, `no_std`, host-tested.

## What a new vehicle reuses

All of it. A 4S drone changes `BATTERY_CELLS`, the divider resistors and `MonitorConfig` thresholds
in its `config.rs`; a 2S rover likewise. The curve is per cell, so it does not change.

## What it must replace

Only the `AdcModel` calibration points, once per board, measured with a multimeter.

## Where the code lives

`Project-Olivaw/olivaw-fw/olivaw-battery/src/{divider,model,curve,monitor}.rs`

## Connections

- [[Power and the 3S pack]] — the numbers this crate is configured with
