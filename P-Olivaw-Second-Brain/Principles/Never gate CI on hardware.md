---
title: Never gate CI on hardware
type: principle
status: stable
tags: [testing, ci]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-lidar CLAUDE.md, olivaw-hub simulator]
---
# Never gate CI on hardware

Every repo has a way to prove itself with nothing plugged in.

**Fixtures, a simulator, replay and cross-compilation checks are the CI; the car is the last test, not the first.**

## Why — what it cost to learn

The whole hub and dashboard were built and demonstrated against the simulator; the firmware links for Xtensa in CI inside Espressif's container. When the car finally arrives on the bench, the only unknowns left are physical: coex, overruns, brown-out — exactly the ones a test could never have answered.

## Connections

- [[Run the hub and dashboard with the simulator]] — the hub's proof
- [[Record and replay a session]] — the SLAM tuning loop
