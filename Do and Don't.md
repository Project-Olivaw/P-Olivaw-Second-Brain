---
title: Do and Don't
type: note
status: stable
tags: [moc, principles]
created: 2026-09-05
updated: 2026-12-25
---
# Do and Don't

The rules in one screen. Each links to the principle that explains what it cost.

## Do

- **Keep logic in host-testable crates; hardware crates only wire.** → [[Small crates, small files]]
- **Parse protocols with pure functions; do I/O elsewhere.** → [[Protocol pure, IO separate]]
- **Convert units exactly once, at a named boundary.** → [[Convert units once at the boundary]]
- **Put a watchdog on every actuator link.** → [[Every actuator link has a watchdog]]
- **Verify without hardware first** — simulator, replay, fixtures. → [[Never gate CI on hardware]]
- **Say where every number comes from**: measured, fitted, datasheet, quoted, estimated. → [[Simulated is not measured]]
- **Calculate a design change twice, by ways that share nothing.** → [[Two calculations before you believe one]]
- **Print a three-size gauge before the first bearing or insert of a new size or plastic.** → [[Simulate, record, correct]]
- **Read the repo README before this vault** when they disagree. → [[The runbook wins]]
- **Write the lesson down the moment you learn it** — one line in `Inbox/`.

## Don't

- **Don't put secrets in git** — `secrets.toml` via `build.rs`. → [[Secrets never in git]]
- **Don't run 6 V motors at full duty on 3S.** → [[Cap duty on a 3S pack]]
- **Don't bump one esp-* crate alone.** → [[2026-09-05 esp-hal 1.1 line, not 1.2]]
- **Don't widen a tolerance to make a test pass**: one of the two sides is wrong. → [[Two calculations before you believe one]]
- **Don't let telemetry carry a command.** → [[olivaw-twin]]
- **Don't queue lidar frames** — latest-wins mailboxes only. → [[Hub ingest and SLAM worker]]
- **Don't use `ADC2` or GPIO 6–11 / 34–39 as outputs.** → [[Pin map]]
- **Don't edit `ios/` or `android/`** — build output. → `olivaw-pilot/CLAUDE.md`
- **Don't write a hex outside `theme.ts` / `tokens.css`.** → `olivaw-pilot/CLAUDE.md`, `olivaw-dashboard/CLAUDE.md`
