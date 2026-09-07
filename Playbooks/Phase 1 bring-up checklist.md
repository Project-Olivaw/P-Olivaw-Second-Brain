---
title: Phase 1 bring-up checklist
type: playbook
status: stable
tags: [bring-up, checklist, hardware]
created: 2026-09-05
updated: 2026-09-05
source: [plan phase 1]
---
# Phase 1 bring-up checklist

The first time the firmware meets the hardware. Do it wheels-up on a box; the duty cap is 550 ‰
but a runaway car is still a runaway car.

## Before you start

[[Wiring diagram]] checks passed; battery charged; nRF Connect (or LightBlue) on the phone.

## Steps

1. **Boot on USB, motors unpowered.** Monitor shows advertising. LED slow-blinks.
2. **Battery power.** Telemetry line reports `batt` within ±0.3 V of the multimeter. If not, adjust `AdcModel` points in `config.rs`.
3. **Connect with nRF Connect.** LED goes solid; monitor logs `ble: connected`; the Battery Service shows a percent.
4. **Write `500,500\n`** to `…def1`. Both wheels forward. `250,-250` spins. Stop writing → coast within 500 ms. Wheel direction wrong? Swap that side's IN pins in `pins.rs`, not the wires.
5. **Write `0x01`** to `…def3`: brake, LED fast-blinks, drive writes ignored. `0x02` clears.
6. **Disconnect** while driving: wheels coast immediately (`LinkLost`), advertising resumes.
7. **Stall test** (hold a wheel briefly at full cap): no reset, no `brownout` in the monitor. If it resets → capacitor / buck / lower `slew_step_permille`.
8. Write every surprise to `Inbox/` before touching code.

## Traps

- Telemetry notifies at 5 Hz; nRF Connect shows raw bytes — byte 2–3 LE is mV.
- `WATCHDOG_STALE` (0x10) set in flags while you are not writing is correct, not a bug.

## Connections

- [[Flash and monitor the car]] — before
- [[Firmware task model]] — what each step exercises
