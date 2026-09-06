---
title: MQTT topics and payloads
type: system
status: stable
tags: [mqtt, protocol]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-proto/src/topics.rs, olivaw-hub/src/ingest]
---
# MQTT topics and payloads

`olivaw/<car_id>/<channel>`, car id default `car-01` (`config.rs`). The hub subscribes to
`olivaw/+/+` and creates a car the first time it hears one, so nothing is registered anywhere.

| Topic | Direction | Encoding | Rate |
| --- | --- | --- | --- |
| `…/status` | car → hub, retained + last will | `online` / `offline` | on connect / on drop |
| `…/telemetry` | car → hub | JSON of `Telemetry` (serde; `flags` is a number, links are `"Up"` etc.) | 1 Hz |
| `…/scan` | car → hub | postcard of `ScanFrame { seq, t_ms, dropped, points[(angle_q6, dist_q2, quality)] }` | per rotation (~10 Hz, ~3.5 KB) |
| `…/cmd` | hub → car | a drive frame `"l,r"` or a `Control` opcode frame | on demand |

MQTT **v5** on `:1883` (rust-mqtt on the car, rumqttc v5 on the hub). A v3.1.1 listener on `:1884`
exists only for `mosquitto_sub`-style tools. Payload limit 64 KB.

## Units on the wire

Lidar native fixed point: angle in 1/64 degree **clockwise**, distance in 1/4 mm, `0` = no return.
The hub converts once (`olivaw-hub/src/units.rs`) to metres in an x-forward, y-left frame:
`x = r cos a`, `y = −r sin a`. Same convention as `olivaw_lidar::Point::to_cartesian`.

## Connections

- [[olivaw-proto]] — the types
- [[Hub pipeline]] — what happens after ingest
- [[Convert units once at the boundary]] — why the car never touches floats
- [[2026-09-05 Embedded rumqttd broker]] — why the broker lives inside the hub
