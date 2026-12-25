---
title: Edit a short video from phone clips
type: playbook
status: stable
tags: [video, shorts, social, makerkit]
created: 2026-12-25
updated: 2026-12-25
source: [olivaw-makerkit/docs/shorts.md, olivaw-makerkit/studio]
---
# Edit a short video from phone clips

A few phone clips become two videos from one list of cuts: vertical for TikTok, Reels and Shorts, and wide for YouTube with the
clips side by side. The engine is `olivaw-makerkit/studio`, the footage and the results are in `olivaw-media/`, outside every
repository. A second Claude Code session does this, so that the one that builds robots is never waiting for a render.

## Steps

1. Drop the clips in `olivaw-media/inbox/`.
2. In a new terminal tab: `cd olivaw-media && claude --add-dir ../olivaw-makerkit`. Its `CLAUDE.md` holds the whole job.
3. Say which project, what it shows and how long. The session looks at every clip on a contact sheet with times and sound levels, writes the
   cuts, checks them, renders and looks at the result.
4. Pick up `olivaw-media/ready/<project>/`: `-short.mp4`, `-wide.mp4`, `-cover.jpg`. Add music in the app, publish by hand.

## What makes it watchable

- The result first, moving, with words on the first frame. Then how it came to be.
- One idea per cut, 0.7 to 2 seconds. Slow down only for the one moment that matters.
- Close: the part, not the desk.
- One honest mistake stays in.
- Under 25 seconds. The first edit went from 82 s to 20.7 s.

## Traps

- **Phone clips carry the place where they were filmed.** Never commit or send one. The engine drops that data at the first cut.
- A sped-up cut says so on the picture. A caption says what is seen, never that a test passed when it is still open.
- Two sessions, one computer: heavy jobs go through the makerkit's `guard.py`, which lets one run at a time.
- `olivaw-media/` has no backup.

## Connections

- [[Document and film a robot]]: the long tutorial, filmed from a shot list; this note is for the clips made on the way
- [[Simulated is not measured]]: the same honesty, for captions
- [[Secrets never in git]]: raw footage belongs in the same drawer

## Open questions

- Speech captions, timelapses of long prints and cuts on the beat of a song: not built yet.
