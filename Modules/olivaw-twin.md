---
title: olivaw-twin
type: module
status: draft
tags: [module, simulation, telemetry, sim-to-real]
created: 2026-12-25
updated: 2026-12-25
source: [olivaw-twin]
---
# olivaw-twin

The shared core for every robot: one physics simulator, one recorder, one kind of file, one viewer.
A real run is laid over a simulated one, and the difference corrects the simulation. No real robot has
been recorded with it yet, so nothing it says about a robot is proven.

## Its pieces

| Piece | What a new robot reuses |
| --- | --- |
| `core/` (Python) | recorder, camera tracker, scenarios, motor and battery models, comparison, calibration, the `twin` command |
| `wire/` (Rust, `no_std`) | telemetry frames that say their own names and units |
| `imu/` (Rust, `no_std`) | the MPU-6500 with one setting and one set of scales for all |
| `viewer/` | 3D, plots, live |

What a robot brings: its numbers with their sources, a model, and its own control code compiled for
the computer.

## What it must never do

Move a robot. The telemetry link has no command for it.

## Where the code lives

`Project-Olivaw/olivaw-twin`. Start with its `docs/01-overview.md`; adding a robot is `docs/07`, using
it for a real product is `docs/08`.

## Connections

- [[2026-12-24 One log for simulation and robot]]: why it is built like this
- [[Simulate, record, correct]]: how to use it
- [[Simulated is not measured]]: the rule that keeps it honest
- [[2026-12-24 Simulation and telemetry build log]]: what happened while building it, trap by trap
- [[Add a new vehicle]]: a new robot gets a model here before it gets printed
