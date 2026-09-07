---
title: Run the hub and dashboard with the simulator
type: playbook
status: stable
tags: [hub, dashboard, simulator]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-hub/README.md, olivaw-dashboard/README.md]
---
# Run the hub and dashboard with the simulator

The no-hardware check of everything downstream of the car. Five minutes.

## Steps

1. `cd olivaw-dashboard && pnpm install && pnpm build` — the hub serves `dist/` at `/`.
2. `cd ../olivaw-hub && cargo run --release -- --simulate` (add `--record demo.olivawrec` to keep it).
3. Open <http://localhost:8080>. Expect within ten seconds: `hub connected`, `sim-01 online`, a map
   forming from the room corner, the car gliding along the orange trail, 10 Hz scan rate, ~30 ms match.
4. `curl localhost:8080/api/cars | jq '.[0].pose'` and `curl -o map.png localhost:8080/api/cars/sim-01/map.png`.
5. Dashboard development: `pnpm dev` in `olivaw-dashboard` proxies `/api` and `/ws` to `:8080`.
6. **A real C1 on the Mac's USB, no ESP32 needed:** `cargo run --release -- --lidar` (auto-detects the
   CP210x adapter; `--lidar /dev/cu.usbserial-XXXX` to pick one). It appears as `mac-lidar`; carry the
   laptop + lidar around to build a map. Do not wire the lidar's TX/RX to the ESP32 at the same time.
7. Rerun instead: `cargo run --release --features rerun -- --simulate --rerun`.

## Traps

- No dashboard at `/`? The hub logs `serving dashboard from …` only when `dist/index.html` exists; otherwise a plain page explains.
- Port 1883 busy (another broker): `--no-broker` and point `[mqtt]` at it, or change `[broker]` in `hub.toml`.

## Connections

- [[Hub pipeline]] — what you are exercising
- [[Record and replay a session]] — the next step
