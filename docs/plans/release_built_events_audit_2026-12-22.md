# Audit table of the built events, 22 December 2026

Scope: the 38 catalog rows with status `Needs Testing` in [the catalog export](../spreadsheets/chaos_redux_events_catalog.csv): ids 1-30, 33-37, 39, 40 and 42.
These must be finished before new events, using [the repair brief](release_lanes/REPAIR_BRIEF_TEMPLATE.md).
This is a source and notes survey.
No game was loaded and no Agent Tools run was made for it.

## How to read the table

- **Spec**: files and KB under `docs/specs/<id>_*`.
- **Size**: files and KB of tracked files in `events/`, `common/`, `localisation/`, `interface/` and `gfx/` whose own name starts with the padded id. Art in id-named folders with other file names is not counted. The class uses script, localisation and interface KB only: S under 200, M 200 to 999, L 1000 or more.
- **Surfaces**: E events, D decisions or missions, F focus tree (focus count), G scripted GUI, 3D unit models, SE super-event, C own country tags. They decide the checks: event, decision, idea and localisation inspect for all; focus inspect and render for F; GUI inspect and render for G; model checks for 3D.
- **Changed**: last commit date on the id-named files. Most late dates come from mod-wide cleanup commits, not from event work.
- **Open faults**: what the cited note leaves open. Unless a line says `checked`, it is **unverified**: the sources changed after most notes and were not re-checked. Paths are under `docs/plans/<id>_*_plans/` unless they start with `docs/`.
- **Shared files**: only where a reference or a note makes it evident. Every event is also registered in the lead-only event log, settings and logic effect files and in the catalog workbook.

## Table

