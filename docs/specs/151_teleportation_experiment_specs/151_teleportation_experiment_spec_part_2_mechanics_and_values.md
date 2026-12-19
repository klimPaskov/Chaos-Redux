# Event 151 Teleportation Experiment, part 2: mechanics and values

Constants: `constant:teleportation_experiment.<key>`; fields that reject constants take a variable assigned from them first. Values are proposals.

## Persistent values

| Value | Scope | Range | Meaning |
| --- | --- | --- | --- |
| Calibration | Host | 0 to 100 | How well the laboratory controls the effect. |

Successes and test counts are bookkeeping variables, not player-facing meters. The cooldown is the decision cooldown.

## Test Division

One template "Test Division", locked, built of `test_division_battalions` (6) infantry battalions of the host's current infantry equipment generation, no support. It is created at a tested Gate state. The division's cost is real: manpower and equipment debited from the host. It is then a reinforcement: when it reappears it is a normal division, so a successful test is free movement and a loss is a spent division.

## Single test outcome table

For Calibration c, the probabilities are:
- p_arrive = 0.10 + 0.0075 c
- p_loss = max(0.02, 0.30 - 0.0028 c)
- the remainder r = 1 - p_arrive - p_loss is split: p_delay = r times `delay_share` (0.4), p_drift = r times (1 - `delay_share`).

| Outcome | Result |
| --- | --- |
| Arrive | The division is recreated in the target Beacon state at once with `create_unit`; Calibration `+calibration_arrive` |
| Delay | The division is deleted now and recreated at the target after `limbo_days_min` to `limbo_days_max` days; Calibration `+calibration_delay` on return |
| Drift | Recreated at a random other Beacon (host or ally) now; Calibration `+calibration_drift` |
| Loss | Never returns; Calibration `+calibration_loss`; Chaos `chaos_loss`; one report |

Table at selected Calibration: c = 20 gives arrive 0.25, loss 0.244, delay 0.202, drift 0.304; c = 60 gives arrive 0.55, loss 0.132, delay 0.127, drift 0.191 (r = 0.318); c = 100 gives arrive 0.85, loss 0.02, delay 0.052, drift 0.078.

All outcomes add `tension_per_test` world tension and Chaos `chaos_per_test`.

## Calibrate the Array

A paid decision (`array_pp`, `array_steel`) gives Calibration `+array_calibration` with its own cooldown (`array_cooldown_days`). It never changes outcome tables directly; only Calibration.

## Gate Transfer (after the breakthrough)

The host stages divisions in a Gate state (a host-owned state with a `radar_station` and a Beacon in the destination) and runs the decision. Conditions: `divisions_in_state` in the Gate state at least 1 and at most `gate_cap_divisions` (4) so the whole stack is accounted, the Gate is not under attack, and the destination is a Beacon within the host's or ally's control.
Effect: `teleport_armies` from the Gate to the destination state with `limit = { tag = host }`. Outcomes are scaled by Calibration plus `gate_calibration_bonus`: Arrive at the target with probability `gate_arrive_base` (0.80) + 0.002 c capped at `gate_arrive_cap` (0.97), otherwise Drift to a random Beacon. There is no Loss and no Delay. Every Gate Transfer applies a host-wide dynamic modifier "Displacement Shock" for `shock_days` (10): organization recovery malus and defense malus scaled by the number of divisions moved, so the stack cannot step off the gate into a counterattack for free.

Cooldown after breakthrough: `cooldown_days_breakthrough` (45); a failed or aborted attempt does not consume the cooldown.

## Ruin

If the host collapses with a Gate state, the state receives a one-time modifier for the occupier: `ruin_research_bonus` research bonus for `ruin_days` (flavor spoils); no tag, unit or building is created.

## Optional rival hook (README question 2)

A second major at war with the host can pay `steal_pp` to begin a Rival Program limited to single tests with starting Calibration `rival_calibration` (15) and no Gate Transfer. Only one rival can exist; it never fires its own opening or evolution.

## Constants table

| Key | Proposed |
| --- | --- |
| test_unit_id | next free unit id (`hoi4.mod_index mode = next_id`) |
| test_division_battalions | 6 |
| opening_delay_days | 3 |
| first_limbo_days | 20 |
| returned_experience | 0.10 |
| cooldown_days | 90 |
| cooldown_days_breakthrough | 45 |
| calibration_start | 20 |
| calibration_arrive / delay / drift / loss | 8 / 8 / 3 / 2 |
| delay_share | 0.4 |
| limbo_days_min / max | 5 / 30 |
| array_pp / array_steel | 40 / 100 |
| array_calibration | 10 |
| array_cooldown_days | 30 |
| breakthrough_calibration | 60 |
| breakthrough_successes | 3 |
| breakthrough_chaos_floor | 200 |
| gate_cap_divisions | 4 |
| gate_calibration_bonus | 15 |
| gate_arrive_base / cap | 0.80 / 0.97 |
| shock_days | 10 |
| program_max_tests | 24 |
| program_max_transfers | 12 |
| tension_per_test | 0.5 world tension points |
| chaos_per_test | +1 |
| chaos_loss | +3 |
| chaos_breakthrough | +10 |
| chaos_shutdown | -3 |
| ruin_research_bonus / ruin_days | 0.10 / 180 |
| steal_pp / rival_calibration | 75 / 15 |
