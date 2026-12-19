# Event 151 acceptance matrix

Evidence kinds: R = HOI4 Agent Tools render, S = `hoi4.scenario_test`, M = `hoi4.mechanic_test`, V = script check, F = the daily fire test. No agent plays the game. All rows planned and unrun.

| ID | Item | Evidence |
| --- | --- | --- |
| P-01 | Host needs two radar states and passes the crisis cap; unavailable otherwise | S |
| P-02 | Opening: Test Division funded from real stock, created with id, deleted after 3 days, forced Delay of 20 days, returns at a Beacon with experience | S |
| P-03 | Outcome probabilities at c = 20, 60, 100 match part 2 and sum to 1 | M, `hoi4.probability_analyze` |
| P-04 | Each outcome: Arrive, Delay (limbo 5 to 30), Drift (host or ally Beacon only), Loss | S |
| P-05 | Beacons rebuilt per test; captured radar removes its Beacon; no enemy-state landing | S |
| P-06 | Calibration gains per outcome and Array decision with cooldown | M |
| P-07 | Breakthrough conditions: Calibration 60, 3 successes, Chaos 200 | S |
| P-08 | Gate Transfer: 1 to 4 divisions, `teleport_armies` with owner limit, outcome 0.80 to 0.97, no Loss, no Delay | S |
| P-09 | Displacement Shock modifier scales with divisions moved and expires | S, M |
| P-10 | Cooldown 90 then 45 after the breakthrough; abort does not consume the cooldown | S |
| P-11 | Program ends: shut down, max tests, host collapse with Ruin bonus | S |
| P-12 | Evolution toggle independently disables the breakthrough | S |
| P-13 | AI Beacon scoring, Array use and Gate staging in scenarios A to F | S, `hoi4.probability_analyze` |
| P-14 | No divisions are created or destroyed outside the funded Test Division; manpower and equipment conserved | S, V |
| P-15 | Decisions: state targets, costs debited once, trigger tooltips, cooldown | S, V, `hoi4.decision_inspect` |
| P-16 | Effect syntax of `teleport_armies`, `create_unit`, `delete_unit` confirmed against the installed documentation and vanilla precedent | `hoi4.reference_search`, `hoi4.script_validate` |
| P-17 | Event chain graph, log and details | R (`hoi4.event_render`), V |
| P-18 | Pictures, icons, emblem present and sized | `hoi4.image_audit`, `hoi4.image_validate` |
| P-19 | Localisation keys, BOM, no raw flags in tooltips | V |
| P-20 | Entry event `chaosx.nr151.1` fires in the daily test overlay | F |
| P-21 | Docs, spreadsheet row and CSV export aligned | V |
