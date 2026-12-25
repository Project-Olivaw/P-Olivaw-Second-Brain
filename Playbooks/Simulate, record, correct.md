---
title: Simulate, record, correct
type: playbook
status: draft
tags: [playbook, simulation, sim-to-real]
created: 2026-12-25
updated: 2026-12-25
source: [olivaw-twin/docs]
---
# Simulate, record, correct

The order of work for a movement we have not tried yet. Exact commands are in `olivaw-twin/docs`; this
is what to do and why in that order.

1. **Ask the simulator a question that can be answered**: "battery 6 mm forward or back", not "is it
   good". Use the command that tries many possible robots, not one run.
2. **If the answer changes with the unknown numbers, measure those first.** A scale and a lever, ten
   minutes, are worth more than a week of simulation.
3. **Record the real robot**: still, one movement, still; three times; floor and battery voltage in the
   note.
4. **Repeat the recording in the simulator** with the same commands and look at the difference.
5. **Fit two or three numbers**, and check them on a run the fit has not seen. The gap must fall by
   half or more. If a number ends at the edge of its range, the model is wrong, not the number.
6. **Write it down**: the number with its run in the robot's file, the surprise in this vault.

## A print fit works the same way

Print a short gauge with three sizes, with the material and the orientation of the real part, try the
real component, and take the smallest that fits well. First case: a 627ZZ in black PETG needs a
22.25 mm hole in the model when the hole is printed on its side with 0.28 mm layers, because the layer
steps eat about one layer height of diameter. A flat hole needs less.

## Connections

- [[olivaw-twin]]: the tools
- [[Simulated is not measured]]: the words to use for each number
- [[Two calculations before you believe one]]: when a result is surprising
