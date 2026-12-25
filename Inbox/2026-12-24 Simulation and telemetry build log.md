---
title: Simulation and telemetry build log
type: note
status: draft
tags: [simulation, telemetry, log]
created: 2026-12-24
updated: 2026-12-25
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

**2026-12-25, public.** `olivaw-twin` is on GitHub with a green CI, and `olivaw-fw` has a green CI for the first
time. All nine robots are in it: POTRO, ESTEL, rover, car, Zancudo, Lazaro, Sesame, both drones, and
their own control code runs in the loop wherever it exists. What the CI needed: `packageManager` in
`package.json`, the Rust version pinned, sibling repos checked out inside the workspace, and tests that skip and
say why when a robot's repo is not there. **Only a clean clone shows that**: on the Mac the neighbours are always
there.

- **Mistake caught:** the simulator wrote each command one control step (20 ms) before it took effect. A
  test had hidden it by shifting the trace. Replaying a run with the true numbers must leave a gap of exactly
  zero: that is now a test.
- **Mistake caught:** the "slippery floor" of POTRO changed nothing. MuJoCo takes the larger friction of the two
  bodies that touch, so the foot decided. A scenario needs a test that it changes something.
- **Trap:** hard contacts give the wrong slip; a tyre has to sink about 0.4 mm. MuJoCo 4.2.0 ignores `solmix`.
- **Trap:** a 100 Hz log misses the peaks of torque. Work them out inside the simulator.

**2026-12-25, POTRO one tooth back.** The fix is in the parameters, the manual, the figure, the simulation and
the video: [[Jansen walker|POTRO]].

- **Mean torque hides what stops a robot.** In step it needs 36 mNm on average, but 110 at the hardest moment of
  a turn, more than the motors have. The margin that counts is against the hardest moment.
- **A setting that can be put on the wrong way round needs a rule that cannot.** "Turn the rear axle back" depends
  on which end is the front. "Dots outwards" does not. Wrong by one tooth the other way is worse than no fix.
- **A number from one run is not settled.** 43 mNm was the first turn, with the start in it; settled it is 45.

**2026-12-25, what the simulations say about the other robots.** All simulated. This is what was found; what was
changed because of it is further down.

| Robot | Found | First thing to measure |
| --- | --- | --- |
| Both drones | Waiting armed on the floor **with the stick part open** winds up the rate integral: with a sensor offset of 0.02 g, 13 to 28 degrees of tilt at take-off after 5 s. Stick at zero: nothing | offsets on a level table, turned half a turn |
| olivaw-drone | Arms without a battery reading, and then has no low-battery failsafe. The minidrone refuses | pack voltage at rest and in a tethered hover |
| olivaw-drone | The battery check sees the pack at rest, the failsafe sees it under load: a pack resting at 3.60 V arms and comes down 4 s later | the same |
| Both drones | A lost link above about 0.5 m ends in a fall; a dead motor is not noticed; hands off, about 6 m of drift in 8 s, so "three metres clear" is short | thrust of one motor on a scale, with volts and amps |
| Minidrone | The guessed thrust and the guessed motor do not fit together: one of them is wrong | the same |
| olivaw-rover | Rolls away on a slope when the link dies; does not notice spinning wheels; below about 12.0 V it cannot reach 500 mm/s | motor speed at three voltages |
| ESTEL | Driving needs about 0.15 Nm from each motor (the assumed one gives 0.377). At 0.10 the default controller, LQR, falls when pushed; PID holds | motor torque at the real current |
| Olivaw car | Needs more than 30 % stick to turn on the spot, because of the caster | duty at which each wheel starts |
| Sesame | Ten cycles of the forward walk turn it about 53 degrees to the left (34 to 113 over 24 robots). It is in the gait table | the same walk on the floor |
| Lazaro | The get-up succeeds in 93.2 % of cases, as its README says since the CAD | servo torque and speed |
| Zancudo | Agrees with its own older simulator within 1 % | servo torque and speed |

**Before a drone flies:** the firmware has been changed since (below). Still true: five clear metres all round, a level
calibration on a level table first, and STOP is a decision made before take-off.

**2026-12-25, bearing seats everywhere.** POTRO's keel has 22.25 mm (measured), its leg bars and both drones'
uprights 10.15 mm (estimated; 10.30 since the gauge, below). One number in `params.toml` and `hardware/cad/seats.sh` renew the parts and the print
files. The rule for any robot is in the makerkit: a hole on its side loses about one layer height of diameter.

- **Check what an agent says before it goes into a public note.** Its report was right; a summary of it had turned
  "one drone arms without a battery reading" into "both". Reading the firmware took a minute.

**2026-12-25, both drones' firmware changed.** Simulated from end to end, compiled for the chips, never flashed. The
worked numbers are in `docs/derivations/05-floor.md` (olivaw-drone) and `08-floor.md` (minidrone); the code is one
module, `drone-control/src/lift.rs`, that both use.

