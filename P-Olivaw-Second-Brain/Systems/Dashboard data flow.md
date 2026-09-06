---
title: Dashboard data flow
type: system
status: stable
tags: [dashboard, react, websocket]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-dashboard/src]
---
# Dashboard data flow

`/ws` → `lib/ws.ts` (reconnecting) → `store/fleet.ts` (Zustand) → components. The canvas map
does **not** re-render React per frame: its `requestAnimationFrame` loop reads
`useFleet.getState()` directly, interpolates the car towards the latest pose (`logic/interp.ts`)
and draws the occupancy PNG, the decimated scan, the trajectory and the car marker.

## Coordinates

World is metres, x right, y up (the SLAM frame). `logic/transform.ts` maps world ↔ screen for a
`View { cx, cy, scale }`; zoom keeps the world point under the cursor fixed; the map PNG's top-left
is at `(origin.x, origin.y + height × resolution)` and it is drawn `width × resolution × scale` wide.

## What each card reads

| Card | Source events |
| --- | --- |
| Vehicle card (battery arc, RSSI bars, duty bars, link pills, flags) | `telemetry`, `status` |
| SLAM card | `pose` (keyframes, loops), `map` (version, grid size), `stats` |
| Metric tiles + sparklines | ring buffers filled by `telemetry`, `pose.match_ms`, `stats.scan_hz` |
| Activity timeline | flag transitions in `telemetry`, loop-closure increments in `pose`, `status` changes |
| Commands | `POST /api/cars/{id}/cmd` |

## Connections

- [[Hub pipeline]] — the producer
- [[olivaw-proto]] — the `Telemetry` shape mirrored in `lib/types.ts`
