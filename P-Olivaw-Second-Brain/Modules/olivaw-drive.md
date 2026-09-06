---
title: olivaw-drive
type: module
status: stable
tags: [module, motors, no-std]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-drive]
---
# olivaw-drive

The drive pipeline as pure data: `"<l>,<r>"` frames, 500 ms watchdog, E-stop latch, battery inhibit,
governor (duty cap), slew limiter, a `Motors` trait, and an L298N driver generic over
`embedded-hal 1.0`. Vendors three `olivaw-cli` registry components (cmdvel, differential-drive,
l298n) — the registry is the upstream for fixes.

## What a new vehicle reuses

`DriveController` (watchdog/E-stop/inhibit/cap/slew) and the `Motors` trait for any two-sided
ground robot; `DifferentialDrive` for (v, ω) → wheels when a planner arrives.

## What it must replace

`L298n` for a different driver (TB6612, ESCs) by implementing `Motors`. A drone replaces the whole
mixer, not the controller shell — the watchdog/E-stop story is identical.

## Where the code lives

`Project-Olivaw/olivaw-fw/olivaw-drive/src/{controller,governor,slew,motors,l298n,cmdvel,kinematics}.rs`

## Connections

- [[Every actuator link has a watchdog]] — the rule this crate embodies
- [[Cap duty on a 3S pack]] — why the governor defaults to 550 ‰
