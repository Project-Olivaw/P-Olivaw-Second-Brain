---
title: 2026-09-05 Embedded rumqttd broker
type: decision
status: stable
tags: [mqtt, hub, decision]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-hub/src/broker.rs]
---
# 2026-09-05 Embedded rumqttd broker

**2026-09-05.** The hub runs its own MQTT broker; EMQX is optional.

## The decision

rumqttd embedded in `olivaw-hub` (feature `broker`, default on): one binary, `cargo run`, no Docker. `--no-broker` plus `[mqtt] host/port` to use EMQX, Mosquitto or a cloud broker.

## Why

Zero-install for the daily loop on the Mac; one process to start; the same hub binary can later run on a VPS. The car speaks MQTT v5 (rust-mqtt), rumqttd serves v5 on 1883 and v3.1.1 on 1884 for old tools.

## What we rejected

EMQX in Docker as the default: heavier, a second process, a web UI we do not need yet. It remains the path for multi-user or cloud deployments — nothing in the hub assumes the embedded broker.

## Connections

- [[Hub pipeline]] — where it sits
