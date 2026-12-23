---
title: 2026-11-27 Lazaro build lessons
type: note
status: draft
tags: [inbox, rl, lazaro]
created: 2026-11-27
updated: 2026-11-27
---
# 2026-11-27 Lazaro build lessons

- A Gaussian reward on "distance to the goal pose" is flat at a start state far from the goal:
  `lie_down` stood still for 1.5 M steps. Use a linear progress term. **Check the reward at the
  start state.** → [[Lazaro]]
- A stable robot is not knocked over by linear pushes in sim (it slides); a rotational "flick" is
  what a finger does. SITL evals need a realistic disturbance or they test nothing.
- esp-hal 1.2.2 / esp-rtos 0.4 / esp-radio 1.0.0-beta.1 links fine for the S2 with the sesame-fw
  set — the 1.1 pin in [[2026-09-05 esp-hal 1.1 line, not 1.2]] is superseded for S2 projects.
- `heapless::String` needs heapless's `serde` feature for `serde-json-core` deserialisation.
- matplotlib + schemdraw draw wiring diagrams with no system libraries (cairosvg needs libcairo).
- **Termination + positive per-step reward = survival bias**: `lean` ended episodes on falls while
  every step paid > 0, so the policy never risked leaning (14 % then 8 %). Never terminate as a
  penalty in that setup; make the tracking reward ≤ 0 instead. Probe the physics before blaming PPO.
- **Clipped progress terms pay for overshoot**: `lie_down` v2 flipped upside down for the same
  reward as lying on its side. Peak the reward at the goal.
- **Optuna optimises what you measure** (2026-11-28): tuning `getup_gentle`'s reward weights, the
  top trial switched the gentleness penalty off (energy 0.25 → 0.02) because success did not measure
  gentleness. Keep defining weights out of the search, or put the property in the success metric.
  20-robot evals cannot rank ties; re-evaluate top trials on 200.
- **The CAD changes the robot, so it changes the numbers**: as-built geometry rests up to 145° when
  fallen; getup fell from 96.5 % to 90 %, fine-tuning plateaued at 93 %. Cheaper fix than RL: a few
  mm more base so it cannot roll that far.
- **Flashing the Lolin S2 Mini from macOS** (first bring-up, 2026-11-29): espflash's stub times out
  over the S2's ROM USB (`MemData` timeout) → `--no-stub`; after any failed command the ROM keeps
  enumerating (303a:0002) but stops answering — one command per reset; with `--no-stub` the final
  `FlashEnd` may return `Other (0x1)` although the image is written; `espflash reset --after
  watchdog-reset` reboots it without RST. Once firmware with the 1200-baud touch runs, flashing
  needs no buttons. A glowing LED only proves power: a charge-only cable shows no USB device.
  Encoded in `lazaro/scripts/flash_s2.py`; `sesame-fw/scripts/flash.sh` still uses the stub.
