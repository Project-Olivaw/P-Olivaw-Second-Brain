---
title: Document and film a robot
type: playbook
status: stable
tags: [docs, manual, video, makerkit]
created: 2026-12-10
updated: 2026-12-25
source: [olivaw-makerkit/README.md, olivaw-makerkit/docs/method.md]
---
# Document and film a robot

Every Olivaw robot gets the same assembly manual and tutorial video, made by one private toolkit:
`olivaw-makerkit`. The manual and the video draft are written **before** the robot is built, so the
manual finds design mistakes on paper and the build is filmed once, from a shot list.

## Steps

1. `olivaw-makerkit/bin/kit status`: what every project has and what is next.
2. New project: `bin/kit new <project> manual video`, then `olivaw-makerkit/docs/new-project.md`.
3. Manual (`<project>/docs/manual/`): fill `tools/project.py`, `content.py`, `shots.py`; `./build.sh`
   draws the pictures from the STEP assembly and writes the Markdown manual and the PDF.
4. Video (`<project>/video/`): `STORYBOARD.md` first, then `src/project.ts` and `src/timeline.ts`;
   `pnpm verify`, `./render.sh`. Missing footage renders as placeholders.
5. Build the robot following the manual, film `SHOTLIST.md`, drop clips in `video/footage/`,
   `pnpm sync`, `./render.sh`, upload with `YOUTUBE.md`.
6. Commit the outputs too: pictures, PDF, `video/dist/*.mp4`.

## Traps

- Shared files (first line says "Olivaw makerkit file") are edited in the kit, never in the project;
  `bin/kit apply` pushes them out.
- The PDF needs Docker running (`LATEX_IMAGE=cv-latex-es`). The rest is in `olivaw-makerkit/docs/lessons.md`.
- No CAD of your own (the car, Sesame): video only.

## Connections

- [[Edit a short video from phone clips]]: for the clips made on the way, for social media.
- [[Jansen walker|POTRO]] (the Jansen-linkage walker): the first robot documented this way; the kit was extracted from it.
- [[Lazaro]]: the second, which proved the kit works on a different robot.
- [[Add a new vehicle]]: the code side of starting a robot; this note is the documentation side.

## Open questions

- Where the car's video should live once there is a car hardware repository (today: `olivaw-makerkit/videos/olivaw-car`).
