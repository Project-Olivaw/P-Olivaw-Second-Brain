---
title: 2026-09-05 BLE GATT over Bluetooth SPP
type: decision
status: stable
tags: [ble, decision]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-car/src/tasks/ble.rs]
---
# 2026-09-05 BLE GATT over Bluetooth SPP

**2026-09-05.** The phone talks BLE GATT, not Bluetooth Classic SPP / Dabble as in the original video.

## The decision

A GATT peripheral with a write-without-response drive characteristic, a notify telemetry characteristic, a control characteristic and the standard Battery Service.

## Why

iPhones cannot do Classic SPP at all; react-native-ble-plx (already used in Hands-On-Robotics) is BLE-only; GATT gives us telemetry *back* (battery, flags, RSSI) which SPP would have made ad hoc; and the OS shows the Battery Service natively.

## What we rejected

Bluetooth Classic SPP (Android-only, no telemetry contract). Wi-Fi WebSocket control (works, but needs the network up before you can drive — BLE is the always-on link, Wi-Fi is the data uplink).

## Connections

- [[BLE GATT protocol]] — the contract
