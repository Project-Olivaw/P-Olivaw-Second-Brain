---
title: Small crates, small files
type: principle
status: stable
tags: [architecture, rust]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw layout]
---
# Small crates, small files

The firmware is six crates and every file is under ~300 lines; the four crates with logic never touch hardware.

**Logic lives in host-testable crates; hardware crates only wire; a task file does one thing.**

## Why — what it cost to learn

The original Arduino car is one file. It works until you add a lidar, a radio and a battery monitor, and then every change risks every feature and nothing can be tested without the car on the bench. Splitting proto/drive/battery/pump out meant 66 tests ran green on the Mac before the Xtensa toolchain was even installed, and the ESP32 crates compiled first try except for API names.

## Connections

- [[olivaw-board-esp32]] — the crate that exists only to keep hardware out of the others
- [[Never gate CI on hardware]] — what the split buys
