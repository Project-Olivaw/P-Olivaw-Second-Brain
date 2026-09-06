---
title: 2026-09-05 React dashboard plus rerun
type: decision
status: stable
tags: [dashboard, rerun, decision]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-dashboard, olivaw-hub/src/viz]
---
# 2026-09-05 React dashboard plus rerun

**2026-09-05.** Two viewers on purpose: a React dashboard for operating, rerun for engineering.

## The decision

`olivaw-dashboard` (Vite + React + canvas) is the product view served by the hub; `--rerun` streams the same scans/trajectory/map to the rerun viewer using `olivaw-slam`'s existing `log_to_rerun`.

## Why

The dashboard is what a person watching the car wants (battery, link, map, commands, animation); rerun is what a person debugging SLAM wants (time scrubbing, entity paths, the same visuals `olivaw-slam` already logs). Building SLAM debugging into the dashboard would have been a worse rerun; building operations into rerun would have been a worse dashboard.

## What we rejected

rerun-only (WASM viewer embedded in a page): fine for engineering, no room for the product UI. Dashboard-only: loses the offline SLAM tooling the older repos already standardised on.

## Connections

- [[Dashboard data flow]] · [[Hub pipeline]]
