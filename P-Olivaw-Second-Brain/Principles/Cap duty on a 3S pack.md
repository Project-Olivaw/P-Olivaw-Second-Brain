---
title: Cap duty on a 3S pack
type: principle
status: stable
tags: [power, motors]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-car/src/config.rs]
---
# Cap duty on a 3S pack

6 V motors on a 12.6 V pack need a duty cap, and the cap must be a setting, not a constant in a task.

**Default 550 ‰ on 3S; changeable at runtime by opcode; never silently 1000.**

## Why — what it cost to learn

TT motors are 3–6 V. Through the L298N's ~2 V drop a full 3S pack still puts 10.6 V on them: fast, hot, short-lived, and a stall pulls enough current to brown-out the ESP32. The governor scales both sides so steering feel is unchanged, and the cap shows in telemetry so nobody wonders why the car is 'slow'.

## Connections

- [[Power and the 3S pack]] — the numbers
- [[olivaw-drive]] — the governor