| ID | Name | Spec | Size | Surfaces | Changed | Open faults (note) | Shared files |
|---|---|---|---|---|---|---|---|
| 1 | Communist Insurgency | 2 / 49 | M, 13 / 256 | E D G | 10-18 | Spec conflicts on emergency conversion and state drift cap; no achievement suite; dashboard and marker renders missing; portrait placeholder (`release_qa_completion_20261006.md`) | events-log scripted localisation; Event 091 integration |
| 2 | Zombie Outbreak | 3 / 44 (`002_zombie_special_project_specs`) | M, 42 / 752 | E D G SE 3D; focus file with no focuses | 10-25 | Model packages not accepted (`subagent_handoffs/models_audit_20261006.md`); three audio files unmatched to originals; provenance of 13 portrait textures and one unused portrait (`release_qa_completion_20261006.md`, `subagent_handoffs/portraits_audit_20261006.md`) | settings effects; triggerable scenarios |
| 3 | The Holy Realm | 24 / 493 | M, 75 / 1587 | E D F(111) G SE | 10-25 | No valid host suppresses the event upstream; Nuclear Sutra price with a hidden extra PP debit; three decisions with no reveal route; Final Silence spec conflict; focus line crossings; panel renders and AI balance missing (`subagent_handoffs/release_qa_20261005.md`) | settings effects, triggerable scenarios, shared price quotes |
| 4 | Random War | 2 / 19 | S, 7 / 47 | E | 10-18 | Only AI and direct-random comparisons open (`release_qa_completion_20261006.md`) | none evident |
| 5 | Soviet Union Collapse | 10 / 99 | L, 246 / 10240 | E D F(1760) SE | 11-01 | Six capital transfers and one fictional leader name; tree layout and depth coverage missing; mission cap balance; asset, flag and audio provenance (`release_review_2026-10-05.md`) | Event 006 joint transaction |
| 6 | Independence Wave | 52 / 1271 | L, 304 / 12422 | E D F(634) G SE C | 10-25 | Whole event not certified: imported focus layout, puzzle and statehood GUI acceptance, AI and balance, native mechanics (`takeover_status_2026-10-06.md`) | Events 005 and 012 |
| 7 | Fury | 18 / 139 | M, 47 / 874 | E D F(51) G SE | 10-25 | Portrait overlay composition and fit; final focus layout; two proposals undecided; art and audio provenance; weighted analysis (`release_review_2026-10-05.md`, `completion_audit_2026-10-05.md`) | none evident |
| 8 | Tensions Rising | 13 / 64 | S, 25 / 349 | E | 10-18 | Cluster 3 in source differs from the workbook; relation candidates can repeat; asset provenance (`release_review_2026-10-05.md`) | cluster registration, workbook |
| 9 | White Peace | 17 / 88 | S, 25 / 321 | E | 10-18 | Six achievement crosswalk gaps; legacy asset provenance; report layout unviewed (`release_review_2026-10-05.md`) | none evident |
| 10 | Death | 18 / 185 | M, 62 / 1086 | E D F(26) G SE 3D | 10-25 | Black Atlas GUI never accepted on a render; larger six-panel proposal undecided; Fallout callback limit; animation lineage (`release_completion_2026-10-06.md`, `subagent_handoffs/final_black_atlas_gui_audit_2026-10-06.md`) | none evident |
| 11 | Secret Alliance | 33 / 308 | M, 42 / 1164 | E D G SE | 10-25 | Event and GUI renders and AI weight proof after the last gates missing; asset provenance (`agent_decisions_2026-10-05.md`, `subagent_handoffs/resume_release_handoff_2026-10-06.md`) | none evident |
| 12 | Africa Is One | 72 / 1358 (two packages) | L, 276 / 7543 | E D F(430) G SE 3D C | 12-19 | Timing, AI scoring, focus visibility, GUI control states and achievements unproven; 199 polity candidates are an accepted backlog (`takeover_status_2026-10-06.md`) | settings effects; Event 006 tag loading |
| 13 | Natural Disasters | 43 / 351 | L, 72 / 20681 | E D G SE | 10-25 | Path window, visuals and probability completion open (`subagent_handoffs/final_aggregation_audit_2026-10-06.md`, `2026-10-03_path_window_live_qa_handoff.md`) | triggerable scenarios |
| 14 | Cannibalism | 44 / 374 | L, 87 / 3650 | E D F(204) G SE 3D C | 11-08 | Marked incomplete: seven models, counters and audio need consumer checks; portrait and model provenance gaps; probability incomplete (`resume_packet.md`) | none evident |
| 15 | Utopia Manifesto | 35 / 404 | L, 56 / 2446 | E D F(124) G SE | 12-19 | Light-tree return mapping missing; fee boundaries and AI affordability; art lineage and renders (`015_utopia_manifesto_source_of_truth_and_resume_2026_07_15.md`) | settings effects |
| 16 | Brilliant Scientist | 48 / 653 | L, 426 / 8898 | E D F(188) G SE 3D C | 10-25 | Full completion not claimed: native project lifecycle, payload timers, terminals, balance, catalog; models are frozen by the maintainer (`016_brilliant_scientist_resume_packet.md`) | settings effects; Event 019 force effects |
| 17 | A Faction Comes Calling | 25 / 91 | M, 30 / 647 | E D | 10-18 | Source repairs done; only current tool evidence and the event log check are missing (`agent_decisions_2026-10-05.md`) | settings effects |
| 18 | Resources Found | 27 / 440 | L, 87 / 2067 | E D F(67) G SE 3D C | 10-25 | No design gap recorded; a final completion audit was still to run (`improvement_loop_closure_handoff.md`) | settings effects |
| 19 | Soldiers from Nowhere | 35 / 402 | L, 89 / 4264 | E D F(45) | 10-25 | Claimant revolt is switched off until the maintainer approves a recreate-and-delete substitute (`019_mandatory_improvement_loop_closure_handoff.md`) | Event 016 force effects |
| 20 | The Black Plague | 60 / 580 | L, 123 / 2328 | E D F(123) G SE 3D C | 11-08 | Sound wiring and source acceptance, counter review, model playback, scenario rollback and balance (`resume_packet.md`) | disease containment effects |
| 21 | Random Civil War | 47 / 448 | L, 87 / 1937 | E D | 11-01 | Live acceptance and tool certification (`takeover_status_2026-10-06.md`) | settings effects |
| 22 | Concentration Camps | 20 / 356 | M, 51 / 518 | E D | 11-01 | Phase 3 deferred: several incidents and the package handoff adapter; relief decisions not built, with reasons; nothing proven at runtime (`subagent_handoffs/022_release_pass_2026-10-11.md`) | settings effects; shared camp system |
| 23 | SOV Nuclear Bombs | 23 / 323 | L, 52 / 1582 | E D SE | 10-18 | Weighted comparisons, layout and audio evidence, catalog promotion (`takeover_status_2026-10-06.md`) | none evident |
| 24 | Video Game in Sweden | 16 / 175 | M, 50 / 1202 | E D | 10-18 | Weighted surfaces, pacing, the decision pool and stale renders (`takeover_status_2026-10-06.md`) | settings effects |
| 25 | Alien Technology in Antarctica | 51 / 321 | L, 103 / 1915 | E D G SE | 10-25 | Marked incomplete: mission timing and cost families against the spec; unwired or provisional art consumers; board visual acceptance (`025_current_state_20261003.md`) | Black Friday price quotes |
| 26 | Black Friday | 20 / 129 | L, 22 / 1253 | E D | 10-18 | Linked discount factor is an approximation with a known stale case (`takeover_status_2026-10-06.md`) | its price quotes are read by many events |
| 27 | Doctrine Research | 13 / 97 | L, 27 / 3607 | E | 10-18 | Acceptance unresolved: ledger scans capped at 1000, default-enable readiness, Event Details rule conflict (`review_closure_refresh_2026-09-04.md`) | cluster registration |
| 28 | Asteroid Incoming | 20 / 128 | M, 37 / 800 | E D SE | 10-18 | Railway and supply removal and project queue purge incomplete (`takeover_status_2026-10-06.md`). The Event 042 nuclear-hook gap named there is fixed (checked) | on_actions of Event 042 |
| 29 | Riches Found | 16 / 289 | L, 62 / 1798 | E D | 10-25 | No open fault named; the note lists validation limits only (`2026_10_03_resume_packet.md`) | settings effects |
| 30 | Time Traveler | 49 / 265 | M, 44 / 876 | E D | 12-19 | Evolutions III to V and six figures deferred by decision; consultation rewards from Events 016 and 027 and one adapter call unwired; baseline super-event lacks quote and audio; one picture variant unwired (`subagent_handoffs/030_release_pass_2026-10-11.md`, `docs/events/030_time_traveler.md`) | settings effects; Events 016 and 027 |
| 33 | Acid Rain | 31 / 262 | L, 31 / 3383 | E D G SE | 10-18 | Overall acceptance explicitly incomplete (`runtime_resume_2026_10_08.md`) | none evident |
| 34 | Industrial Boom | 17 / 119 | M, 19 / 342 | E D | 10-25 | No plan or audit note; reworked 10 October and not audited since. Listed limits: no shock adapter, supply chains always pay trains (`docs/events/034_industrial_boom.md`) | settings effects; Event 035 |
| 35 | Great Depression 2.0 | 23 / 341 | L, 59 / 2048 | E D SE | 10-25 | A boom started after the worldwide episode can miss conference data: `events/034_industrial_boom.txt` has no supplier adapter call (checked) (`takeover_status_2026-10-06.md`) | Event 034 entry file |
| 36 | Chemical and Biological Weapons Convention | 32 / 147 | M, 27 / 502 | E D | 11-01 | No plan or audit note; four spec achievements not built (`docs/events/036_chemical_and_biological_weapons_convention.md`) | CBRN shared system |
| 37 | Mysterious People | 20 / 98 | M, 25 / 375 | E D | 10-18 | Hotspot rows (eleven at worst) open design question; tiered weighting; selection persists after owner change; mission can succeed with no newcomers (`subagent_handoffs/decision_audit.md`) | none evident |
| 39 | Murder Mystery | 32 / 360 | L, 68 / 1652 | E D F(83) SE 3D C | 10-25 | Full acceptance unresolved: replacement identity and emblem rule, narrowed cell and objective conditions (`resume_2026_10_07.md`) | settings effects |
| 40 | Lawrence of Arabia | 24 / 238 | M, 67 / 1071 | E D F(64) SE C | 10-18 | Super-event quotes and audio missing; federation leader portraits missing; report photograph provenance unrecorded (`docs/events/040_lawrence_of_arabia.md`). Icons and flags were added on 12 October (commit log) | settings effects |
| 42 | Equipment from Heavens | 16 / 157 | M, 26 / 426 | E | 10-18 | One achievement uses a stockpile-drop proxy for combat loss; comparison and detail-window render missing (`release_review_2026-10-05.md`) | settings effects |

