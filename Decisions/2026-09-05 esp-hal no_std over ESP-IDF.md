---
title: 2026-09-05 esp-hal no_std over ESP-IDF
type: decision
status: stable
tags: [firmware, esp-hal, decision]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-cli/documentation/06-targets-and-templates.md]
---
# 2026-09-05 esp-hal no_std over ESP-IDF

**2026-09-05.** Firmware is bare-metal Rust on esp-hal + Embassy, not std Rust on ESP-IDF.

## The decision

`no_std`, esp-hal 1.x, Embassy tasks on esp-rtos, TrouBLE for BLE, esp-radio for Wi-Fi, rust-mqtt for MQTT.

## Why

It is already the house decision in `olivaw-cli` (its ESP32 template is esp-hal). It is pure Rust with no CMake/Python/IDF download, iterates in seconds, and — decisively — it is what lets `olivaw-lidar`'s `protocol` core and every other `no_std` crate run unchanged on the car. Espressif calls esp-hal 1.0 its first stable vendor-backed Rust SDK.

## What we rejected

ESP-IDF via `esp-idf-hal`/`esp32-nimble`: mature and battle-tested for BLE+Wi-Fi coex, but a gigabyte toolchain, slow builds, C linkage, and a std world that would have made the shared crates `std`-shaped. Arduino/C++ (the original video): not the point of the project.

## Connections

- [[Toolchain]] — what this pins
- [[2026-09-05 esp-hal 1.1 line, not 1.2]] — the version consequence
