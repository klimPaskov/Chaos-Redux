# Event 144 Freedom or Death, acceptance matrix

Each case cites the spec items it proves and names one primary evidence class.
R is a HOI4 Agent Tools render (`hoi4.event_render`, `hoi4.gui_render`, `hoi4.map_inspect`).
T is a `hoi4.scenario_test` or `hoi4.mechanic_test`, fed by probability tooling where named.
S is a script check (`hoi4.script_validate`, `hoi4.decision_inspect`, `hoi4.impact_inspect`, `hoi4.package_check` or `python -B .tools/check.py quick`).
F is the daily fire test, in which a test overlay fires every event id and no agent plays the game.
All cases are planned and unrun.

| Case | Proves | Setup and pass condition | Evidence |
| --- | --- | --- | --- |
| ACC144-01 | E144-S023, E144-S024, E144-S025, E144-S041 | A world with reserved, planned and ordinary subjects builds the stated pool. The pool does not change during releases and fewer than five valid subjects makes the event unselectable | T |
| ACC144-02 | E144-S027, E144-S028, E144-S029, E144-S030, E144-S114, E144-S115, E144-S116 | The three worked examples give 83.6, about 51 and 14 from the constants and the snapshot is stored | T |
| ACC144-03 | E144-S031, E144-S032, E144-S035, E144-S117 | A pool of thirty yields at least twenty-one declarers, none below the hard floor, and the order is deterministic | T |
| ACC144-04 | E144-S033, E144-S034, E144-S131, E144-S136 | A human subject chooses Declare or Remain Loyal and a lapsed window declares | T |
| ACC144-05 | E144-S036, E144-S037, E144-S038, E144-S039, E144-S040, E144-S155 | The Front exists with the declarers, the highest Front Standing leads, a human in the top three is preferred and the faction works with and without the faction template content | T |
| ACC144-06 | E144-S020, E144-S021, E144-S022, E144-S138, E144-S043 | Released countries keep states, army, leader and laws and every release goes through the Event 063 primitive | T |
| ACC144-07 | E144-S042, E144-S147, E144-S148, E144-S149, E144-S139 | A plan of owner Event 144 locks, validates and cleans up with country rows only and a failed reservation is replaced before the first release | T |
| ACC144-08 | E144-S150, E144-S140, E144-S141, E144-S082, E144-S083, E144-S084, E144-S085 | A second plan with Event 006 follows the first, new countries keep their origin and an empty result releases nothing | T |
| ACC144-09 | E144-S049, E144-S050, E144-S051, E144-S052 | A human overlord receives the summary and the board, the bands hide the number and a lapsed pair takes the AI stance | R |
| ACC144-10 | E144-S053, E144-S054, E144-S055, E144-S056, E144-S057, E144-S058, E144-S059 | Each outcome applies its opinions, spirits, wargoals and cleanup | T |
| ACC144-11 | E144-S060, E144-S061, E144-S062, E144-S063, E144-S132, E144-S133 | An overlord with ten Fight stances starts four wars and queues six, the world starts at most six wars a day and allies are called into at most three wars | T |
| ACC144-12 | E144-S065, E144-S066, E144-S067, E144-S068, E144-S069, E144-S070, E144-S071, E144-S137 | Solidarity moves only through the listed causes, the bands apply their effects and the Front dissolves below three members | T |
| ACC144-13 | E144-S078, E144-S079, E144-S080 | Militia count follows the state formula and the equipment share, with the opening bonus when pre-fire | T |
| ACC144-14 | E144-S087, E144-S088, E144-S089, E144-S090, E144-S092 | The Death Clause applies, a separate peace breaks the oath, fatigue stacks to its cap and the Congress fires at its threshold | T |
| ACC144-15 | E144-S094, E144-S095, E144-S096, E144-S097, E144-S098, E144-S099, E144-S100, E144-S101, E144-S102, E144-S103, E144-S104, E144-S105, E144-S106, E144-S107, E144-S108, E144-S109, E144-S110 | Every decision and mission has its trigger, nonstandard cost, tooltip and cleanup | S |
| ACC144-16 | E144-S134, E144-S135 | Seized depots move only held equipment and no country declares twice | T |
| ACC144-17 | E144-S118, E144-S119, E144-S120, E144-S121, E144-S126, E144-S127, E144-S128, E144-S129, E144-S130 | Every scenario ordering and limit holds with `analysis = sweep` and `compare` | T |
| ACC144-18 | E144-S122, E144-S123, E144-S124, E144-S125 | The Front leader, members, invitees and Loyal Subjects follow their rules | T |
| ACC144-19 | E144-S151, E144-S152, E144-S153, E144-S154, E144-S156 | A Pact member becomes an Associate and stays in the Pact, origins are recorded and a non-subject is never in the pool | T |
| ACC144-20 | E144-S157, E144-S158, E144-S159, E144-S160, E144-S161, E144-S162 | The net Chaos of the firing day meets the target within the award limits and no native award is repeated | T |
| ACC144-21 | E144-S163, E144-S164, E144-S165, E144-S166 | Render the History row, the Event Details declarer list and the optional pressure map mode | R |
| ACC144-22 | E144-S175, E144-S176, E144-S177, E144-S178, E144-S179, E144-S180, E144-S184 | Every sprite exists at its family size and `hoi4.image_audit` reports no cross-family reuse | S |
| ACC144-23 | E144-S186, E144-S187, E144-S188, E144-S189, E144-S190 | Each achievement unlocks only on its conditions and each disqualifier blocks it | T |
| ACC144-24 | E144-S174, E144-S091 | If accepted, each super-event fires only after its consequence gate | T |
| ACC144-25 | E144-S047, E144-S046 | The daily fire test fires the declaration, a settlement pair, a queue promotion and each evolution entry without script errors | F |
