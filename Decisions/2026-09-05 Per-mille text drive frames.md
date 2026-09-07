---
title: 2026-09-05 Per-mille text drive frames
type: decision
status: stable
tags: [protocol, ble, decision]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-cli registry comms/cmdvel-protocol]
---
# 2026-09-05 Per-mille text drive frames

**2026-09-05.** Drive commands are ASCII `"<left>,<right>"` in signed per-mille, not a binary struct.

## The decision

Keep the `comms/cmdvel-protocol` component's format (per-mille, optional newline) as the BLE drive frame and the MQTT `cmd` payload; telemetry and scans are binary.

## Why

20 Hz × ≤13 bytes is nothing; the frame is human-typeable in nRF Connect and MQTT tools, which is worth more during bring-up than the bytes saved; and the parser and watchdog already existed and were tested. Per-mille (not the app's old −255..255) because the L298N driver and the kinematics component both speak it.

## What we rejected

A packed binary `{i16, i16}`: fewer bytes, harder to poke at by hand, no existing component.

## Connections

- [[BLE GATT protocol]] · [[olivaw-drive]]
