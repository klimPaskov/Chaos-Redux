# Chaos Redux release plan to about 6 January 2027

Status: working plan of the release lead, set 19 December 2026 from the maintainer's brief and redated on 22 December for a start on Thursday 24 December and, by the maintainer's word the same day, ten events a day with all 155 catalog events at release and 150 at the least, after the built events are truly finished. Disposition: `accepted and queued` for phase one and the batch order; full depth for all 88 is the maintainer's decision D-392.

## Dates

The order of the 88 spec packages is unchanged and nothing is cut. All 155 catalog events are meant to ship; 150 is the floor, and no event is dropped without the maintainer's word.

| Step | Day |
|---|---|
| Built events (38) truly finished: audit, repair, check, load | 22 Dec onwards, before the first new event |
| Readiness (gate, briefs, specs, tools) | 23 Dec 18:00 |
| Specs for the 19 events that have none | by 30 Dec |
| Batches 1-9, ten events a day | 24 Dec - 1 Jan |
| Batch 10 | 2 Jan |
| Batches 11 and 12 (the 19) | 3 and 4 Jan |
| Freeze | 4 Jan evening |
| Full load of everything (Chaos Redux alone and with Kaiserreich), repairs, last filming, trailer, Workshop text, release package | 5 Jan |
| Release | about 6 Jan |

The date is an estimate at ten events a day and moves earlier when the pace is higher. If the built events cannot all be finished by 23 December, the maintainer decides between finishing them first and starting new events beside them.

## Finishing the built events

An event is finished, with a record, when every point of its spec is in the files, the current tools find no fault, everything the player sees exists and is wired, it loads in the Linux run without a crash or new error-log lines, and someone who did not fix it has checked the fixes. Each runs from [the repair brief](release_lanes/REPAIR_BRIEF_TEMPLATE.md); the list is in [the audit table](release_built_events_audit_2026-12-22.md). One trial event goes first and its time sets the number of parallel chats. These events count toward 150 only with a recorded load.

## Tool versions

| Tool | Version | Updated |
|---|---|---|
| Agentic HOI4 Modding kit (skills, 3D checks, wiki) | release package-2026-12-19 (0c5113f) | 22 Dec |
| HOI4 Agent Tools | 4.23.1; all profiles in `.mcp.json` | 22 Dec, `.mcp.json` and `.codex/config.toml` |
| hoi4-imagegen | 1.0.1 | 22 Dec, release asset checked against its published SHA-256; no test picture made yet |
| HOI4 Live Tools | 1.5.0 | 22 Dec, local checkout fast-forwarded |
| HOI4 game (Windows and WSL) | 1.20.3 | none |

One test picture goes through the art queue before any lane makes pictures.

## Arithmetic

