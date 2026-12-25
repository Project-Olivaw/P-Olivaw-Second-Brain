---
title: Two calculations before you believe one
type: principle
status: stable
tags: [rigor, testing, simulation]
created: 2026-12-25
updated: 2026-12-25
source: [olivaw-twin/core/tests/test_potro_scrub.py]
---
# Two calculations before you believe one

**A result that changes a design is calculated twice, by two ways that share nothing. When they
disagree, one of them is wrong: find it. Never widen the tolerance.**

## Why: what it cost to learn

The simulator said that moving POTRO's chains one tooth saves most of the torque. A calculation on
paper, without the simulator, disagreed by a factor of three. The easy way out was a loose test. The
cause was in the paper: it had left out that a round sole rolls, and it had treated 32 mm wide soles as
points, which tips the robot onto a third foot. With both in, the two agree within a few mNm, and the
finding became something to build on.

## In practice

- Useful second ways: energy that must balance, weight on the floor, geometry on paper, the robot's
  older simulator, a limit case with a known answer.
- A model must be able to fail. If the robot walks with a motor of zero strength, the test is broken.
- A build that passes proves only what was in it: the firmware with Wi-Fi "passed" at half its real
  size, because the compiler had removed the Wi-Fi.

## Connections

- [[Simulated is not measured]]: the other half of the same habit
- [[Never gate CI on hardware]]: these checks run on any computer
