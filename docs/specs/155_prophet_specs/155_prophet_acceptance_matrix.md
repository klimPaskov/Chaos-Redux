# Event 155 Prophet, acceptance matrix

Each case cites the spec items it proves and names one primary evidence class.
R is a HOI4 Agent Tools render (`hoi4.event_render`, `hoi4.gui_render`).
T is a `hoi4.scenario_test` or `hoi4.mechanic_test`, fed by probability tooling where named.
S is a script check (`hoi4.script_validate`, `hoi4.decision_inspect`, `hoi4.impact_inspect`, `hoi4.package_check` or `python -B .tools/check.py quick`).
F is the daily fire test, in which a test overlay fires every event id and no agent plays the game.
All cases are planned and unrun.

| Case | Proves | Setup and pass condition | Evidence |
| --- | --- | --- | --- |
| ACC155-01 | E155-S027, E155-S028, E155-S029 | Fire the entry in a world with one warring and one peaceful country. The route record exists once, the origin is the peaceful country, and a second entry attempt changes nothing | T |
| ACC155-02 | E155-S032, E155-S033, E155-S039, E155-S040 | Walk twelve departures. Each stop is a neighbour, a sea-hop or the nearest unvisited country, none repeats, and the budget equals the formula | T |
| ACC155-03 | E155-S037 | Two human countries far from the origin. Both are visited before the budget ends | T |
| ACC155-04 | E155-S128, E155-S129, E155-S130, E155-S131 | Reproduce the worked example weights of 65, 27.5 and 7.5 percent and the three percent floor with `analysis = compare` | T |
| ACC155-05 | E155-S041, E155-S043, E155-S045 | Render the rumour, arrival and saying events with three options and the blocked tooltips for each missing cost | R |
| ACC155-06 | E155-S059, E155-S060, E155-S061, E155-S062 | Each response sets the starting Hearing, the benefit share and the opinion rule. Silence is absent for a calm minor country | T |
| ACC155-07 | E155-S048, E155-S055, E155-S054 | Leave a human event unanswered, save and reload mid-stay. Keep Quietly applies and the route index advances once | T |
| ACC155-08 | E155-S067, E155-S064, E155-S065, E155-S068, E155-S069 | A Heeded country reaches Devout after three pulses, an aggressor loses Hearing on a Quiet saying and a Hearing of 15 or less lapses the spirit | T |
| ACC155-09 | E155-S070, E155-S071, E155-S072 | A declaration of war by an oath holder produces Broken Saying. A declaration by any other country takes the early return and does no work | S |
| ACC155-10 | E155-S074, E155-S075, E155-S076, E155-S077, E155-S078, E155-S079, E155-S080 | The pool excludes recent repeats and each saying's modifiers, costs and owner calls resolve from constants | S |
| ACC155-11 | E155-S081, E155-S082, E155-S083, E155-S084, E155-S085, E155-S086, E155-S087 | Same for the second half. S10 reaches the liberation owner and S12 closes the nuclear projects | S |
| ACC155-12 | E155-S097, E155-S098, E155-S099 | The Following appears at Hearing 50 or more. A disciple decision gives a neighbour a Secondhand Saying within the spread cap. A pre-fire opening at 400 starts Devout | T |
| ACC155-13 | E155-S101, E155-S102, E155-S103, E155-S104 | The Echo follows one stop behind. Contested Faith halves both benefits and Settle the Dispute resolves it | T |
| ACC155-14 | E155-S106, E155-S107, E155-S108, E155-S109 | The final stop is the highest Strife country, accepted wars end through the White Peace owner and refused wars cost Hearing | T |
| ACC155-15 | E155-S112, E155-S113, E155-S114, E155-S115, E155-S120, E155-S121, E155-S123, E155-S124, E155-S125 | Every decision and mission has its trigger, nonstandard cost, tooltip and cleanup | S |
| ACC155-16 | E155-S137, E155-S138, E155-S139, E155-S140, E155-S141, E155-S142, E155-S143 | Every scenario ordering and limit holds with `analysis = sweep` and `compare` | T |
| ACC155-17 | E155-S144, E155-S145, E155-S146, E155-S148 | Benefit to burden ratios lie between 0.8 and 2.5 and no saying yields a free Chaos relief through Disavow | T |
| ACC155-18 | E155-S155, E155-S156, E155-S153, E155-S152, E155-S151, E155-S157, E155-S158 | No script writes another owner's ledger. Each call goes through the documented owner effect | S |
| ACC155-19 | E155-S165, E155-S166, E155-S167, E155-S168, E155-S169, E155-S170 | Awards fire once at the first pulse, respect the monthly cap and never repeat a peace or liberation award | T |
| ACC155-20 | E155-S172, E155-S173, E155-S174 | Render the Event Logs History row and the Event Details route view. The route lists countries, sayings and Reach | R |
| ACC155-21 | E155-S184, E155-S185, E155-S186, E155-S187, E155-S188, E155-S191 | Every sprite exists at its family size and `hoi4.image_audit` reports no cross-family reuse | S |
| ACC155-22 | E155-S194, E155-S195, E155-S196, E155-S197, E155-S198 | Each achievement unlocks only on its conditions and each disqualifier blocks it | T |
| ACC155-23 | E155-S183, E155-S110 | If accepted, the super-event fires only after the consequence gate | T |
| ACC155-24 | E155-S027, E155-S050, E155-S051 | The daily fire test fires the entry, a visit, a saying, a departure and the ending without script errors | F |
