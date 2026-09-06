---
title: Schema
type: note
status: stable
tags: [meta]
created: 2026-09-05
updated: 2026-09-05
---
# Schema

The frontmatter contract, copied from the Grisú vault so the two brains feel the same.

| Field | Required | Values |
| --- | --- | --- |
| `title` | yes | Matches the H1 and the filename |
| `type` | yes | `system` `hardware` `module` `playbook` `principle` `decision` `note` — **must match the folder** |
| `status` | yes | `stable` `draft` `stale` |
| `tags` | yes | lowercase YAML list |
| `created` / `updated` | yes | `YYYY-MM-DD`; bump `updated` on every real edit |
| `source` | no | What it was distilled from, e.g. `[olivaw-fw/olivaw-car/src/tasks/ble.rs]` |

Shape: H1 → one-paragraph summary a reader could stop after → body → `## Connections` (every link
with a clause) → `## Open questions` only when real. Under ~500 words.

Diagrams are Mermaid fenced blocks inside the note that owns the fact — Obsidian renders them
natively and agents can read them as text. No Excalidraw, no Canvas.

## Connections

- [[Home]] — the map every note hangs off
