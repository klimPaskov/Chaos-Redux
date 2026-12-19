# Event 158 acceptance matrix

Evidence kinds: R = HOI4 Agent Tools render, S = `hoi4.scenario_test`, M = `hoi4.mechanic_test`, V = script check, F = the daily fire test. No agent plays the game. All rows planned and unrun.

| ID | Item | Evidence |
| --- | --- | --- |
| T-01 | Host selection: every human first, distinct countries, cap of three crises respected | S |
| T-02 | Truth draw: alien count in 3 to 5, tell slots drawn with 0.70 and 0.25, stored once | M |
| T-03 | Investigation reveals the true slot, once per slot, honours cooldown | S |
| T-04 | Verdict matrix of part 2 (alien and human, welcome, quarantine, none) | S |
| T-05 | Reconsider and release costs, stability and spirit memory | S |
| T-06 | Contact growth 4 per welcomed alien per month, drop 25 per removal, clamp 0 to 100 | M |
| T-07 | Signal Euphoria applied and removed on each ending | S |
| T-08 | Arrival atomic: Collective tag, state flips, units, wars, Chaos, super-event | S, V |
| T-09 | Quarantined aliens and human Girls produce no cell | S |
| T-10 | Collective end returns states through the coordinator | S |
| T-11 | Share Findings gives one free reveal to the receiver's Girl | S |
| T-12 | Evolution I adds four Girls, redraws only the new Girls | S |
| T-13 | Evolution toggles independently honoured | S |
| T-14 | AI judgement accuracy near 0.79 (arithmetic of part 3) and ideology factors | `hoi4.probability_analyze`, M |
| T-15 | Scenarios A to F of part 3 | S |
| T-16 | Dossier window states and resolutions | R (`hoi4.gui_render`) |
| T-17 | No lyric, quotation or paraphrase of the song in any file, key or art prompt | V (text search of the package, localisation and docs) |
| T-18 | Event chain graph, actor mapping and details | R (`hoi4.event_render`), V |
| T-19 | Collective tag file and cell states consistent with the map | `hoi4.map_inspect` |
| T-20 | Pictures, portraits, flag, icons present and sized | `hoi4.image_audit`, `hoi4.image_validate` |
| T-21 | Localisation keys, BOM, no raw flags in tooltips | V |
| T-22 | Entry event `chaosx.nr158.1` fires in the daily test overlay | F |
| T-23 | Docs, spreadsheet row and CSV export aligned | V |
