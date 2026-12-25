---
title: Simulation and telemetry build log
type: note
status: draft
tags: [simulation, telemetry, log]
created: 2026-12-24
updated: 2026-12-24
source: [olivaw-twin]
---
# Simulation and telemetry build log

Working log of `olivaw-twin`. Newest at the bottom. If a session ends in the middle, start here.

## State found before starting (2026-12-24)

| Robot | Simulator before | Log before |
| --- | --- | --- |
| POTRO | kinematics only, no physics | none |
| ESTEL | 2D model in numpy, controllers, Rust constants generated | none |
| Zancudo | MuJoCo with the firmware in the loop | in memory only |
| Lazaro | MuJoCo, training, firmware in the loop | `.npz`, JSON lines |
| olivaw-rover | numpy: odometry, EKF, calibration | JSON lines (`odom_raw`) |
| olivaw-drone, olivaw-minidrone | own rigid body model, firmware in the loop | in memory only |
| Olivaw car | lidar room in the hub | `.olivawrec` (postcard) |
| Sesame | none | none |

## Log

**2026-12-24, core.** `olivaw-twin` exists (local, not on GitHub yet): run file, wire crate, recorder,
camera tracker, comparison, calibration, POTRO physics.

- MuJoCo holds the Jansen linkage with `connect` constraints at a 0.5 ms step: feet within 0.4 mm of
  the drawing. No reduced model was needed.
- **Mistake caught:** dividing the motor torque by the efficiency when the load drives the motor makes
  a stalled motor stronger than it is. Losses are friction: they go to the joint's dry friction.
- **Mistake caught:** the MCAP reader raises `struct.error` on a file cut in the middle of a record,
  not one of its own errors. A test that cuts files at several places found it.
- A calibration cannot compare traces of a walking robot: one percent of step rate puts them out of
  phase. It compares mean, swing and rhythm. With two hidden numbers in a stand-in robot it found 0.755
  for 0.78 and 0.48 for 0.50, and the gap on a run it never saw fell from 0.76 to 0.04.
- **POTRO, simulated, nothing measured yet** (explained below, "feet that scrub"): it needs about 70 to 90 mNm of net crank torque to walk.
  The quoted motor numbers with a 50 % drivetrain give about 54. The first measurement is the stall
  torque of a TT motor: a 50 mm lever on a kitchen scale; 0.078 Nm would read 160 g at 6 V.
- **POTRO, simulated:** when it has torque to spare, a centre of mass 6 mm further forward walks faster
  and tilts less. The pack can slide a few millimetres: try it on the bench.
- Two stickers for the camera must be at most 70 mm apart on POTRO, or the legs hide them.

**2026-12-24, work split.** Four parts run in parallel on `olivaw-twin`, uncommitted until reviewed: the
web viewer (`viewer/`); ESTEL, rover and car models; Zancudo, Lazaro and Sesame models; the two drones.
The lead does the POTRO firmware telemetry (`olivaw-fw`, feature `twin`), the POTRO meshes, the docs and
this vault. If this stops here: `git status` in `olivaw-twin` shows what each part left.

**2026-12-25, POTRO firmware.** `olivaw-fw` has the features `twin` (MPU-6500 on GPIO 21/26, duties,
battery, events, over USB and Wi-Fi) and `potro` (both motors always the same duty). Compiled, never
flashed. A new shared driver, `olivaw-twin/imu`, keeps the sensor's settings and its scales in one place.

- **Trap:** a release build without a Wi-Fi name in `secrets.toml` links without Wi-Fi at all (the
  compiler proves it is unused). It "passed" at 388 kB; the real one is 778 kB. Check the size.
- **Trap:** `esp-println` waits with interrupts off while the serial buffer is full. Ask how much room
  there is and drop the sample.
- Roll and pitch are worked out by the recorder with the simulator's own filter, so both sides compare.

**2026-12-25, feet that scrub.** POTRO's torque margin counts only lifting the body. Feet on the floor
together move at different speeds, so some slide: about 43 mNm at friction 0.7, as drawn. Moving both
chains one tooth back lowers that to about 12, for free. `potro/docs/design/2026-12-foot-scrub.md`.

- **How the check went, worth repeating:** a second calculation without the simulator disagreed with it
  by a factor of three. The tolerance was not widened. The pencil side was wrong twice: it had left out
  that a round sole rolls, and it had taken 32 mm wide soles as points, which tips the hull onto a third
  foot. With both in, the two agree (8 and 12, 37 and 43, 62 and 59 mNm).
- **Mistake caught:** two sweeps of the same case gave 34 % and 66 %. The code was the same: 32 robots
  and a threshold that slow robots sit right on. Now 80 robots, and the share always has its error.

**2026-12-25, first real number.** Bearing gauge, black PETG, a real 627ZZ: 22.10 mm no, 22.25 mm
right, 22.40 mm hard to start and then fine. The seat becomes 22.25 mm. Why so
much: a hole printed on its side is cut into layers, and their corners reach in by up to half a layer on
each side, so it loses about one layer height of diameter (0.28 mm here). A hole printed flat does not.
So the 623ZZ, flat in the leg bars, gets 10.15 mm. That one is reasoning, not a measurement: the first
leg bar is its test. The first reasoning (a fixed loss per wall, 10.20 mm) was wrong and was caught by
slicing the gauge and looking at it.
