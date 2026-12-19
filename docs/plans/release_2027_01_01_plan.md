# Chaos Redux release plan to 1 January 2027

Status: working plan of the release lead, set 19 December 2026 from the maintainer's brief (release 1 January 2027, phase one repair on 19-20 December, 10 events a day from 20 December evening, trailer built 30 December). Disposition: `accepted and queued` for phase one and the batch order; the L-event depth rule (last row of the arithmetic) is `unresolved` until the maintainer decides.

## Arithmetic

| Item | Count | Basis |
|---|---|---|
| Catalog events | 155 | `docs/spreadsheets/chaos_redux_events_catalog.xlsx` |
| Built to spec, never loaded ("Needs Testing") | 38 | 1-30, 33-37, 39, 40, 42; first in the 19-20 Dec loads |
| Legacy stubs ("To Be Reworked") | 61 | 31, 32, 38, 41, 43-69, 71-100; 032 is mostly built (finish, not rework) |
| Not built, with spec package | 27 | 070, 101-124, 131, 132 |
| Not built, no spec | 29 | 125, 134, 137-148, 151-162, 164-166 |
| Open work | 117 | 61 stubs + 27 + 29 (the coordinator's 116 plus 070, which has no catalog status) |
| Capacity at 10 a day | 90-100 | 20 Dec evening to 28 Dec = 9 batches (90), and 29 Dec as batch 10 only when batches 1-9 have closed with every check passing |
| A reworked stub counts as one of the ten | yes | Its spec is a full redesign; the stub only keeps the event slot |
| Spec packages to implement (61 + 27) | 88 | 44 L, 40 M, 4 S; 18 new scripted GUIs, 29 new countries or trees, 14 with 3D units, 43 super-events (survey `.tmp/cr_release/survey_*.csv`) |
| Release holds | 126 + up to 10 | 38 built + 88 spec packages in batches 1-9, plus up to 10 spec-less events on 29 Dec |
| Waits for after release | 19-29 | The spec-less events not in batch 10 (list below) |
| Depth risk | maintainer decision | 10 a day holds for M and S events. An L event at full spec depth (GUI, new country, 3D, super-event) takes more than one slot. Option A: each L event ships a release cut (core chain, evolutions, log and details, art, AI, super-event), with deeper spec parts queued per package. Option B: full depth, and the release holds about 60 of the 88 |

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

Go or no-go for batch 1: 20 Dec 17:00, on P3, P4, P8 and P10 closed.

## Event batches

Every batch builds its shared system first, then the events that use it. A batch closes with `check.py quick`, `hoi4.script_validate` on every changed file, mod_health, one render per touched event or window, the catalog row, and the day's WSL load in the evening heavy slot.

| Batch | Day | Shared system built first | Events (10) | Worth filming for the 30 Dec trailer |
|---|---|---|---|---|
| 1 | 20 Dec evening | Grant and provider registry with deduplication (054 safe-technology pool, 058 building grant, 066 provider) | 054, 060, 055, 058, 066, 065, 056, 059, 061, 064 | 064 border fortification wave on the map; 056 fleet commissioning; 061 world demobilizes |
| 2 | 21 Dec | Signed price index and native embargo (100, 050), trade provider API (057), exact-state territorial puzzle (086) | 050, 100, 082, 083, 081, 086, 088, 123, 057, 047 | 081 British Tax super-event; 086 world claims map; 047 Boom! |
| 3 | 22 Dec | Influence contest board and individual-crisis load cap (079, 132) | 079, 084, 087, 052, 053, 077, 132, 102, 041, 045 | 077 Parliament of Fear 100-seat chamber; 045 Third Balkan War opening; 053 the stalker |
| 4 | 23 Dec | Per-state resistance memory and release arbitration on the 006 registry (095, 097) | 095, 097, 106, 093, 092, 063, 098, 094, 117, 110 | 092 Greenland auction; 095 restoration uprisings; 110 IMRO breakaway |
| 5 | 24 Dec | Timed commitment contract (101 Tasks) | 101, 113, 109, 114, 096, 115, 120, 116, 062, 067 | 120 widespread mutiny; 116 warlords; 067 Generalissimo crisis display; 062 allies backstab |
| 6 | 25 Dec | State weather and heat model on the famine and migration adapters (051, 099) | 051, 099, 124, 049, 118, 085, 131, 078, 043, 080 | 124 the Sun moves away (super-event); 099 sandstorm front; 043 sea monsters (3D); 080 airship; 085 ten plagues |
| 7 | 26 Dec | Randomizer registry (046, 104, 105) and the universal arsenal owner API (103) | 032, 076, 089, 090, 103, 031, 046, 104, 105, 107 | 090 Deal with the Devil; 089 Doctor Wu; 076 USA weapons tests; 107 lootboxes |
| 8 | 27 Dec | Exact-state formable GUI pattern (072), reused by every new-country route | 072, 048, 071, 073, 075, 069, 044, 091, 074, 038 | 073 Mongol muster; 071 Immortals (3D); 074 Japan lands in California; 091 the Great Revolution; 038 Malta crusaders |
| 9 | 28 Dec | New-country routes, part two, on the same pattern | 112, 111, 108, 119, 122, 121, 068, 070 (+2 catch-up slots) | 111 This is Sparta (3D); 108 wrestling bracket; 112 Cossacks (3D); 068 ZIN; 070 Cookie Click |
| 10 | 29 Dec, only if batches 1-9 closed green | Specs from P14 | 140, 158, 139, 151, 166, 155, 157, 138, 144, 162 | 140 Dracula; 158 alien invasion; 166 the Custerdome |
| Freeze | 29 Dec evening | none | Everything the trailer shows is finished and loads with a clean log | trailer source list handed to the trailer lane |
| Final | 30-31 Dec | none | 30 Dec: trailer (other lane), full load test. 31 Dec: Kaiserreich combined load, Workshop text, release package | none |

Waiting for after release (spec-less, not in batch 10): 125, 134, 137, 141, 142, 143, 145, 146, 147, 148, 152, 153, 154, 156, 159, 160, 161 (duplicate of 090), 164, 165.

Unresolved spec items to settle on the batch's day: 038 Crusade Council GUI gate, 071 state mapping and characters, 077 super-event audio licence, 085 and 103 open questions, 104 native rule writer gate, 107 class, level and cluster, 108 Sparta owner, 115 design.
