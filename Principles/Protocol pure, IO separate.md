---
title: Protocol pure, IO separate
type: principle
status: stable
tags: [architecture, protocol]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-lidar CLAUDE.md, olivaw-lidar-pump]
---
# Protocol pure, IO separate

Parsers take bytes and return values; something else reads the bytes.

**Bytes in, typed values out, no I/O in the parser — then wrap it once per transport.**

## Why — what it cost to learn

`olivaw-lidar` was built this way for the Mac, and it is the only reason the ESP32 got a lidar
parser in an afternoon: the `protocol` module compiled unchanged on Xtensa and the pump crate was
tested against the recorded C1 fixture before a single byte crossed a real UART. The same holds for
`olivaw-proto`: the app's TypeScript decoder is checked against the Rust byte fixture.

## Connections

- [[olivaw-lidar-pump]] — the push-style wrapper
- [[olivaw-proto]] — the same rule for our own frames
