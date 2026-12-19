# Event 140 Dracula, part 2: mechanics and values

Every number is a `script_constants` entry in `common/script_constants/dracula_constants.txt`, referenced as `constant:dracula.<key>`. Where a field rejects `constant:` (timed flags, `days =`), assign the constant to a variable first, per CLAUDE.md section 1 rule 9. Values are proposals.

## Persistent values

Two values only, so the player learns one tension.

| Value | Scope | Range | Meaning |
| --- | --- | --- | --- |
| Terror | Global variable, with a per-state shadow for ring states | 0 to 100 | How firmly the night owns the ring. |
| Hunt | Global variable | 0 to 100 | How close the warden's hunters are to the Count. |

Blood is a hidden kingdom resource (phase 3 onward), not a third player-facing meter; it is shown only inside the Count unit tooltip.

## Terror

Monthly Terror gain G = `terror_base_gain` + `terror_escalation_per_month` times months elapsed (capped at `terror_escalation_cap`) minus suppression, times `warden_player_gain_factor` when the warden is human, clamped to at least 0.

Suppression terms (each subtracts, total capped at `suppression_cap`):
- Garrison: `garrison_suppression_per_block` per `garrison_block_size` divisions the warden holds in ring states.
- Fortified Villages decision active: `fortified_villages_suppression`.
- Evacuation in progress through the migration system: `evacuation_suppression`.

Local state Terror splits the global value across ring states by weight `state_terror_weight` (heart 2, others 1).

Ring effects per month while phase 1 runs, per ring state:
- Exact civilian loss of `terror_loss_ppm` per million residents times local Terror over 100, applied through `apply_exact_state_civilian_population_loss`, entered in the Deaths ledger under the cause Dracula (same call pattern as Event 33).
- State modifier "Night Terror": stability and production malus scaled by local Terror through a dynamic modifier with the standard cost-modifier framework.
- Unrest: `terror_resistance_gain` added to local compliance pressure.

## Hunt

Hunt rises only by player or AI actions (part 3) and by battle. It falls only when the Count rises from a coffin (`coffin_restore_hunt_loss`). Reaching 100 in phase 1 slays the Count.

## Ascension rule

At Terror 100: kingdom founded if Hunt < `hunt_safe_threshold` (default 60); otherwise the Last Stand event decides: success chance = Hunt over 100 (60 percent at the threshold, up to 99 at Hunt 99), a single `random_list` roll with a failed roll founding the kingdom with the ring reduced to half its states.

## The Count unit

One unit, one battalion, no new 3D model.

| Part | Rule |
| --- | --- |
| Template | `Count Dracula`, one battalion of the existing infantry sub-unit, no support companies, unique name, locked from editing by `set_division_template_lock` |
| Spawn | `create_unit` in state 84 with `id = constant:dracula.count_unit_id` and a leader attached |
| Leader | Character "Count Dracula", corps commander, fictional portrait. Traits: Undying (organization recovery and defense bonus), Nightfall (large attack bonus at night, small penalty by day), Dread (adjacent enemy divisions lose organization). Traits are the source of his power, so the unit stays one ordinary battalion. |
| Detection | `has_template = "Count Dracula"` on the kingdom, checked each day; absent means the Count is slain, hidden (Voyage) or sitting in a coffin |
| Coffin | A kingdom state holds a coffin if it has a victory-point-bearing owned state flagged `dracula_coffin`. The Count recreated for free at a coffin state through the decision "Rise from the Coffin" (cost Blood) up to `coffin_restores_max` times. |
| Slain | Unit absent and no coffin state held: start the `coffin_grace_days` clock. At expiry the kingdom "withers": capitulation, Fear removed. |
| Hidden days | While on the Voyage the Count is deleted from the order of battle with `delete_unit` by id (disband = no), stored as a flag, and recreated on arrival. |

Spawn counts are not inflated: the Thrall levy is `thrall_per_flipped_state` battalions of infantry per flipped state using the existing Chaos Redux division spawn effect (see `docs/systems/` units notes and the `chaos-redux-units-divisions` skill) and counts as manpower pulled from the flipped states, so conservation holds.

## Blood

Blood is an integer pool of the kingdom: `blood_per_state_per_month` per held state, `blood_per_kill` per enemy division destroyed (observed through casualties delta, clamped), spent on Thrall levies (`blood_thrall_cost`), Coffin restoration (`blood_coffin_cost`) and the Voyage (`blood_voyage_cost`). The AI kingdom spends it by priority list in part 3. A human kingdom is not an expected case but must work through decisions.

## Fear of Dracula

National spirit with a dynamic modifier: war support `fear_war_support`, stability `fear_stability`, division recovery rate `fear_recovery_rate`, and a recruitment malus `fear_manpower_factor` on non-core states. All four scale with number of kingdom-held states adjacent to the country, capped at `fear_scale_cap`.

## Evolutions

| Evolution | Entry | Effect |
| --- | --- | --- |
| I The Vampire Kingdom | Kingdom founded | Tag, war, Count, Fear on neighbors, super-event |
| II Voyage to England | Kingdom holds `voyage_state_count` states or `voyage_days` since founding | Mission "The Coffin Ship", England war, hidden Count |
| III Night Over the World | Evolution II active, kingdom holds `night_state_count` states, Chaos at or above `night_chaos_floor` | Blood income doubles, Thrall levy every `night_levy_days`, world threat flag set, Fear on all neighbors |

Evolutions are logged individually in the event log, each with its own history row.

## Constants table

| Key | Proposed | Notes |
| --- | --- | --- |
| terror_start | 10 | Terror at fire |
| terror_base_gain | 3.0 | Per month |
| terror_escalation_per_month | 0.25 | Added per month elapsed |
| terror_escalation_cap | 3.0 | Cap on escalation term |
| warden_player_gain_factor | 1.25 | Shared harder-player rule |
| garrison_block_size | 10 | Divisions per suppression step |
| garrison_suppression_per_block | 1.0 | Per block |
| fortified_villages_suppression | 1.5 | While active |
| evacuation_suppression | 0.5 | While an evacuation runs |
| suppression_cap | 3.0 | Total |
| state_terror_weight | 2 heart, 1 other | |
| terror_loss_ppm | 400 | Per million residents per month at Terror 100 |
| terror_resistance_gain | 0.1 | Per day at Terror 100 |
| hunt_safe_threshold | 60 | |
| state_flip_terror | 40 | |
| coffin_grace_days | 90 | |
| coffin_restores_max | 2 | |
| coffin_restore_hunt_loss | 20 | |
| thrall_per_flipped_state | 2 | Battalions |
| blood_per_state_per_month | 5 | |
| blood_thrall_cost | 10 | |
| blood_coffin_cost | 40 | |
| blood_voyage_cost | 60 | |
| voyage_state_count | 6 | |
| voyage_days | 270 | |
| night_state_count | 12 | |
| night_chaos_floor | 600 | |
| night_levy_days | 60 | |
| confront_hold_days | 30 | |
| endless_night_days | 720 | |
| fear_war_support | -0.10 | At cap |
| fear_stability | -0.10 | At cap |
| fear_recovery_rate | -0.10 | At cap |
| fear_manpower_factor | -0.15 | Non-core |
| fear_scale_cap | 3 | Adjacent kingdom states counted |
| chaos_kingdom_founded | +25 | Chaos gain, one time |
| chaos_count_slain | -15 | Chaos relief, one time |
| chaos_per_flipped_state | +2 | |
| count_unit_id | next free unit id | Check `hoi4.mod_index mode = next_id` |
