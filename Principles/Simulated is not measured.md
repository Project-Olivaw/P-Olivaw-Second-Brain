---
title: Simulated is not measured
type: principle
status: stable
tags: [simulation, rigor, docs]
created: 2026-12-25
updated: 2026-12-25
source: [olivaw-twin]
---
# Simulated is not measured

**Every number says where it comes from: measured, fitted, datasheet, quoted or estimated. Every
result says what it stands on.** A simulation is as good as its worst important number.

## Why: what it cost to learn

POTRO's torque margin, 1.385, was written with three decimals and rested on what a seller says about a
motor. It also left out a whole loss. With honest ranges for the unknowns, the same design walked in
about one of five simulated cases. Both numbers came from careful work; only the second one says how
little was known.

## In practice

- A range next to every guess, and results as "middle, and the 1 in 10 ends".
- A share from N simulations has an error: 32 robots, about 8 %. Say it.
- Never fit a number to a simulation and call it fitted.
- In a video, a post or a talk with a sponsor: the word "simulated" on the picture.

## Connections

- [[Two calculations before you believe one]]: how the missing loss was found
- [[olivaw-twin]]: the tool refuses to save a number fitted to a simulated run