| | Before | Now |
| --- | --- | --- |
| Take-off after 5 s on the floor with the stick part open | up to 31 degrees of tilt | under 6 |
| Link lost, hovering at 1 m | lands at 2.8 to 3.7 m/s | 1.2 to 1.3 |
| Link lost at 3 m | 5.9 to 6.8 m/s | 2.1 to 2.2 |
| Link lost while climbing | 6.6 to 8.1 m/s | 1.7 to 1.8 |
| Pack at 3.61 V at rest | takes off, brought down after 3 to 26 s | refused; it needs 3.75 V |
| No battery reading | olivaw-drone armed | refused, and in the air it comes down |
| Level calibration | minidrone only | both |

- **The price is distance.** A soft landing takes three seconds longer in the air, and nothing measures where it
  goes: 1 to 5 m from a hover, up to 8 from a bank.
- **Try a failsafe in the worst moment, not in a hover.** The first version worked in every hover and climbed another
  6.8 m when the link was lost in a climb, because the mean throttle of a climb is not the hover throttle.
- **Two seeds hid what ten showed.** One in ten climbs still ended at 4 to 6 m/s, from the accelerometer's own error. A
  sensor that lies still must read 1 g, so that error can be learned before every flight. Nothing to measure by hand.
- **A detector that cannot tell two cases apart is worse than none.** "It stands on the floor and cannot turn" looks to
  the gyro exactly like a drone with its battery off centre. The rule that works uses a fact instead: to leave the floor
  the throttle has to go higher than it has been.
- **A limit for a battery belongs to a load.** At rest and in flight are two numbers, 0.4 V apart.
- **Cannot be fixed in the firmware:** the drift (no position sensor) and the guessed thrust and motor of the minidrone
  that do not fit together (one motor on a scale). A dead motor is left to the tilt rule: it stops the others after a
  quarter of a second, and a detector would win a tenth.

**2026-12-25, the rover's firmware changed.** Simulated over ten seeds, compiled for the chip, never flashed. Worked
numbers in `olivaw-rover/docs/derivations/07-holding-and-slip.md`.

| | Before | Now |
| --- | --- | --- |
| Link lost on a 15 degree slope | rolls 1.4 m, off the ramp | 55 mm, then creeps at 19 mm/s |
| Wedged in a curve, wheels turning | no fault, 865 mm wrong after 5 s | stops with fault 32, 294 mm wrong |
| A curve at 11.4 V | keeps 14 % of its curvature | keeps all of it, slower |

- **A stopped motor should be shorted, not released.** It costs no current and brakes by itself. The exception is after an
  over-current: a closed switch could be part of the short.
- **Judge slip by distance, not by time.** A limit of 0.6 s was a false alarm in 17 % of honest curves over an edge,
  because the edge of a ramp is as long at any speed and not as short.
- **Not solved:** four wheels spinning straight against a wall (gyro and current cannot tell), and rolling away after a
  reset or an over-current above about 8.7 degrees.

**2026-12-25, second real number.** The small bearing, on its own gauge, orange PLA+, hole flat on the bed: 10.10 mm
does not go in, 10.25 is tight, 10.40 is loose. The seat becomes 10.30 mm in POTRO and in both drones. The motor's
shaft fits its socket as drawn.

- **The reasoning was wrong and ten minutes of printing showed it.** A flat hole has no layer steps, but a small one
  still loses about 0.2 mm to the bead on its tight curve. 10.15 would almost certainly have been too tight, in eight places.
- **Between two sizes, take the one with the cheaper mistake.** A loose bearing costs a drop of glue, a tight one a new
  part.

**2026-12-25, the first joint.** POTRO's pivot test has its insert, washer and screw, and the ring turns. The video showed more
than the hand felt: light under the screw's head and a slit of about 0.85 mm where the design has 0.4 to 0.6.

- **"It turns" is half a test.** A loose screw makes any pivot turn. A fit test needs a sign that the screw is down: no light
  under its head.
- **A part of known size in the picture is a ruler.** The ring is 4 mm thick, so the slit could be measured in pixels, to about 0.15 mm.
- **Film every fit test from the side.** It costs nothing and it can be measured afterwards.

## Where things stand (2026-12-25)

| Thing | State |
| --- | --- |
| Simulations of nine robots | done, green, public |
| Recorder and viewer | done, tried only with simulated robots |
| POTRO telemetry (`olivaw-fw`, features `twin` and `potro`) | compiles, never flashed |
| POTRO one tooth back | in every document, not tried on a robot |
| 623ZZ seat, 10.30 mm | between two sizes tried on the gauge; the first bar j shows it: `potro/hardware/print/orange-pla/first-bar-j.3mf`, 11 minutes |
| Motor shaft socket of POTRO | fits |
| Pivot of POTRO's legs | turns; its play is judged once the screw is all the way down |
| Orange parts of the first leg | printed, not assembled |
| Drone firmware problems | fixed in simulation, compiled, never flashed |
| Rover firmware problems | fixed in simulation, compiled, never flashed |

**Next, in this order:** push a 623ZZ into the first bar j, tighten the pivot, fold the first leg on the bench; print `fit_bearing`; put the lever on the scale; build POTRO to its first
run; run the A-B-A test of `potro/docs/bench`; record it with `twin record` and lay it over the simulation.
