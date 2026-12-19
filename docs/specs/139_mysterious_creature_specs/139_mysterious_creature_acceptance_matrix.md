# Event 139 acceptance matrix

Evidence kinds: R = HOI4 Agent Tools render, S = `hoi4.scenario_test`, M = `hoi4.mechanic_test`, V = script check, F = the daily fire test. No agent plays the game. All rows planned and unrun.

| ID | Item | Evidence |
| --- | --- | --- |
| C-01 | Candidates are majors and human players; cap of three honoured; player weight and cycle | S |
| C-02 | Start state drawn from rural proxy weights | S, M |
| C-03 | Species equal draw, hidden until Knowledge reveal | M |
| C-04 | Cycle: food shock, exact deaths with the Creature cause in the Deaths ledger, Fear, Sighting flag | S |
| C-05 | Movement honours terrain weights, recent-state penalty and Night Watch exclusion | S, M |
| C-06 | Spread at day 240 with Trail below 60; hop cap 3; neighbor record carries half Trail | S |
| C-07 | Fear thresholds and caps of the dynamic modifier | M |
| C-08 | Trail gains, weakness 2.0 and resistance 0.5, cooling 4 per month | M |
| C-09 | Corner the Beast: success 0.60, 0.85 with weakness, 0.89 with two extra divisions; failure effects | M, `hoi4.probability_analyze` |
| C-10 | Lifetime cap at 900 days ends the event without a slain bonus | S |
| C-11 | Evolution I effects and Evolution II brood (three Trails, parent cornered last) | S |
| C-12 | Evolution toggles independent | S |
| C-13 | AI weights and manpower floor behaviour; scenarios A to F of part 3 | S, `hoi4.probability_analyze` |
| C-14 | Decisions: costs debited once, trigger tooltips, cooldowns | S, V, `hoi4.decision_inspect` |
| C-15 | Repeatable behavior: second firing on another host, weight recovery | S |
| C-16 | Famine shock adapter called with the intended scale and no parallel food counter | V, S |
| C-17 | Event chain graph and details text keys | R (`hoi4.event_render`), V |
| C-18 | Pictures, icons, advisor card present and sized | `hoi4.image_audit`, `hoi4.image_validate` |
| C-19 | Localisation keys, BOM, no raw flags in tooltips | V |
| C-20 | Entry event `chaosx.nr139.1` fires in the daily test overlay | F |
| C-21 | Docs, spreadsheet row and CSV export aligned | V |