| Item | Count | Basis |
|---|---|---|
| Catalog events | 155 | `docs/spreadsheets/chaos_redux_events_catalog.xlsx` |
| Built to spec, never loaded ("Needs Testing") | 38 | 1-30, 33-37, 39, 40, 42; first in the 19-20 Dec loads |
| Legacy stubs ("To Be Reworked") | 61 | 31, 32, 38, 41, 43-69, 71-100; 032 is mostly built (finish, not rework) |
| Not built, with spec package | 27 | 070, 101-124, 131, 132 |
| Not built, no spec | 29 | 125, 134, 137-148, 151-162, 164-166 |
| Open work | 117 | 61 stubs + 27 + 29 (the coordinator's 116 plus 070, which has no catalog status) |
| Capacity at 10 a day | 117 in 12 batches | 24 Dec to 4 Jan |
| A reworked stub counts as one of the ten | yes | Its spec is a full redesign; the stub only keeps the event slot |
| Spec packages to implement (61 + 27) | 88 | 44 L, 40 M, 4 S; 18 new scripted GUIs, 29 new countries or trees, 14 with 3D units, 43 super-events (survey `.tmp/cr_release/survey_*.csv`) |
| Release holds | 155 (at least 150) | 38 built + 88 spec packages in batches 1-9 + 10 in batch 10 + 19 in batches 11 and 12; [the count](release_155_events_count_2026-12-22.md) |
| Depth | full | Maintainer decision D-392 (19 Dec): all 88 spec packages at full spec depth, no release cuts; the method is parallel lanes per day (below) |

## Phase one: repair by fault class (19 Dec 18:00-21:15, 20 Dec morning to 17:00)

| # | Fault class | Size | Tool and close check | When |
|---|---|---|---|---|
| P1 | Descriptor declares 1.19.* on game 1.20.3 | 1 file | Fixed (`a7d3c2acdc`) | done |
| P2 | Kit snapshots 700-840 commits behind, `.mcp.json` names a deleted Agent Tools runtime | 105 files | Refreshed from kit main 64041a6 (`3d68119378`); generators and 3D snapshot checks pass | done |
| P3 | Vanilla overrides missing 1.20.3 content | 12 stale of 33 override files, 224 dropped definitions | Rebase each on 1.20.3 vanilla (cosmetic, formable_nation_decisions, nuclear_raids, script_enums, nuclear_projects, electronic_mechanical_engineering, GER history, countrytechtreeview.gui, frontendmainview.gui, map/buildings.txt); close: mod_health engine_check OVERRIDE_DROPS_DEFINITION = 0 | 19 Dec 18:00 |
| P4 | Unresolved references | 48 (30 generated characters, 10 effects, 4 advisor idea tokens, 1 trigger, 3 ids) | Triage real versus tool false positive with chaos-redux-investigate; fix the real ones; close: mod_health errors = 0 or each remaining one recorded as a tool false positive | 19 Dec 18:00 |
| P5 | Tool false positive: decision named like a scripted effect | 87 | No mod change; reported to Agent Tools | done |
| P6 | Small lints | 15 news events not major, 6 case mismatches, 2 duplicates across layers | Bulk fix (Haiku); close: mod_health | 19 Dec 19:00 |
| P7 | Script validation of the 1102 files mod_health skipped | about 14 s and 1.8 GB a file on this PC | One heavy slot, in chunks of 150 files, changed and event files first; close: no errors left in the chunk | 19 Dec 18:00, 20 Dec morning |
| P8 | Load of the built events: Chaos Redux alone in the WSL copy | 1 load | Hands-off, log only (adapter knows only 1.19.3); close: error.log has no line naming a Chaos Redux file; record in `.tmp/cr_release/load/` | before 21:00 if a slot and memory allow, else 20 Dec morning |
| P9 | Load with Kaiserreich (workshop 1521695605) | 1 load | Same route; close: no Chaos Redux line beyond the Kaiserreich-alone baseline | 20 Dec morning |
| P10 | Error-log fault classes from P8 and P9 | unknown | Bulk fix by class; close: second load clean | 20 Dec by 17:00 |
| P11 | Catalog names that differ from their spec (043, 044, 046, 049, 056-059, 061, 066, 077, 084, 085, 087, 089, 090, 093, 103) and the duplicate 161 (= 090) | about 20 rows | Workbook aligned at each event's implementation (chaos-redux-xlsx, then the CSV export) | with each batch |
| P12 | Tooling false errors | 8 (7 kit_3d ruff, 1 test on Python 3.9) | Reported to the kit lane; run the checks with Python 3.10 or later | done |
| P13 | Specs updated for today's tools | 88 packages | Each spec package carries `## Tooling as of 19 December 2026` (imagegen families, renders, scenario tests, 3D) | done 19 Dec |
| P14 | Specs for the 29 spec-less events | 10 for batch 10 | chaos-redux-event-planning subagents (Sonnet), one compact spec package each | 21-24 Dec |

Go or no-go for batch 1: 23 Dec 18:00, on P3, P4, P8 and P10 closed.

## How a day runs (D-392: all 88 at full spec depth, no release cuts)

Event chats start from [the brief template](release_lanes/LANE_BRIEF_TEMPLATE.md), have one row on [the board](release_lanes/BOARD.md) before they start and keep a [handover file](release_lanes/HANDOVER_TEMPLATE.md). The lead is the only chat that edits shared files and merges. Two pilots run at the same time through the whole path on the main coordinator's word, after the batch 1 gate is closed and the workflow guard has held: event 059, and event 077 (moved out of batch 3, which keeps its other lanes), which proves a scripted window with decisions. The lanes widen after them by what memory carries.

| Rule | Detail |
|---|---|
| Lanes | Each large event (new GUI, new country or tree, 3D, super-event, or spec size L) has a lane of its own; the M and S events go two to a lane. Lane L0 is the release lead's own session: hot-file merges, catalog workbook, the day's load test |
| Lanes needed | 5 on 24 Dec, 7 on 25 Dec, 8 a day from 26 to 31 Dec, 10 on 1 Jan, and 10 on 2 Jan only if batch 10 runs. Each lane is a session plus L0 |
| Checkout | One shared checkout, one day branch `cr-batch-<date>` cut from master after the previous day's merge. No worktrees: C: had 13 GB free on 22 December and each copy of the repository costs several GB |
| File ownership | A lane owns every path whose file or folder name starts with its event id (`events/054_*`, `common/*/054_*`, `localisation/english/054_*_l_english.yml`, `interface/054_*.gfx`/`.gui`, `gfx/**/054_*`) and the spec and plan folders of its events. on_actions, scripted effects and triggers, constants, ideas, decisions, localisation and GFX are always new per-event files, which the engine merges; a lane never appends to another event's file |
| Hot files (one owner: L0) | `common/scripted_effects/chaosx_events_log_effects.txt`, `chaosx_logic_effects.txt`, `chaosx_settings_effects.txt`, `common/scripted_triggers/chaosx_settings_triggers.txt`, `common/scripted_localisation/chaosx_scripted_localisation_events_log.txt`, `chaosx_scripted_localisation_chaos_meter.txt`, `common/script_constants/chaos_meter_constants.txt`, `common/synchronized_dynamic_tokens/chaosx_tokens.txt`, `common/achievements/chaos_redux_achievements.txt`, `interface/chaosx_decisions.gfx`, the catalog workbook and its CSV exports. A lane writes its block for each of them as a snippet file `.tmp/cr_release/lanes/<date>/<lane>/hot/<file name>.txt`, with the anchor it goes after; L0 merges the snippets at 11:00, 14:00, 17:00 and 20:00, runs `check.py quick` on the hot files and commits |
| Shared-system step | The lane named in the day's table builds it first, commits it by the hour given and tells L0; the other lanes work on their own events, art and localisation meanwhile, and call the shared system only after that commit |
| Commits | `git commit --only -m "<message>" -- <owned paths>`. If `.git/index.lock` exists, wait and retry; never remove a lock or use `git add -A`. No AI trailer lines (repository rule). Push the day branch at each L0 merge |
| Lane close | `python -B .tools/check.py quick --paths <owned paths>` clean, `hoi4.script_validate` clean on every changed script file, `hoi4.mod_health` with no finding in the lane's files, one HOI4 Agent Tools render per event and per window the lane opened (written into the lane folder), a fresh-context review of every picture and window by a subagent that never saw the prompt, the spec acceptance items checked, and the catalog row text handed to L0 |
| Load | L0 takes one heavy slot after the 17:00 merge (or the 20:00 merge on later days), loads the day branch hands-off in the WSL copy, reads error.log, and hands each Chaos Redux line back to the owning lane; the day closes on a load with no Chaos Redux line, then merges to master |
| In-game checks | Only two, both hands-off in the WSL copy at L0's load, never agent play: (1) the mod loads without a crash and with no Chaos Redux line in error.log; (2) the fire test, a test-only overlay kept in `.tmp/cr_release/firetest/` and never shipped, fires every pooled event id and every triggerable scenario in sequence and logs each id before firing it, so a crash names its id. A lane's events enter it through their pool registration |
| Memory | Each session's Agent Tools server measured 1.6-1.9 GB. A lane calls Agent Tools only with its own paths, keys or ids, never on the whole mod; mod_health, full validation, compat and package checks and loads run only in L0, in a heavy slot, at the merge hours. The first lane each day starts alone and its footprint is measured before the others follow |
| Pictures | One paid hoi4-imagegen job at a time across all lanes, through L0's queue `.tmp/cr_release/art_queue/art-slot.sh take/release` (log in `queue.log`); a sign-in problem stops all image work and goes to L0 |

## Days

| Day | Shared-system step (lane, done by) | Lanes and their events | Load | Worth filming for the trailer |
|---|---|---|---|---|
| 24 Dec (batch 1) | Grant and provider registry with deduplication: safe-technology pool (054), building-grant ledger (058), provider deduplication (066). Lane A builds the pool and registry, lane B the building ledger, both by 14:00; lane C adapts 066 to them | A: 054, 060. B: 055, 058. C: 066, 065. D: 056, 059. E: 061, 064 | L0 after the 17:00 merge, before 21:00 | 064 border fortification wave on the map; 056 fleet commissioning; 061 world demobilizes |
| 25 Dec (batch 2) | Signed price index and native embargo (lane A: 050, 100) by 13:00; trade provider API (lane C: 057) by 13:00 | A: 050, 100. B: 081. C: 057. D: 086. E: 082, 083. F: 088, 123. G: 047 | L0, 20:00 merge | 081 British Tax super-event; 086 world claims map; 047 Boom! |
| 26 Dec (batch 3) | Influence contest board (lane A: 079) by 13:00; individual-crisis load cap (lane D: 132) by 13:00 | A: 079. B: 084. D: 132. E: 045. F: 087, 052. G: 053, 102. H: 041 | L0, 20:00 merge | 045 Third Balkan War; 053 the stalker |
| 27 Dec (batch 4) | Per-state resistance memory on the 006 registry (lane A: 095) and the collaboration layer (lane G: 097, 106) by 13:00 | A: 095. B: 093. C: 092. D: 098. E: 094. F: 110. G: 097, 106. H: 063, 117 | L0, 20:00 merge | 092 Greenland auction; 095 restoration uprisings; 110 IMRO |
| 28 Dec (batch 5) | Timed commitment contract (lane G: 101, 109) by 13:00 | A: 113. B: 115. C: 120. D: 116. E: 062. F: 067. G: 101, 109. H: 114, 096 | L0, 20:00 merge | 120 widespread mutiny; 116 warlords; 067 Generalissimo display; 062 allies backstab |
| 29 Dec (batch 6) | State heat and weather model on the famine and migration adapters (lane A: 051) by 13:00; moving front (lane B: 099) after it | A: 051. B: 099. C: 124. D: 049. E: 085. F: 043. G: 080. H: 118, 131, 078 | L0, 20:00 merge | 124 the Sun moves away; 099 sandstorm front; 043 sea monsters (3D); 080 airship; 085 ten plagues |
| 30 Dec (batch 7) | Randomizer registry (lane G: 046, 105) by 13:00; universal arsenal owner API (lane D: 103) by 13:00 | A: 076. B: 089. C: 090. D: 103. E: 031. F: 107. G: 046, 105. H: 104, 032 | L0, 20:00 merge | 090 Deal with the Devil; 089 Doctor Wu; 076 USA weapons tests; 107 lootboxes |
| 31 Dec (batch 8) | Exact-state formable GUI pattern (lane A: 072) by 13:00 | A: 072. B: 048. C: 071. D: 073. E: 075. F: 069. G: 091. H: 074 | L0, 20:00 merge | 073 Mongol muster; 071 Immortals (3D); 074 Japan lands in California; 091 the Great Revolution |
| 1 Jan (batch 9) | Same formable pattern, extended by lane A (112) for host and settlement values by 13:00 | A: 112. B: 111. C: 108. D: 119. E: 122. F: 121. G: 068. H: 070. I: 044. J: 038 | L0, 20:00 merge | 111 This is Sparta (3D); 108 wrestling bracket; 112 Cossacks (3D); 068 ZIN; 070 Cookie Click; 038 Malta crusaders |
| 2 Jan (batch 10) | Specs from P14 | One lane each: 140, 158, 139, 151, 166, 155, 157, 138, 144, 162 | L0, 18:00 merge | 140 Dracula; 158 alien invasion; 166 the Custerdome |
| 3 Jan (batch 11) | Specs by 30 Dec | Ten of the 19, lanes set in the count document | L0, 18:00 merge | from the day's lead note |
| 4 Jan (batch 12) | Specs by 30 Dec | The other nine of the 19 | L0, 18:00 merge | from the day's lead note |
| 4 Jan evening | Freeze | Everything the trailer shows is merged to master and loads with a clean log; the trailer source list goes to the trailer lane | L0 | none |
| 5 Jan | Final | Full load of everything and repairs, Kaiserreich combined load, trailer finished (other lane), Workshop text and release package | L0 | none |
| about 6 Jan | Release | The maintainer publishes | maintainer | none |

Lane briefs for each day are written the evening before in `.tmp/cr_release/lanes/<date>/`.

## Trailer work

The trailer of 2026 ("He Has Returned", 4:11) is the starting point: it is updated, not remade, unless the maintainer asks for more. Its end card still names 1 December 2026.

| Work | Who | By |
|---|---|---|
| Say whether the update is enough, and when the game may run on Windows for filming | maintainer | 27 Dec |
| Shot list against the new events, from the filming column above | trailer lane | 28 Dec, extended after each later batch |
| Each day's lead note names what merged, loaded clean and is worth filming | L0 | every batch day |
| New narration lines, end card with the release date, licensed music and effects for new shots | trailer lane | 2 Jan |
| Film batches 1-10 from the merged build | trailer lane | 3 Jan |
| Film batches 11 and 12 from the frozen build | trailer lane | 5 Jan, 12:00 |
| Final render (about an hour), sync and mix check | trailer lane | 5 Jan, 18:00 |
| Watch it and approve | maintainer | 5 Jan, evening |

Filming needs the game on Windows with the desktop free, so it cannot run beside other desktop work and no agent starts it without the maintainer's word. Shots match the game exactly, show no exact counts and keep the effects in sync.

The 19 without a spec, for batches 11 and 12: 125, 134, 137, 141, 142, 143, 145, 146, 147, 148, 152, 153, 154, 156, 159, 160, 161 (the catalog row repeats 090 and needs a replacement), 164, 165. Two or three spec writers (Opus, medium) start on 23 December: the batch 11 packages by 27 December, the batch 12 packages by 30 December, and every open point goes to the maintainer with a recommendation; the split is in [the count](release_155_events_count_2026-12-22.md). Ideas for events beyond 155 are only collected, and nothing of them is built before all of these are done.

Unresolved spec items to settle on the batch's day: 038 Crusade Council GUI gate, 071 state mapping and characters, 077 super-event audio licence, 085 and 103 open questions, 104 native rule writer gate, 107 class, level and cluster, 108 Sparta owner, 115 design.
