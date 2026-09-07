---
title: Hub pipeline
type: system
status: stable
tags: [hub, slam, mqtt, api]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-hub/src]
---
# Hub pipeline

One Rust binary. Every event source — MQTT, a replayed recording, the simulator — feeds the same
`pipeline`, so whatever works with the simulator works with the car.

```mermaid
flowchart LR
  MQ[MQTT ingest<br/>rumqttc v5] --> P
  RP[replay .olivawrec] --> P
  SIM[simulator<br/>room + ray-cast] --> P
  P[pipeline<br/>tokio task] --> ST[state<br/>per-car snapshot]
  P --> REC[recorder]
  P -- latest-frame mailbox --> W[SLAM worker thread<br/>olivaw-slam]
  W -- pose, scan, map PNG --> P
  ST --> HTTP[/api/cars · map.png · cmd/]
  P -- broadcast --> WS[/ws events/]
  W -. --rerun .-> RR[rerun viewer]
```

## The pieces

- **Broker** (`broker.rs`): embedded rumqttd, v5 `:1883`, v4 `:1884`. `--no-broker` to use EMQX/Mosquitto.
- **Ingest** (`ingest/`): decodes topics into `CarEvent { car, at_ms, kind }`; unknown or malformed payloads are logged and dropped.
- **Pipeline** (`pipeline.rs`): updates snapshots, records, fans out `WsEvent`s, and hands scans to the car's worker.
- **SLAM worker** (`slam/worker.rs`): a thread per car with a *latest-frame mailbox* — a busy worker drops old rotations rather than queueing (30 ms/scan vs 100 ms scan period, so it rarely does). Every 10th scan it renders the grid to a PNG (`slam/map_png.rs`).
- **API** (`api/`): REST snapshots + map images, `POST …/cmd` republished to `olivaw/<car>/cmd`, `/ws` streams `hello, status, telemetry, pose, scan, map, stats`.
- **Sessions** (`session/`): `--record` writes `[u32 len][postcard(CarEvent)]` records; `--replay` paces them by timestamp (`--replay-speed 0` = max). A file cut mid-write is tolerated.
- **Simulator** (`sim/room.rs`): a 7×5 m room with boxes, a scripted loop, 500 ray-cast beams with noise, telemetry with a draining pack.

## Numbers observed with the simulator

Scan match ≈ 30 ms; map PNG ≈ 9 KB for a 600×600 grid; WebSocket ≈ 10 pose + 10 scan + 1 map + 1 stats events per second per car.

## Connections

- [[Hub ingest and SLAM worker]] — the reusable parts for a second vehicle type
- [[Record and replay a session]] — the procedure
- [[Run the hub and dashboard with the simulator]] — the no-hardware check
- [[2026-09-05 React dashboard plus rerun]] — why both viewers exist
