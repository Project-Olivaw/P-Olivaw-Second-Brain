---
title: 2026-09-05 One repo per piece
type: decision
status: stable
tags: [repos, process, decision]
created: 2026-09-05
updated: 2026-09-05
source: [Project-Olivaw org layout]
---
# 2026-09-05 One repo per piece

**2026-09-05.** Each deliverable is its own repository under the Project-Olivaw org, like the existing three.

## The decision

`olivaw-fw` (a Cargo workspace of small crates), `olivaw-hub`, `olivaw-dashboard`, `olivaw-pilot`, plus this vault. Cross-repo path dependencies (`../olivaw-slam`, `../olivaw-fw/olivaw-proto`) are checked out side by side; CI clones the siblings.

## Why

Matches `olivaw-lidar` / `olivaw-slam` / `olivaw-cli`; each piece has its own toolchain, CI and release cadence (Xtensa vs stable Rust vs pnpm); the firmware workspace still keeps its six crates together because they version together.

## What we rejected

One monorepo: simpler clone, but one CI matrix mixing espup, Expo and Node, and one version number for things that change at different speeds.

## Connections

- [[Home]] — the repo table
