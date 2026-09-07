---
title: Wiring diagram
type: hardware
status: stable
tags: [wiring, diagram]
created: 2026-09-05
updated: 2026-09-05
source: [Pin map, BOM]
---
# Wiring diagram

Prose source of truth: [[Pin map]] and [[Power and the 3S pack]]. This is the picture.

```mermaid
flowchart TB
  BATT[3S LiPo 11.1 V<br/>XT60 · cell alarm on balance lead] --> SW[power switch]
  SW --> CAP[≥1000 µF] --> L298VIN[L298N +12V in]
  SW --> BUCK[buck → 5.0 V ≥ 2 A]
  BUCK --> ESPVIN[ESP32 VIN / 5V pin]
  BUCK --> L298_5V[L298N +5V logic<br/>5V-EN jumper REMOVED]
  BUCK --> C1VCC[RPLIDAR C1 5 V]
  SW --> R1[100 kΩ] --> NODE((node)) --> R2[22 kΩ] --> GND
  NODE --> C[100 nF] --> GND
  NODE --> GPIO34
  ESP[ESP32-WROOM-32D] -->|GPIO22 ENA · 16 IN1 · 17 IN2| RIGHT[L298N OUT1/2]
  ESP -->|GPIO23 ENB · 18 IN3 · 19 IN4| LEFT[L298N OUT3/4]
  RIGHT --> MR[(right motor)]
  LEFT --> ML[(left motor)]
  C1[(RPLIDAR C1)] -->|C1 TX → GPIO27| ESP
  ESP -->|GPIO25 → C1 RX| C1
  GND[common ground: battery · buck · L298N · ESP · C1]
```

## Checks before power

1. Continuity from battery − to ESP GND, L298N GND, C1 GND, buck GND.
2. Buck output measured at **5.0 V** with nothing attached, then with the ESP32 attached.
3. Divider node reads **≈ 0.18 × pack voltage** (12.6 V → 2.27 V).
4. L298N 5V-EN jumper is off; its +5 V pin is fed from the buck.

## Connections

- [[Phase 1 bring-up checklist]] — what to do after the wiring passes
