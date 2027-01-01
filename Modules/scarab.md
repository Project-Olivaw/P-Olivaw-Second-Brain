---
title: scarab
type: module
status: draft
tags: [module, robot, walker, linkage, no-servo]
created: 2027-01-01
updated: 2027-01-01
source: [scarab, olivaw-twin]
---
# scarab

S.C.A.R.A.B., Servoless Crank-Actuated Robotic Ambulatory Beetle: six legs, no servos, one or two cheap yellow
gear motors. Designed, collision-checked and simulated on 2027-01-01; nothing is printed or measured yet, so every
number here is calculated.

## Its pieces

| Piece | What another project can reuse |
| --- | --- |
| `sim/linkage.py` | a crank, a rocker and a coupler that turn a circle into a D with a flat floor; loads and torque from it |
| `hardware/cad/motion_check.py` | every moving part against every other through a whole turn of the cranks |
| `hardware/cad/fit.py` | the drum that tells how strong a motor is with a thread and a kitchen scale |
| `olivaw-twin/robots/scarab/gait.py` | two rules that keep two free sides in step |

## What it taught us

- **A bare crank is a bad leg.** Its foot draws a circle, so the whole body goes up and down: 19 mm with our step.
  The same step through a four-bar linkage: 1.3 mm, and a small fraction of the torque.
- **Steering needs a second rule.** While walking, both sides must have equal crank angles. While turning on the
  spot one side runs backwards, and it is the sum of both angles that must stay put. Simulated lean: 10 degrees
  without that rule, 0.4 with it. Change from one to the other only in the middle of a stance.
- **Two weak motors on one gear beat one.** Geared together they share the load by themselves and need no
  electronics. One motor at its limit stands still as soon as a gear rubs.
- **Weigh the motor before you print the rest.** A seller's stall torque is a guess. A drum of known radius, a
  thread and a bag of screws give the real number in five minutes.
- **Give the builder a zero.** A long screw through a hole in the plate and one in the gear holds each crank at its
  angle during assembly. Six cranks set by eye would not agree.
- **Light parts need their real friction in the simulator.** Legs of 15 g with no friction in the joints shake, and
  the shaking looks like a design fault.

## Where the code lives

`Project-Olivaw/scarab`, physics in `olivaw-twin`. Start with its `README.md` and `docs/simulation.md`.

## Connections

- [[Home]]: the map
- [[olivaw-twin]]: the simulator
- [[Simulated is not measured]]: why every number above says "calculated"
- [[Robots designed before the build]]: the others in the same state
