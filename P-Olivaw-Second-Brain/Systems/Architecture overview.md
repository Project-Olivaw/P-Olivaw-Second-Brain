---
title: Architecture overview
type: system
status: stable
tags: [architecture, mqtt, ble, slam]
created: 2026-09-05
updated: 2026-09-05
source: [all repos]
---
# Architecture overview

Everything that is not the ESP32 runs on the Mac today; the hub is one binary, so moving it to a
VPS or reaching it through Tailscale is a config change (`mqtt.host` in the car's `secrets.toml`),
not a code change. SLAM runs on the hub, never on the car: the car only moves, senses and ships bytes.

```mermaid
flowchart LR
  subgraph phone[olivaw-pilot · Expo]
    UI[Garage → Drive<br/>joystick · E-stop · telemetry]
  end
  subgraph car[ESP32-WROOM-32D · olivaw-car]
    BLE[ble task]
    DRV[drive task<br/>watchdog · cap · slew]
    BAT[battery task]
    LID[lidar task]
    NET[wifi + mqtt tasks]
    L298[L298N] --> M[(2× TT motors)]
    C1[(RPLIDAR C1)]
  end
  subgraph hub[olivaw-hub · Rust]
    BRK[rumqttd :1883]
    ING[ingest]
    SLAM[SLAM worker per car]
    API[axum :8080 · /api · /ws]
    REC[record · replay · simulate]
  end
  subgraph web[olivaw-dashboard]
    MAP[canvas map + cards]
  end
  UI -- BLE GATT --> BLE --> DRV --> L298
  BAT --> BLE
  C1 -- UART 460800 --> LID --> NET
  NET -- MQTT scan/telemetry --> BRK --> ING --> SLAM --> API -- WebSocket --> MAP
  ING --> REC
```

## Who owns what

| Box | Repo | Language |
| --- | --- | --- |
| phone | `olivaw-pilot` | TypeScript / Expo |
| car | `olivaw-fw` (`olivaw-car` + the `no_std` crates) | Rust, esp-hal |
| lidar parsing | `olivaw-lidar` (protocol core) + `olivaw-lidar-pump` | Rust, `no_std` |
| SLAM | `olivaw-slam` used by `olivaw-hub` | Rust |
| hub | `olivaw-hub` | Rust, tokio |
| dashboard | `olivaw-dashboard` | TypeScript / React |

The contracts between boxes are in exactly two notes: [[BLE GATT protocol]] and
[[MQTT topics and payloads]]; both are implemented once, in [[olivaw-proto]].

## Connections

- [[Firmware task model]] — inside the car box
- [[Hub pipeline]] — inside the hub box
- [[Dashboard data flow]] — inside the web box
- [[Roadmap]] — which boxes are verified on hardware
