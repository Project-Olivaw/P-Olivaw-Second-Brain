---
title: Hub ingest and SLAM worker
type: module
status: stable
tags: [module, hub, slam]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-hub/src/{ingest,slam,pipeline}.rs]
---
# Hub ingest and SLAM worker

`ingest::CarEvent` is the hub's internal event; MQTT, replay and the simulator all produce it.
`slam::worker::SlamWorker` is a thread per car around `olivaw_slam::Slam` with a latest-frame
mailbox (drop-oldest) that reports poses, decimated scans in the map frame and PNG map snapshots.

## What a new vehicle reuses

All of it. A second car is just a second `car_id`. A Jetson camera adds an `EventKind` variant and
a new `WsEvent`; the worker and API are untouched.

## What it must replace

A 3D lidar or a drone needs a different SLAM worker (the mailbox pattern stays).

## Where the code lives

`Project-Olivaw/olivaw-hub/src/{ingest/mod.rs,slam/worker.rs,slam/map_png.rs,pipeline.rs,units.rs}`

## Connections

- [[Hub pipeline]] — the whole flow
- [[Roadmap]] — the odometry-prior extension this worker would gain
