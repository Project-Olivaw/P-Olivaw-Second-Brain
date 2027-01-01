---
title: One desk software, several bodies
type: decision
status: draft
tags: [decision, desk, buho, firmware, simulator]
created: 2027-01-01
updated: 2027-01-01
source: [buho]
---
# One desk software, several bodies

A second desk robot was asked for: smaller than B.U.H.O., one display and one servo instead of two of each, a
weekend to build. It got no software of its own. The mind, the protocol, the firmware, the daemon, the simulator
and the SDKs of `buho` are built for a *body*, and a body is a folder with numbers.

## The decision

- A body is `hardware/params.toml` with the same sections and names as B.U.H.O.'s, and three meshes for the
  simulator's picture. `BUHO_BODY=<folder>` chooses it at build time; without it the body is B.U.H.O.
- What a body may change is a short list, each item one constant that the numbers decide: the robot's name, one
  display or two, a joint that does not exist.
- The mind adapts in one place for each: both eyes go on the one display, an icon and a number share it, and the
  sideways part of a move becomes a small nod. No program that talks to the robot has to know.
- Every check runs for every body. A change that passes for one and breaks the other is not done.

## Why

- **Programs report meaning, not angles** (see [[buho]]). That rule was made so a body could change; this is the
  first time it was used, and no integration needed a line.
- A second code base for a simpler robot would be the larger job, and the two would drift apart the first week.
- The simulator page, the bench commands and the flashing script come for free.

## What we rejected

- **A copy of the repository, cut down.** Fast today, two of everything tomorrow.
- **Choosing the body at run time.** The firmware has no room for what it does not use, and a limit that is
  checked when it is compiled cannot be wrong on the desk.
- **A general description of any robot** (joints as a list, displays as a list). Two bodies do not pay for it.

## What it cost

- A compile-time check said "zero must lie inside the limits" and refused a joint whose limits are both zero. An
  absent joint needed its own word.
- Six tests named the right eye or the second servo. A test that names a part is a test of one body: they now
  ask the body which eye is first.
- Designed and simulated only. No body of either robot is printed.

## Connections

- [[buho]]: the software this is about, and the rule that made it possible
- [[2026-09-05 One repo per piece]]: why the new body is a repository of its own, with numbers and drawings only
- [[Simulated is not measured]]: both bodies pass their checks in a simulator and nowhere else

## Open questions

- Does a third body (a turning neck added to the small one) still fit the short list, or is that the moment for
  the general description?
