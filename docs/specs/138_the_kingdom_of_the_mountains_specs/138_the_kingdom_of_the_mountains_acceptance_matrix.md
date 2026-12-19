# Event 138 The Kingdom of the Mountains, acceptance matrix

Each case cites the spec items it proves and names one primary evidence class.
R is a HOI4 Agent Tools render (`hoi4.event_render`, `hoi4.gui_render`, `hoi4.map_inspect`, `hoi4.focus_render`).
T is a `hoi4.scenario_test` or `hoi4.mechanic_test`, fed by probability tooling where named.
S is a script check (`hoi4.script_validate`, `hoi4.decision_inspect`, `hoi4.impact_inspect`, `hoi4.package_check` or `python -B .tools/check.py quick`).
F is the daily fire test, in which a test overlay fires every event id and no agent plays the game.
All cases are planned and unrun.

| Case | Proves | Setup and pass condition | Evidence |
| --- | --- | --- | --- |
| ACC138-01 | E138-S026, E138-S027, E138-S028, E138-S031 | The generator output equals a fresh render under `--check` and a state outside the installed map is reported | S |
| ACC138-02 | E138-S029, E138-S030 | Render the classified states. The render matches the stored list and the count, continent split and top ten hosts are recorded | R |
| ACC138-03 | E138-S032, E138-S033, E138-S034, E138-S035, E138-S037 | Fixtures of three countries pick by the weighted shortlist, honour every exclusion and leave the event unselectable when the pool is empty | T |
| ACC138-04 | E138-S036, E138-S050 | A human founder who declines is removed and the next candidate is offered. Every human receives the founding report | T |
| ACC138-05 | E138-S023, E138-S038, E138-S039, E138-S041, E138-S043 | The founder keeps its states, army and leader, changes tag and name by ideology, moves its capital when needed and cannot found twice | T |
| ACC138-06 | E138-S044, E138-S045, E138-S046, E138-S047, E138-S048, E138-S049 | Claims cover every matching state not owned, the Near and Distant split matches the graph, reserved states cannot be transferred and a hook fires only for registry states | T |
| ACC138-07 | E138-S058, E138-S059, E138-S060, E138-S061, E138-S062, E138-S063 | Peaks Doctrine modifiers resolve from constants, fort levels apply at founding and after acquisition, and the Guard divisions appear in matching states | S |
| ACC138-08 | E138-S066, E138-S067, E138-S068 | Moods change at the stated Allegiance values and the host event offers its three options | T |
| ACC138-09 | E138-S069, E138-S070, E138-S071, E138-S072, E138-S073, E138-S176, E138-S177 | The tempo numbers of 14, 70 and about 9 months and the garrison break-even hold. A frozen state does not move | T |
| ACC138-10 | E138-S074, E138-S075, E138-S076, E138-S078 | A Compact cannot cede a capital, a last matching state or a reserved state and a completed one moves owner and controller together | T |
| ACC138-11 | E138-S079, E138-S080, E138-S081, E138-S082, E138-S083 | Each answer changes Allegiance, opinion, wargoal and costs as written and the monthly cap holds | T |
| ACC138-12 | E138-S085, E138-S086 | The spirit appears at the share, persists above the hold value and is removed below it | T |
| ACC138-13 | E138-S099, E138-S100, E138-S101, E138-S103, E138-S120, E138-S121, E138-S122, E138-S123 | Render the focus tree. Lanes converge at the Assembly, the exclusions hold and the fork is gated | R |
| ACC138-14 | E138-S091, E138-S092, E138-S093, E138-S094, E138-S095, E138-S096, E138-S097 | The founder's laws, research, wars and subjects survive the identity change and the old tree is swapped with the refund | T |
| ACC138-15 | E138-S133, E138-S134, E138-S136, E138-S137, E138-S138, E138-S141, E138-S142, E138-S143 | Each evolution applies through both entry paths and the Crown and Federal Charter exclude each other | T |
| ACC138-16 | E138-S145, E138-S146, E138-S147, E138-S148, E138-S149, E138-S150, E138-S151, E138-S152, E138-S153, E138-S154, E138-S155, E138-S156, E138-S157, E138-S158, E138-S159 | Every decision and mission has its trigger, nonstandard cost, tooltip and cleanup | S |
| ACC138-17 | E138-S162, E138-S163, E138-S166, E138-S167, E138-S169, E138-S170, E138-S171, E138-S172, E138-S173, E138-S174, E138-S175 | Every scenario ordering and limit holds with `analysis = sweep` and `compare` | T |
| ACC138-18 | E138-S178, E138-S180, E138-S181 | No host loses more than the cap in a year, Roof of the World cannot be reached by transferring one state repeatedly and a host gains no benefit | T |
| ACC138-19 | E138-S182, E138-S183, E138-S184, E138-S185, E138-S186, E138-S187, E138-S188 | No script writes another owner's ledger and the listed manifests are recorded in the handoff | S |
| ACC138-20 | E138-S193, E138-S194, E138-S195, E138-S196, E138-S197, E138-S198 | Awards fire once per state or country, respect the relief cap and never repeat a native annexation or war award | T |
| ACC138-21 | E138-S199, E138-S200, E138-S201, E138-S202 | Render the History row, the Event Details view and the optional map mode | R |
| ACC138-22 | E138-S211, E138-S212, E138-S213, E138-S214, E138-S215, E138-S216, E138-S217, E138-S218, E138-S222 | Every sprite exists at its family size, flags have three sizes and `hoi4.image_audit` reports no cross-family reuse | S |
| ACC138-23 | E138-S225, E138-S226, E138-S227, E138-S228, E138-S229 | Each achievement unlocks only on its conditions and each disqualifier blocks it | T |
| ACC138-24 | E138-S210, E138-S139 | If accepted, the super-event fires only after the consequence gate | T |
| ACC138-25 | E138-S051, E138-S024 | The daily fire test fires the founding, a host event, a pulse and each evolution entry without script errors | F |
