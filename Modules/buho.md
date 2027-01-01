---
title: buho
type: module
status: draft
tags: [module, robot, desk, sdk, usb]
created: 2026-12-25
updated: 2027-01-01
source: [buho]
---
# buho

B.U.H.O., Bench-top USB Head by Olivaw: a desk owl with two servos and two small displays as eyes. Programs
tell it what happened (working, needs you, done, failed, message) and it decides how that looks. Designed and
simulated on 2026-12-25; nothing is printed, flashed or measured yet.

## Its pieces

| Piece | What another project can reuse |
| --- | --- |
| `crates/buho-proto`, `buho-core` (Rust, `no_std`) | messages and behaviour, the same code in the firmware, the daemon and the simulator |
| `crates/buho` | a small daemon that owns the serial port, so that many programs can share one robot |
| `sdk/` | TypeScript and Python, without dependencies |
| `integrations/` | Claude Code, the number on a Mac app's icon, GitHub Actions, timers |

## What it taught us

- **A simulator first makes a robot usable before it is printed.** The daemon does not know which one it talks to.
- **Report meaning, not angles.** A program that says "needs you" still works when the body changes.
- **Localhost is not private.** Any web page can call it: a token in a file, and Host and Origin checked.
- **Two SSD1306 modules share one address.** Give each its own I2C bus.
- **`lsappinfo -only StatusLabel` prints nothing on macOS 27.3.** `-long` has the badge number.
- **Claude Code reports that it asks for permission, not that you gave it.** The owl keeps asking until the command
  ends or it is patted.
- **One software, several bodies.** A smaller robot with one display and one servo runs the same code, built with
  its own numbers: [[2027-01-01 One desk software, several bodies]].
- **Rename early, then rebuild.** The STEP file and the PDF keep the old name inside until they are made again.

## Where the code lives

`Project-Olivaw/buho`. Start with `docs/spec.md`.

## Connections

- [[Home]]: the map
- [[Simulated is not measured]]: why every page of it says what was only calculated
- [[Document and film a robot]]: how its manual was made
