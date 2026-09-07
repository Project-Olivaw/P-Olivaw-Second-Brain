---
title: Add the battery divider
type: playbook
status: stable
tags: [hardware, battery, adc]
created: 2026-09-07
updated: 2026-09-07
source: [olivaw-fw/olivaw-battery, olivaw-car/src/config.rs]
---
# Add the battery divider

Until this is wired the firmware reports 0 mV / 0 % (it detects the floating pin and never inhibits
driving). Ten minutes with two resistors turns that into real pack voltage, percent, and the low /
critical warnings in the app and dashboard.

## Before you start

100 kΩ and 22 kΩ resistors (1 % if you have them), a 100 nF capacitor, a multimeter, battery
disconnected, USB unplugged.

## Steps

1. **Chain the resistors** in series: pack **+** (the L298N 12V screw terminal is a convenient tap)
   → 100 kΩ → *node* → 22 kΩ → **GND** (any ESP32 GND; they are all tied to the L298N GND).
2. **Node → GPIO34** (labelled `D34` on the DevKit V1, input-only, next to `D35`).
3. **100 nF from the node to GND**, as close to GPIO34 as you can. It steadies the ADC against motor noise.
4. **Check with the meter before powering the ESP32**: node voltage ≈ pack × 0.18 (12.6 V → 2.27 V,
   11.1 V → 2.0 V). Above 3.1 V means the resistors are swapped; fix it or the pin gets hurt.
5. Flash, open the monitor, compare the `batt` mV line with the meter on the pack. Expect a few
   hundred mV of error from the nominal ADC model.
6. **Calibrate**: read the raw code at two pack voltages (add a temporary `log::info!("raw {raw}")`
   in `tasks/battery.rs`), then replace `BATTERY_ADC_MODEL` in `olivaw-car/src/config.rs` with
   `AdcModel { raw_lo, mv_lo, raw_hi, mv_hi }` where `mv_*` is the **node** voltage (pack ÷ 5.545).
   Reflash; telemetry now matches the meter.

## Traps

- Only ADC1 pins (GPIO32–39) keep working when Wi-Fi is on. GPIO34 is one; do not move it to 25/26/27.
- The divider draws 0.1 mA continuously from the pack; disconnect the battery when the car is stored.
- A 4S pack needs a different ratio (100k/15k). Recompute with `Divider::pin_mv` in `olivaw-battery`.

## Connections

- [[Power and the 3S pack]] — the thresholds the readings feed
- [[olivaw-battery]] — where the maths lives
