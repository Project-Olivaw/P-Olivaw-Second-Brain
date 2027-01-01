---
title: vigia
type: module
status: draft
tags: [module, robot, desk, usb, one-servo]
created: 2027-01-01
updated: 2027-01-01
source: [vigia, buho]
---
# vigia

V.I.G.I.A. (a working name until the owner picks one): a very small USB desk robot with one servo, one 0.96 inch
display and a head that nods. Designed, checked in the drawing, sliced and simulated on 2027-01-01; nothing is
printed, wired or flashed, so every number is calculated.

It has no software of its own. It is a second body for [[buho]]:
[[2027-01-01 One desk software, several bodies]].

## Its pieces

| Piece | What another project can reuse |
| --- | --- |
| `hardware/cad/check.py` | moves every assembly step along its way and adds up what overlaps; bends the wire loop over the whole nod and reports its smallest radius and its gap to a USB plug |
| `hardware/cad/numbers.json` with `scripts/truth.py` | the drawing writes the numbers the software needs, a script holds `params.toml` to them |
| `hardware/cad/FIT_TEST.md` | three caliper numbers from the servo you own, before the first print, and three small pieces that settle the holes |
| `scripts/buho.sh`, `robot.sh`, `sim.sh`, `flash.sh` | how a body builds and runs software that lives in another repository |

## What it taught us

- **Put the servo in the moving part when there is one joint.** The head carries the servo and holds on to the
  arm by the horn; the base stays empty for the board and for weight.
- **A horn goes on in steps of one tooth.** About 17 degrees for this servo, so the head can stand up to half a
  tooth off level. The firmware's trim must cover that, and the limits with that trim must still be pulses the
  servo understands. The truth script checks both.
- **Loose wires bend, a tied bundle does not.** Eight thin wires through a joint that nods all day: no tape and
  no heat-shrink on the part that moves.
- **A light robot on a stiff cable gets pushed around.** Coins in the foot are the cheapest weight.

## Open

Everything a drawing cannot know: the servo's real size, the fits, how long the wires live, and whether the head
stays where it is with the servo off.
