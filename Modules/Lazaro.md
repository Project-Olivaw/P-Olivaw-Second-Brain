---
title: Lazaro
type: module
status: draft
tags: [lazaro, rl, mujoco, esp32-s2, robot]
created: 2026-11-27
updated: 2026-11-27
source: [lazaro/README.md, lazaro/CLAUDE.md]
---
# Lazaro

A 2-servo robot (Lolin S2 Mini, 2× MG90S, GY-6500/GY-91 IMU) that learns to stand up by PPO in
MuJoCo; roadmap project P12. Its own public repo `lazaro/` (sim, firmware, app, hardware, guide).
Built and verified in simulation on 2026-11-27; **not yet run on hardware**.

## Shape
```mermaid
flowchart LR
  P[hardware/params.toml] --> M[MuJoCo + servo/IMU/USB models]
  M --> T[PPO per skill] --> Q[quantise Q12, bit-exact]
  Q --> C[lazaro-core no_std]
  C --> FW[lazaro-fw ESP32-S2]
  C --> S[lazaro-sitl ↔ MuJoCo]
  FW --> A[Expo app / Mac tools]
  S --> A
```
- One JSON-lines protocol on WebSocket, USB and SITL (`docs/protocol.md`).
- `lazaro-core` owns modes, fall detection, auto get-up, safety; tests in `tests/safety.rs`.
- Wi-Fi/USB/HTTP plumbing ported from `sesame-fw` (esp-hal 1.2.2 set).

## Connections
- [[2026-11-27 Fixed-point policies on the S2]] — how policies run on the chip
- [[Every actuator link has a watchdog]] — HIL deadman (250 ms) and lean deadman (1 s)
- [[olivaw-board-esp32]] — the board-crate pattern it follows

## Open questions
- Does the get-up transfer as-is from USB power with clone MG90S? (bench bring-up, `docs/03`)
- `lie_down` / `lean` training quality — see `policies/manifest.toml`.
