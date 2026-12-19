# Event 151 Teleportation Experiment, part 1: core flow and targeting

All design is `unresolved`. Constants are named in part 2, in `common/script_constants/teleportation_experiment_constants.txt`.

## Engine basis

- `teleport_armies` (state scope): moves the armies in a state to a state, province or capital, with a `limit` evaluated for the army's owner. Vanilla precedents: `common/decisions/ICE.txt`, `RAJ_GOE.txt`, `common/national_focus/india_goe.txt`. Documented in the installed `effects_documentation.md`. It moves every army in the state that passes the limit, so the Gate Transfer must stage its divisions.
- `create_unit` with `division`, `owner`, `prioritize_location`, `id` and `count`, and `delete_unit` with `id`, `division_template`, `state` and `disband = no`. These carry the single-division Test Division, which is created with a stored id so it can be removed and recreated exactly.
- `divisions_in_state` (country trigger) checks the number of divisions in a state, used to enforce the Gate cap.
- The implementer confirms each of these with `hoi4.reference_search` before coding and records the retrieved lines.

## Host selection

Hosts are majors (and human players) that own at least two states with a `radar_station` building (a Gate or origin and a Beacon). Selection follows the individual crisis targeting rules (three-crisis cap, ticket curve, `docs/systems/event_system/individual_crisis_targeting.md`). The program counts as a package for as long as it runs. A single host runs the program; the event fires once per campaign.

## Beacons

A Beacon is any state the host controls, or an ally controls, that holds a `radar_station` building. Beacons are the only destinations; the list is rebuilt at each test, so losing a radar closes that Beacon. This ties the mechanic to a vanilla physical building and gives the player a map reason to build radars forward.

## Opening: the vanishing

On firing:
1. Fund and create the Test Division in the host's capital-region Gate state (the radar state with the most infrastructure): template "Test Division", `create_unit` with `id = constant:teleportation_experiment.test_unit_id`, manpower and equipment debited through the stockpile helpers (`stockpile_debit_helpers`). If funding is short, the unit spawns at the funded fraction.
2. After `opening_delay_days`, run the vanishing: `delete_unit` by id with `disband = no`, the report says "the division is gone".
3. The first test's outcome is forced to Delay with `first_limbo_days` of limbo. The division reappears at a random Beacon of the host with `returned_experience` extra experience. This opens the program with mystery and a safe first result.

## Program phases

| Phase | Entry | Exit | What happens |
| --- | --- | --- | --- |
| 1 Experiment | Opening return | Calibration and successes reach the breakthrough gates | Single-division tests, one per cooldown, each a decision with a Beacon target. |
| 2 Breakthrough | Evolution IV | Program ends | Gate Transfer unlocked, cooldown shortened, singles remain available. |
| 3 Wind-down | Program ends | | Cleanup, spirits, log row. |

## Endings

| Ending | Condition | Result |
| --- | --- | --- |
| Program closed | Host decision "Shut Down the Project" | Funding spirit removed, stability bonus, Chaos relief `chaos_shutdown` |
| Funding ends | `program_max_tests` single tests or `program_max_transfers` Gate Transfers done | Same as closed |
| Host collapses | Host capitulates or ceases to exist | Program ends, Gate state flagged `teleportation_gate_ruin` (a one-time scavenging reward to the occupier, see part 2) |

Nothing can force the program on: the host decides each test.

## Evolution IV Breakthrough

Entry conditions: Calibration at or above `breakthrough_calibration`, at least `breakthrough_successes` Arrive or Delay outcomes, and Chaos at or above `breakthrough_chaos_floor`. On entry: the Gate Transfer decision unlocks, the cooldown becomes `cooldown_days_breakthrough`, a news picture fires and the log records the evolution. The toggle in Event Details disables the breakthrough path independently.
