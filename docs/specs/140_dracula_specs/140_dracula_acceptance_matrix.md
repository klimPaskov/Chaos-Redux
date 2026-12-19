# Event 140 acceptance matrix

Evidence kinds: R = HOI4 Agent Tools render, S = `hoi4.scenario_test`, M = `hoi4.mechanic_test`, V = script check (`hoi4.script_validate`, `.tools/check.py`), F = the daily fire test. No agent plays the game. All rows are planned and unrun.

| ID | Item | Evidence |
| --- | --- | --- |
| D-01 | Entry fires for the controller of state 84; unavailable with no controller | S, F |
| D-02 | Target cap of three crises honoured; player warden gets the 1.25 factor | S |
| D-03 | Terror arithmetic matches part 3 (month 12 value 65.5, month 18 about 100) | M |
| D-04 | Suppression cap of 3.0 and garrison blocks | M |
| D-05 | Ring losses use the exact-loss helper and appear in Deaths with cause | S |
| D-06 | Expedition roll 70/30 and Hunt gains; Professor factor | M, `hoi4.probability_analyze` |
| D-07 | Hunt 100 ends phase 1 and clears Terror and spirits | S |
| D-08 | Terror 100 with Hunt 59 founds the kingdom; Hunt 60 triggers Last Stand | S |
| D-09 | Founding is atomic: tag, state flips at or above 40 local Terror, Count unit, war, Chaos, super-event | S, V |
| D-10 | Count template locked, one battalion, leader traits present | V, S |
| D-11 | Count absent without coffin withers kingdom after 90 days; coffin restore capped at 2 | S |
| D-12 | Voyage deletes and recreates the Count; not counted as slain | S |
| D-13 | Fear of Dracula applies to neighbors and lifts by each of the three confront routes | S |
| D-14 | Evolution II and III thresholds and their independent toggles | S |
| D-15 | Kingdom broken: states return through the liberation coordinator, Fear removed | S |
| D-16 | AI warden, AI Hungary, player Germany and Tithe scenarios of part 3 | S, `hoi4.probability_analyze` |
| D-17 | All decisions: trigger tooltips, cost debit once, cooldowns | S, V |
| D-18 | Event pictures, icons, portraits, flag, super-event present and sized | `hoi4.image_audit`, `hoi4.image_validate` |
| D-19 | Window layout at the supported resolutions | R (`hoi4.gui_render`) |
| D-20 | Event chain graph, log actor mapping, details text keys | R (`hoi4.event_render`), V |
| D-21 | Tag file, ring states and flips consistent with the map | `hoi4.map_inspect` |
| D-22 | Localisation keys and BOM, no raw flags in tooltips | V |
| D-23 | Entry event `chaosx.nr140.1` fires in the daily test overlay without error | F |
| D-24 | Docs, spreadsheet row and CSV export aligned after implementation | V (`export_event_catalog_csv.py`) |