## Totals

- 38 events, all with a spec package.
- Size class: 3 S, 16 M, 19 L.
- Decisions or missions: 33. Focus trees: 14. Super-events: 21.
- Scripted GUI: 16 (1, 2, 3, 6, 7, 10, 11, 12, 13, 14, 15, 16, 18, 20, 25, 33).
- 3D models: 8 (2, 10, 12, 14, 16, 18, 20, 39).
- No plan or audit note at all: 34 and 36.

## Grouping

The repair brief gives each chat only its id-named files and sends every shared block to the lead, so unrelated events can run side by side.
Keep these together in one chat, or run them one after another, because one event's repair can need the other's files or shared system:

| Group | Events | Reason |
|---|---|---|
| Economy | 34, 35 | supplier adapter and supply contracts |
| Release and nations | 5, 6, 12 | joint transaction and tag loading |
| Scientist and forces | 16, 19 | force effects; Event 030 rewards also read 016 |
| Disease and CBRN | 20, 36 | containment effects and the CBRN system (with 2 where disease shared files are involved) |
| Impact | 28, 42 | state flag in Event 042's on_actions |
| Prices | 26 alone, first | many events read its quotes; do not change its interface while others run |

Free to run in parallel with each other: 4, 8, 9, 11, 13, 14, 15, 17, 18, 21, 22, 23, 24, 27, 29, 33, 37, 39, 40.
Events 1, 2, 3, 7, 10, 25 and 30 are also separate by file, but check the shared-file column before pairing them.
GUI and 3D events cost render memory, so spread them across slots.

## Trial candidates (about 4 hours each)

Middle-sized here means a full audit is possible in one sitting.
All three have a spec, no scripted GUI, no focus tree, no 3D and no super-event.

1. **Event 034 Industrial Boom** (M, 19 files / 342 KB, spec 17 files). It has no audit note and was reworked on 10 October, so the trial tests the whole brief on unknown ground. Its one outside link, the Event 035 supplier call, is a small known addition to its own entry file.
2. **Event 017 A Faction Comes Calling** (M, 30 files / 647 KB, spec 25 files). Source repairs are recorded as done and only the evidence is missing, so it shows how long a clean event takes to prove.
3. **Event 037 Mysterious People** (M, 25 files / 375 KB, spec 20 files). It has four named decision risks, so the trial tests fault fixing and one design question for the maintainer.

The 4 hours is an estimate from file size and known faults, not a measurement.
