---
title: Record and replay a session
type: playbook
status: stable
tags: [hub, record, replay]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-hub/src/session]
---
# Record and replay a session

Every SLAM change is tuned offline against a recording, never against the live car — the same
discipline `olivaw-slam` uses. A recording is the raw `CarEvent` stream, so replay reproduces
telemetry, scans and status exactly.

## Steps

1. `cargo run --release -- --record house-01.olivawrec` (with the real car, or `--simulate`).
2. Drive; Ctrl-C. A recording cut mid-write is fine — the reader keeps the complete records.
3. `cargo run --release -- --replay house-01.olivawrec` — real time; `--replay-speed 0` — as fast as SLAM can go; `--replay-speed 3` — 3×.
4. Publish it over MQTT as if it were the car (tests the broker path):
   `cargo run --release --example fake_car -- house-01.olivawrec car-01`.
5. Export the map for other tools: `curl -o house.pgm localhost:8080/api/cars/car-01/map.pgm`.

## Traps

- At max speed the worker drops rotations it cannot keep up with (by design); use speed 1–3 for a faithful map.
- Recordings are gitignored (`*.olivawrec`); keep the good ones in `olivaw-hub/data/`.

## Connections

- [[Hub pipeline]] — recorder and replay live there
