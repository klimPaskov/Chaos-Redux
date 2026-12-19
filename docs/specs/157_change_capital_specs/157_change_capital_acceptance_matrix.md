# Event 157 Change capital, acceptance matrix

Each case cites the spec items it proves and names one primary evidence class.
R is a HOI4 Agent Tools render (`hoi4.event_render`, `hoi4.gui_render`, `hoi4.map_inspect`).
T is a `hoi4.scenario_test` or `hoi4.mechanic_test`, fed by probability tooling where named.
S is a script check (`hoi4.script_validate`, `hoi4.decision_inspect`, `hoi4.impact_inspect`, `hoi4.package_check` or `python -B .tools/check.py quick`).
F is the daily fire test, in which a test overlay fires every event id and no agent plays the game.
All cases are planned and unrun.

| Case | Proves | Setup and pass condition | Evidence |
| --- | --- | --- | --- |
| ACC157-01 | E157-S022, E157-S025, E157-S026 | Fire in a world of twelve countries. Every roster country has a stored plan before the first capital changes, and a forced planning failure leaves every capital unchanged | T |
| ACC157-02 | E157-S023, E157-S118, E157-S117, E157-S116 | Open a coordinator plan, an impact transaction and a Shuffle relocation on three countries. Each is deferred, retried and finally drawn once | T |
| ACC157-03 | E157-S030, E157-S031, E157-S032, E157-S033, E157-S036 | Pools covering each tier, a crater state, a reserved state and a two-state country give the stated tier, exclusions and no draw | T |
| ACC157-04 | E157-S034, E157-S035, E157-S037 | A declared pool drawn ten thousand times by `analysis = simulate` shows no bias and a reroll excludes the first draw | T |
| ACC157-05 | E157-S027, E157-S054, E157-S029, E157-S115 | Two humans answer in different orders and one lets the window lapse. Answers stay hidden until commit and the lapse applies Move at once | T |
| ACC157-06 | E157-S051, E157-S052, E157-S053, E157-S055 | Each answer applies its cost, freeze and strain stage. Render the answer event with full tooltips | R |
| ACC157-07 | E157-S046, E157-S047, E157-S048, E157-S049 | Five fixture states produce the listed scores and bands and the Seat spirit matches the band | T |
| ACC157-08 | E157-S056, E157-S057, E157-S058, E157-S060, E157-S102 | The 255 day war fixture gives 115 days with staging and a garrison and the stage replacement events fire on schedule | T |
| ACC157-09 | E157-S061, E157-S062, E157-S063, E157-S038, E157-S039, E157-S040 | The old capital keeps its victory point, Seat Denied clears on recapture and special countries behave as stated | T |
| ACC157-10 | E157-S043, E157-S042 | A second firing excludes the previous capital for the stated generations and discards a late event from the first generation | T |
| ACC157-11 | E157-S070, E157-S071, E157-S072, E157-S073 | Ministry seats are drawn without sharing a state, the link check reacts to a new railway and the public value shows one to three | T |
| ACC157-12 | E157-S075, E157-S076, E157-S077 | A Poor seat wanders on its timer, Fair stops it and the pre-fire opening draws a Primary and a Reserve | T |
| ACC157-13 | E157-S079, E157-S080, E157-S081, E157-S082 | A former capital with a victory point of five becomes Loyal and both resolutions end it | T |
| ACC157-14 | E157-S084, E157-S085, E157-S086, E157-S087, E157-S088, E157-S089, E157-S090, E157-S091, E157-S092 | Every decision and mission has its trigger, nonstandard cost, tooltip and cleanup | S |
| ACC157-15 | E157-S095, E157-S096, E157-S097, E157-S098, E157-S099, E157-S104, E157-S105, E157-S106, E157-S107, E157-S108, E157-S109 | Every scenario ordering and limit holds with `analysis = sweep` and `compare` | T |
| ACC157-16 | E157-S110, E157-S111, E157-S112, E157-S113, E157-S114, E157-S103 | The strain keeps a war economy able to defend, no answer keeps the old capital and the reroll worked example holds | T |
| ACC157-17 | E157-S122, E157-S123, E157-S124, E157-S125 | The implementation handoff holds one line per capital consumer and no pinned consumer is left | S |
| ACC157-18 | E157-S129, E157-S152 | If accepted, render the Seats of Government map mode with three legend states | R |
| ACC157-19 | E157-S130, E157-S131, E157-S132, E157-S133, E157-S134 | Awards fire once with the repeat factor, the monthly cap holds and no capitulation award is duplicated | T |
| ACC157-20 | E157-S136, E157-S137, E157-S138 | Render the History row and the Event Details relocation list | R |
| ACC157-21 | E157-S146, E157-S147, E157-S148, E157-S149, E157-S150, E157-S153 | Every sprite exists at its family size and `hoi4.image_audit` reports no cross-family reuse | S |
| ACC157-22 | E157-S155, E157-S156, E157-S157, E157-S158, E157-S159 | Each achievement unlocks only on its conditions and each disqualifier blocks it | T |
| ACC157-23 | E157-S024, E157-S019 | The daily fire test fires the event, an answer, a strain stage and each evolution entry without script errors | F |
