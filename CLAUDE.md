# P-Olivaw Second Brain — agent contract

This vault is Project Olivaw's compiled working memory: the *understanding* behind the repos under
`/Users/youngermaster/GitHub/Project-Olivaw/`, not a copy of them. Read it before touching any
Olivaw repo so you inherit the decisions and the traps already paid for.

## Read this first

1. `Home.md` — the map. Route from there.
2. `Do and Don't.md` — the rules in one screen.
3. Only the note you need. **Do not bulk-read the vault.** No graphify, no Dataview: every fact is
   plain markdown, wikilinks resolve by filename.

## Folders

| Folder | Holds |
| --- | --- |
| `Systems/` | How a part works — the mental model, with Mermaid where a picture helps |
| `Hardware/` | BOM, pin map, wiring, power, sensor notes |
| `Modules/` | One note per reusable module: what a new vehicle reuses and what it must replace |
| `Playbooks/` | A repeatable procedure, in order |
| `Principles/` | Portable rules. Each is a mistake that cost something |
| `Decisions/` | Dated: why X over Y |
| `Inbox/` | Raw lessons captured during bring-up; compiled into the folders above |

## The rules

**The runbook wins.** Exact commands live with the code (`<repo>/README.md`, `<repo>/CLAUDE.md`).
When a note and a README disagree, believe the README and fix the note.

**One fact, one note.** Link, never repeat. **Links carry a clause** saying why they relate.

**Flag uncertainty** with `## Open questions` instead of inventing an answer.

**Write lessons as you go.** A build error that took more than ten minutes, a hardware surprise,
an API that was not what the docs said: one line in `Inbox/` immediately, compiled later.

## Writing a note

Use `_meta/templates/`. Frontmatter: `title`, `type` (= folder, singular: system · hardware ·
module · playbook · principle · decision · note), `status` (stable · draft · stale), `tags`,
`created`, `updated`, optional `source`. Shape: H1 → one-paragraph summary → body →
`## Connections` → `## Open questions`. Under ~500 words; split instead of growing.

## Starting work

Firmware? → [[Firmware task model]] then [[Flash and monitor the car]].
Hub or dashboard? → [[Hub pipeline]] then [[Run the hub and dashboard with the simulator]].
App? → [[BLE GATT protocol]] and `olivaw-pilot/CLAUDE.md`.
A new vehicle or sensor? → [[Add a new vehicle]] and `Modules/`.
Bringing up hardware for the first time? → [[Phase 1 bring-up checklist]].
