---
title: POTRO
aliases: [POTRO, P.O.T.R.O.]
type: hardware
status: draft
tags: [walker, linkage, tt-motor, cad]
created: 2026-12-08
updated: 2026-12-23
source: [potro/README.md, potro/hardware/params.toml, inspo/linkage.mp4]
---
# P.O.T.R.O.

POTRO, called the Jansen walker until 2026-12-23 (model code PTR-4): a four-leg Jansen-linkage walker driven by two dual-shaft TT motors and two printed chains,
reverse engineered from a video and kept in `potro/`. As of 2026-12-08 it is a design
package (parameters, kinematics script, BOM, Fusion prompt); nothing is modelled or printed.
Version 1 walks forward and reverse only; steering is a planned version 2.

## Parts

All owned except a second 5 V buck: 2 TT motors, L298N, ESP32 DevKit V1, 3S 2200 mAh pack, four
627ZZ and eight 623ZZ bearings, M3 screws up to 20 mm, 52 M3 heat-set inserts. The full list is in
`potro/hardware/bom.md`.

## Wiring

Same pins as the car, so `olivaw-fw` and `olivaw-pilot` run unchanged. One motor has its leads
swapped because the two face opposite ways.

## Traps

- All four cranks are one mechanism. Unequal left and right commands make the motors fight
  through the chains.
- A Jansen leg mirrored front to back and driven the same way still walks the same way. That is
  what lets the rear legs reach backward and the tub fit a 220 mm bed.
- With mirrored rear legs the cranks on one side must be parallel, not opposed, for diagonal
  legs to step together.
- In a three-layer leg the fixed post crosses the plane of bar k, which passes 5.9 mm from the
  post centre. The bar has to be curved or the layers reordered.
- No screw longer than 20 mm is on hand, which decides how the pivot post and crank axle are
  built.
- The ESP32-S2 Mini cannot run this: no Bluetooth.

## Connections

- [[BOM]] — the car's parts, several of which this build borrows or duplicates
- [[Pin map]] — the pin assignment reused here without change
- [[Power and the 3S pack]] — why the duty cap, buck and bulk capacitor apply to TT motors on 3S
- [[olivaw-drive]] — the motor pipeline that drives it and that a steering version would extend

## Open questions

- Is the quoted TT stall torque (0.8 kgf cm at 6 V) real for these motors? The torque margin of
  1.8 depends on it.
- Will a printed chain hold timing under load, or does it need a tensioner?
