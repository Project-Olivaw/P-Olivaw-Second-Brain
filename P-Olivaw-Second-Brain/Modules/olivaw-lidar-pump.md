---
title: olivaw-lidar-pump
type: module
status: stable
tags: [module, lidar, no-std]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-lidar-pump]
---
# olivaw-lidar-pump

The push-style RPLIDAR parser for microcontrollers: `Pump::push_byte` (descriptor, then 5-byte
nodes, one-byte resync, counters) and `FrameAssembler` (nodes → `ScanFrame` per rotation, leading
partial rotation dropped, overflow counted). Built on `olivaw-lidar`'s `protocol` module with
`default-features = false`; tested against the C1 byte fixture in that repo.

## What a new vehicle reuses

Any RPLIDAR on any UART, any MCU: feed bytes, get rotations.

## What it must replace

Nothing for A1/A2 (same standard scan); express scan for A3/S-series is future work in `olivaw-lidar`.

## Where the code lives

`Project-Olivaw/olivaw-fw/olivaw-lidar-pump/src/{pump,frame,commands}.rs`

## Connections

- [[RPLIDAR C1 notes]] — the device behaviour it assumes
- [[Protocol pure, I/O separate]] — why parsing has no UART in it
