---
title: BOM
type: hardware
status: stable
tags: [bom, parts]
created: 2026-09-05
updated: 2026-12-25
source: [user's bench, un0038998/ESP32_Bluetooth_Car]
---
# BOM

What is on the bench today and what each part is for. Prices and vendors are deliberately absent —
they go stale; the roles do not.

| Part | Role | Notes |
| --- | --- | --- |
| ESP32-WROOM-32D DevKit V1 (30-pin) | brain, BLE + Wi-Fi | Xtensa → `espup`; classic ESP32, not S3/C3 |
| L298N dual H-bridge module | motor driver | remove the 5V-EN jumper at 3S, feed its +5 V from the buck |
| 2× yellow TT gearmotors (3–6 V) | drive | no encoders → scan-matching-only odometry |
| 3S LiPo 11.1 V 3300 mAh + XT60 | power | cell alarm on the balance lead, always |
| Buck converter → 5.0 V, ≥ 2 A | 5 V rail for ESP32 + lidar | the L298N's onboard regulator is too weak for the C1 |
| Resistors 100 kΩ + 22 kΩ, 100 nF | battery divider | 12.6 V → 2.27 V at GPIO34 |
| ≥ 1000 µF electrolytic | at the L298N supply | stall spikes otherwise sag the rail |
| RPLIDAR C1 (5 V, UART 460800) | lidar | XH2.54 5-pin: 5V, GND, TX, RX (+ motoctl unused) |
| Chassis, wheels, caster, wires | | |

## Filament

All ELEGOO, 1.75 mm. PETG goes wherever there is heat or load. PLA softens near 55 to 60 C, so it stays away from bulbs, motors and drivers.

| Material | Colour | Amount | On 2026-12-25 |
| --- | --- | --- | --- |
| PETG | black | 2 kg | on the bench |
| PETG | red | 1 kg | on the bench |
| Rapid PETG | white | 4 kg | on the bench |
| PLA+ | white | 2 kg | on the bench |
| PLA+ | black | 2 kg | on the bench |
| PLA+ | orange | 2 kg | on the bench |
| Matte PLA | sunshine yellow | 1 kg | on the bench |
| Matte PLA | ice blue | 1 kg | due 31 December |
| PLA | brown | 1 kg | due 30 December |
| TPU 95A | black | 1 kg | on the bench |

## Later

Motors with encoders, and a second 5 V rail with a dedicated buck.

### Ordered 2026-12-03, not yet on the bench

| Part | Role | Notes |
| --- | --- | --- |
| 2× OVONIC LiPo 3S 11.1 V 2200 mAh 95C, XT60 | the second rail | one pack for the ESP32 + motors, one for the Jetson — motor stall spikes must not sag the Jetson's rail |
| ORBBEC Astra Pro RGB-D (0.6–8 m) | 3D mapping beside the C1 | structured light, indoor only; depth computed on-camera, so the Nano just receives frames |

The Astra Pro speaks the **OpenNI** protocol, which OrbbecSDK v2 dropped. That does not matter here
because the driver will be ours in Rust — but it means there is no vendor SDK to fall back on. Its
RGB stream **is** plain UVC, so colour comes up cheaply; depth is the real work.

A depth camera does **not** improve 2D SLAM — the C1 sweeps 360°, the Astra sees ~87°. What it adds
is obstacles outside the lidar plane, dense 3D maps, and visual loop-closure features.

## Connections

- [[Pin map]] — where each wire lands
- [[Power and the 3S pack]] — why the buck and the capacitor are not optional
- [[RPLIDAR C1 notes]] — the lidar's own quirks
