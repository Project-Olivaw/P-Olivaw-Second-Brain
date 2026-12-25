---
title: One log for simulation and robot
type: decision
status: stable
tags: [simulation, telemetry, sim-to-real]
created: 2026-12-24
updated: 2026-12-25
source: [olivaw-twin]
---
# One log for simulation and robot

Every robot already had its own simulator, and every simulator had its own log: JSON lines, `.npz`,
postcard, a 19-byte frame. No run of one could be laid over another, so nothing could be calibrated.
From today a simulated run and a real run are the **same kind of file**, with the same channel names
and the same units. The shared code lives in one repo, `olivaw-twin`.

## What was decided

1. **File on disk: MCAP**, an open container. We do not invent a container; any professional tool
   can open our runs without our software.
2. **Our own software around it**: recorder, viewer, comparison, calibration. Small on purpose.
3. **On the wire from a microcontroller: our own frames** (`olivaw-wire`, `no_std`, integers only).
   They describe themselves, so the Mac needs no table per robot. Text logs share the same cable.
4. **The telemetry link only reads.** It has no command that moves a robot. Moving a robot stays in
   the path that has the watchdog and the emergency stop.
5. **Firmware in the loop where it exists.** The simulator runs the robot's own control code, not a
   copy of it.
6. **Parameters come from `hardware/params.toml`** of each robot. What only the simulation needs is in
   `olivaw-twin`, each number with its source. A calibrated number names the run that proved it.
7. **No reinforcement learning for now.** A policy is any function from observations to commands, so
   a learned one can take the same place later, as in [[Lazaro]].

## Why not

- Rerun as the base: a good viewer, but it is a large program for what we need today. It opens MCAP,
  so the door stays open.
- One simulator per repo, as before: five copies of the same motor model, and none calibrated.

## Connections

- [[Protocol pure, IO separate]]: the wire crate has no IO in it.
- [[Convert units once at the boundary]]: scaled integers on the wire, SI units on the Mac.
- [[Every actuator link has a watchdog]]: the reason telemetry carries no motion command.
- [[olivaw-twin]]: what came out of it.
