---
title: Power and the 3S pack
type: hardware
status: stable
tags: [power, lipo, battery]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-battery, olivaw-car/src/config.rs]
---
# Power and the 3S pack

A 3S LiPo is 12.6 V full, 11.1 V nominal, 9.9 V empty (3.3 V/cell). Through an L298N (~2 V drop)
that is up to 10.6 V on motors rated 3–6 V. The firmware caps duty at **550 ‰** by default so the
average motor voltage stays near 6 V; the cap is a runtime setting (BLE control `0x30`, app speed
limiter, dashboard slider) so you can raise it deliberately, never by accident.

## Rails

- **Motor rail**: battery → switch → ≥1000 µF → L298N +12V.
- **5 V rail**: battery → buck (5.0 V, ≥ 2 A) → ESP32 VIN, L298N +5V (jumper removed), RPLIDAR C1 (230 mA typical, more on spin-up).
- Powering the DevKit over USB *and* VIN at once is fine on DevKit V1 (it has the diode); don't rely on the L298N's onboard 78M05 for anything.

## Sensing

Divider 100 kΩ / 22 kΩ → GPIO34 (ADC1, 11 dB). The esp-hal 1.1 line has no ADC calibration for the
classic ESP32, so `olivaw-battery` uses a two-point linear model (`AdcModel::ESP32_11DB_NOMINAL`
until you measure two real points with a multimeter and replace them in `config.rs`).

## Thresholds (`MonitorConfig::CAR_3S`)

- Warn below **10.5 V** (3.5 V/cell): `LOW_BATTERY` flag, app shows "head home".
- Critical below **9.9 V** (3.3 V/cell): `CRITICAL_BATTERY`, drive inhibited (coasts, keeps listening).
- 300 mV hysteresis and 4 consecutive samples (2 s) before either flips, so a stall sag does not trip it.

## Brown-out

A stalled TT motor pulls 2–3 A. Without the capacitor and the dedicated buck the 5 V rail sags, the
ESP32's brown-out detector resets it mid-drive and the phone sees a disconnect. The slew limiter
(60 ‰ per 20 ms tick) is the software half of the fix.

## Connections

- [[Cap duty on a 3S pack]] — the principle
- [[olivaw-battery]] — the maths, reusable for 2S/4S packs
- [[BOM]] — the buck and capacitor
