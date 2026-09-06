---
title: Convert units once at the boundary
type: principle
status: stable
tags: [units, slam]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-hub/src/units.rs, olivaw-slam lib docs]
---
# Convert units once at the boundary

Wire units are fixed (mV, per-mille, Q6 degrees, Q2 mm); metres and radians exist only past one named function.

**Fixed-point on the wire, floats after exactly one conversion function, documented on every pub fn.**

## Why — what it cost to learn

The lidar reports clockwise degrees ×64 and mm ×4; SLAM wants metres, radians, counter-clockwise, y-left. Doing that in two places produced a mirrored map once in `olivaw-lidar`'s history. `olivaw-hub/src/units.rs` is now the only place — and its test pins the sign of y.

## Connections

- [[MQTT topics and payloads]] — the units on the wire
- [[Hub ingest and SLAM worker]] — where the conversion sits
