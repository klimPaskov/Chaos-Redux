---
description: Make Hearts of Iron IV graphical assets (40 families: focus, ideas, decisions, technology and event pictures, flags, portraits, counters and more) with the hoi4-imagegen MCP. Use for any new or replaced Chaos Redux art that is generated or processed rather than hand-drawn. Covers plan, generate, process, validate, preview, review and install.
---

### In Facts to keep straight

Chaos Redux settled three canvases that differ from vanilla, in its own `.tools/gfx/profiles.json` rows: focus 94x86, idea 64x64 and decision 32x32. `hoi4.image_families` shows each override next to the vanilla value. Every other family uses its vanilla canvas. Name the difference to the user when you plan one of these three.

### In Where things land

`chaos-redux-event-assets` holds the Chaos Redux asset rules (folders, naming, handoff files, real-person rules). `hoi4-imagegen` is the only image route, for Claude Code and Codex alike, and if it has no signed-in provider the work stops with a reported blocker. The manual tools in `.tools/` and its `tools/` folder are the reference recipes and the route only for art outside the 40 families. Read it first.

### In When not to use it

In Chaos Redux the real-person rule is the Portrait source-mode gate in `chaos-redux-event-assets` (`references/portrait-production.md`), which decides before any generation.

### Live testing and previews

Chaos Redux records no in-game testing answer and has no `hoi4-live-playtest` skill. Agents never launch Hearts of Iron IV on their own initiative; a live test runs only through `chaos-redux-debug-playtest` when the user invokes it or asks for one (AGENTS.md). Otherwise list exactly what the user should check in game.

Chaos Redux has no `.tools/preview/preview.py` and no `hoi4-project-rules` skill, so there is no preview gallery to record into. Show the candidate or render to the user directly and name what it is (generated, concept or rendered map data).

The kit's `docs/3d-units.md` is not part of Chaos Redux; 3D work, including the Tripo reference picture, follows `chaos-redux-3d-model-pipeline`.
