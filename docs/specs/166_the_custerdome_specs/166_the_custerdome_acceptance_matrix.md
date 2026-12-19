# Event 166 acceptance matrix

Evidence kinds: R = HOI4 Agent Tools render, S = `hoi4.scenario_test`, M = `hoi4.mechanic_test`, V = script check, F = the daily fire test. No agent plays the game. All rows planned and unrun.

| ID | Item | Evidence |
| --- | --- | --- |
| K-01 | Monthly sample runs from the existing Chaos Meter update only; no new all-country on_monthly | V, S |
| K-02 | Twelve calm samples (below 200) open the path; any breach closes it; equality at 200 is a breach | M, S |
| K-03 | Campaign starting after 1944, or Chaos Meter disabled: path unavailable | S |
| K-04 | Fires once on the first sample at or after 1 January 1945; resets major buildup; disabled setting defers | S |
| K-05 | Site order 388, 390, 381, 387; at-war or occupied owners skipped; retry and give-up | S |
| K-06 | Charter: host choice, compensation, AI weights; the Dome tag exists with its single state | S, V |
| K-07 | Join, leave, breach expulsion, fine, opinion and sanctions through the shared systems | S |
| K-08 | Dome Prosperity ramps from 0.25 to 1 over 6 months | M |
| K-09 | Treasury inflow, payout, cap and host factor match part 3 equilibria | M |
| K-10 | Duel probabilities at r = 0.5, 1, 2, 4; white peace including allies; no border change | M, S |
| K-11 | Retirement test and victory ending for that country only | S |
| K-12 | Pax Custeriana conditions; world-end toggles and the Disable World End interplay | S |
| K-13 | The Dome closes after 3 samples at or above 400 with payouts | S |
| K-14 | Evolution I and II, including settler transfers through the exact transfer primitive with conservation | S |
| K-15 | Evolution toggles independent | S |
| K-16 | AI joining, duel proposing and accepting, retiring, scenarios A to G | S, `hoi4.probability_analyze` |
| K-17 | Manual scenario with an id from the registry, launches the open Dome without the streak and awards no achievement | S, V |
| K-18 | Accord window states and resolutions | R (`hoi4.gui_render`) |
| K-19 | Event chain, endings and details | R (`hoi4.event_render`), V |
| K-20 | Tag file, site state release and cores | `hoi4.map_inspect` |
| K-21 | Super-event slots, pictures, flag, portrait, icons present and sized | `hoi4.image_audit`, `hoi4.image_validate` |
| K-22 | Localisation keys, BOM, no raw flags in tooltips | V |
| K-23 | Entry event `chaosx.nr166.1` fires in the daily test overlay through the manual path | F |
| K-24 | Docs, spreadsheet row and CSV export aligned | V |
