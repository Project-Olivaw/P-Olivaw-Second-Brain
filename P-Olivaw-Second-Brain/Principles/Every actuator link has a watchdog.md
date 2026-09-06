---
title: Every actuator link has a watchdog
type: principle
status: stable
tags: [safety, drive]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-drive/src/controller.rs]
---
# Every actuator link has a watchdog

Nothing that moves keeps moving on a stale command.

**500 ms without a fresh frame → coast; link drop → coast now; E-stop latches; and the phone keeps sending zeros so silence is unambiguous.**

## Why — what it cost to learn

A dropped radio link with the last command still applied is how RC cars end up under the sofa or down the stairs. The reference firmware had the 500 ms rule; we added the immediate `LinkLost` on BLE disconnect, the latched E-stop, and the app's rule that it streams zeros while idle and stops streaming when backgrounded — so the car's silence detector is the safety, not the app's good behaviour.

## Connections

- [[olivaw-drive]] — the implementation
- [[BLE GATT protocol]] — the streaming rule on the phone side
