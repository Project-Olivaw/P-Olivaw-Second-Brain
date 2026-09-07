---
title: Toolchain
type: system
status: stable
tags: [toolchain, rust, expo, versions]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-car/Cargo.toml, olivaw-pilot/package.json]
---
# Toolchain

What is installed, what is pinned, and which pins move together.

## Firmware (Xtensa)

`espup` installs the `esp` toolchain (rust-build 1.97 on 2026-09-05); `espflash 4.5` flashes.
`. ~/export-esp.sh` in every shell. The crate line is pinned **together**:

| Crate | Version | Why this one |
| --- | --- | --- |
| esp-hal | 1.1.2 (`esp32`, `unstable`) | the newest line the published esp-radio supports |
| esp-rtos | 0.3.0 | the scheduler esp-radio requires; replaces esp-hal-embassy |
| esp-radio | 1.0.0-beta.0 (`ble`, + `wifi`, `coex` for uplink) | needs esp-hal ~1.1 |
| trouble-host | 0.6.0 | bt-hci 0.8, same as esp-radio |
| esp-alloc 0.10 · esp-bootloader-esp-idf 0.5 · esp-backtrace 0.19 · esp-println 0.17 | | esp-backtrace pins esp-println |
| embassy-executor 0.10 · embassy-time 0.5 · embassy-sync 0.7 · embassy-net 0.8 | | |
| rust-mqtt 0.5.1 | | MQTT v5, `AllocBuffer` |

Host crates (`olivaw-proto`, `olivaw-drive`, `olivaw-battery`, `olivaw-lidar-pump`) test on plain stable.

## Hub and dashboard

Stable Rust (1.98 today, MSRV 1.88 for `is_multiple_of`); axum 0.8, rumqttd 0.20, rumqttc 0.25,
olivaw-slam (path dep, `serialize`). Dashboard: Vite 8, React 19, Tailwind 4, motion 13, Zustand 5, Vitest 5.

## App

Expo SDK 57 (RN 0.86.3, React 19.2), expo-router 57, reanimated 4.5 + worklets 0.10, gesture-handler 2.32,
react-native-ble-plx 3.5 with its config plugin. Dev builds only (`expo run:ios --device`).

## Connections

- [[2026-09-05 esp-hal 1.1 line, not 1.2]] — the reason the firmware is not on the newest esp-hal
- [[Set up the ESP toolchain]] — the install procedure
