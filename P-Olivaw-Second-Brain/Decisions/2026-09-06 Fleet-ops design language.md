---
title: 2026-09-06 Fleet-ops design language
type: decision
status: stable
tags: [design, dashboard, app, ui]
created: 2026-09-06
updated: 2026-09-06
source: [olivaw-dashboard/src/ui/tokens.css, olivaw-pilot/src/ui/theme.ts, user references 2026-09-06]
---
# 2026-09-06 Fleet-ops design language

**2026-09-06.** The first dashboard and app looked like generic AI output (near-black cards in a grid,
uppercase tracked labels over everything, orange glow, warm-beige palette). They were redesigned
against three references the user chose: an AGV fleet console (light grey ground, floating white
panels over a full-bleed map), a dark factory twin with a session timeline, and a light warehouse
view with glass panels and scale controls.

## The decision

- **Ground + floats.** The map is the ground; panels float over it with a frosted fill, a 1px line,
  an inner highlight and a tinted shadow. Below the `lg` breakpoint the panels stack under a shorter map.
- **Palette lock.** Cool neutrals (ground `#EEF0F3`, ink `#161A20`; dark `#14171C` / `#EEF1F5`) and
  **one accent**, the brand orange. Green, amber and red appear only as semantic status. No beige,
  no glow, no gradients.
- **Type.** Geist + Geist Mono (self-hosted on the web, Google-fonts package in the app). 13px base on
  the dashboard, 14px in the app. No uppercase tracked micro-labels; section titles are 13px semibold.
- **Icons.** Phosphor, one family, regular weight, 14 to 18px.
- **Shape rule.** Panels 16px, controls 10px, chips pill. Never mixed otherwise.
- **Motion, each with a reason.** Panel entrance stagger (hierarchy), gliding car and fading trail
  (recency), battery ring and number tickers (state change), loop-closure ring on the map
  (feedback), row hover lift (affordance). Everything honours reduced motion.
- **States.** Skeleton shimmer while connecting, an empty state that tells you to run `--simulate`,
  inline command errors.

## Why

The taste skill (`design-taste-frontend`) names the tells we had: Inter-ish defaults, eyebrows on every
section, AI-purple/neon glows, warm-craft beige, cards for everything. Its rules are written for
landing pages and it says so; we kept its discipline (one accent, shape lock, motivated motion, no
em-dashes, real states) and took the layout from the references. Contrast is enforced by tests in
both repos, so tokens cannot drift below WCAG AA without a red build.

## What we rejected

Dark-only "cockpit" as the default (the references are light-first and the car is used in daylight);
glass on every element (glass is for panels over the map only); the refero MCP research loop (no MCP
connected in this environment, so the user's references were the lock).

## Connections

- [[Dashboard data flow]] — where the tokens are consumed
- [[Do and Don't]] — the hex-only-in-tokens rule
