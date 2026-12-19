# Event 151 Teleportation Experiment, part 3: decisions, AI and balance

Category `teleportation_program`, visible to the host while the program runs. Follow `chaos-redux-decisions-missions`; every decision has trigger tooltips and effect descriptions. The state-target decisions use the decision `target_array` and `target_trigger` pattern of vanilla targeted decisions (confirm the current syntax with `hoi4.reference_search` and a vanilla precedent through `hoi4.source_lookup`).

## Decisions

| Id | Availability | Cost | Effect |
| --- | --- | --- | --- |
| Run a Test | Cooldown ready, no test in flight, at least one Beacon | Test Division funding (real manpower and equipment), `test_pp` | Creates the Test Division and runs the outcome table toward the chosen Beacon |
| Calibrate the Array | Program running | `array_pp`, `array_steel` | Calibration up |
| Gate Transfer | Breakthrough active, 1 to 4 divisions in the chosen Gate state, destination Beacon | `transfer_pp`, fuel in proportion to divisions | Moves the stack |
| Shut Down the Project | Program running | None | Ends the program |
| Steal the Notes (optional) | An enemy of the host with an intelligence agency | `steal_pp` | Rival Program |

The window is the decision category: tooltip lines show Calibration, the outcome odds at the current Calibration as plain percentages (the odds are not a secret) and the next cooldown date. No custom GUI.

## AI

AI hosts run a test when the cooldown is ready and a destination exists. Beacon choice scores each candidate: `ai_front_weight` times a front-pressure value (enemy divisions adjacent to the state, from the shared strategic situation triggers), plus `ai_safe_weight` for states with no adjacent enemy, plus a bonus for overseas Beacons, minus a penalty if the origin Gate is closer than `ai_min_distance_states` (no pointless test). The AI does Calibrate the Array when Calibration is below `ai_calibrate_below` (60) and PP is above `ai_pp_reserve`. After the breakthrough the AI uses Gate Transfer when at least 2 reserve divisions sit in a Gate state and a front Beacon exists; it stages by the ordinary AI placement and a Gate state flagged as a reserve staging state. AI hosts shut down the program only when `program_max_tests` is reached. Review with `chaosx_ai_probability_auditor`.

## Arithmetic

Calibration gain per test at c = 20: 0.25 * 8 + 0.202 * 8 + 0.304 * 3 + 0.244 * 2 = 5.0. At c = 40 (arrive 0.40, loss 0.188, r = 0.412, delay 0.165, drift 0.247): 3.2 + 1.32 + 0.74 + 0.38 = 5.6. At c = 60: 4.4 + 1.02 + 0.57 + 0.26 = 6.25.
- Without Arrays: c after n tests is about 20 + 5.5 n, reaching 60 after 7 tests, or 21 months at 90-day cooldowns.
- With one Array per cooldown (+10): about 15.5 per test cycle, reaching 60 after 3 tests, about 9 months.
- Successes (Arrive or Delay) per test: 0.45 at c = 20, 0.565 at c = 40, 0.68 at c = 60. Three successes need about 5 tests (15 months) at the Array pace. The binding constraint is therefore successes, and the breakthrough arrives around month 12 to 15 for a committed host, 22 to 24 months without Arrays.
- Expected division losses over the first 6 tests: 0.244 + 0.22 + 0.19 + 0.17 + 0.15 + 0.13 = about 1.1 divisions.
- Chaos from a full program: 6 tests +6, one loss +3, breakthrough +10: about +19, mild.

## Representative scenarios

| Scenario | Setup | Expected |
| --- | --- | --- |
| A | AI Germany, front far from the Gate, Arrays on | Breakthrough about month 13; Gate Transfers move reserves to the east |
| B | Player USA, uses overseas Beacons for Pacific redeployment | Delay outcomes dominate early, Gate stacks of 4 reach Pacific Beacons in one step after the breakthrough |
| C | Player with one radar state only | No Beacon, so the event is not available |
| D | Radar of the destination captured between decision and arrival | The Beacon list is rebuilt; the division drifts to another Beacon, never to an enemy state |
| E | Host collapses after the breakthrough | Ruin bonus to the occupier; no tag or unit remains |
| F | Optional rival starts at 15 | Rival reaches 60 around month 22 without Arrays |

Use `hoi4.probability_analyze` (sweep on Calibration, compare before and after any tuning) and `hoi4.mechanic_test` for the table and the gains.
