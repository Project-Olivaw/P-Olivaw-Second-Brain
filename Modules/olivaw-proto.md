---
title: olivaw-proto
type: module
status: stable
tags: [module, protocol, no-std]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-proto]
---
# olivaw-proto

One definition of every message: BLE telemetry (packed 19 bytes) and control opcodes, MQTT scan
frames (postcard) and topic layout, link-state enum. `no_std`, no allocator, host-tested, used
verbatim by the firmware and the hub; mirrored by hand in TypeScript with the same byte fixture.

## What a new vehicle reuses

Everything. A drone publishes the same `Telemetry` (its `left/right` become whatever two numbers
matter, or you add a versioned frame), the same topics with a new `car_id`, the same `Control` opcodes.

## What it must replace

Nothing — extend with a new frame version rather than editing v1; readers ignore trailing bytes.

## Where the code lives

`Project-Olivaw/olivaw-fw/olivaw-proto/src/{telemetry,control,scan_frame,topics,status}.rs`

## Connections

- [[BLE GATT protocol]] · [[MQTT topics and payloads]] — the two contracts it implements
