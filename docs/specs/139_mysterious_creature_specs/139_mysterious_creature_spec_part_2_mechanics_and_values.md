# Event 139 Mysterious creature, part 2: mechanics and values

Constants in `common/script_constants/mysterious_creature_constants.txt` as `constant:mysterious_creature.<key>`. Values are proposals.

## Persistent values

| Value | Scope | Range | Meaning |
| --- | --- | --- | --- |
| Fear | Country that hosts the creature (and neighbors it has touched) | 0 to 100 | Public dread. |
| Trail | Per creature | 0 to 100 | How close the hunters are. |

Knowledge about the species is hidden and derived from Sightings; it is not a third meter.

## Feeding cycle

Per cycle (`cycle_days`, 10 for AI-only fronts and 8 for a human host):
- Crop loss: a food shock of strength `feed_food_shock` to the state through the famine system's shock input (see README question 4), so the state's Food Security reacts through the shared formula and no private food number exists.
- Deaths: exact civilian loss of `feed_loss_ppm` per million residents, applied through `apply_exact_state_civilian_population_loss` and entered in the Deaths ledger under the cause Creature.
- Fear: `fear_gain_feed`, plus `fear_gain_witnessed` when the state holds a city with victory points.
- Sighting: a flag on the state records the day. Sightings add `knowledge_per_sighting` to hidden Knowledge.
- State modifier "Feeding Ground" for `feeding_ground_days`: production and infrastructure malus.

Fear decays by `fear_decay_per_month` when no feeding occurred in the host in the past 30 days. Fear effects by threshold, applied as one dynamic modifier on the host:

| Fear | Name | Effect |
| --- | --- | --- |
| 25 to 49 | Unease | Small stability malus |
| 50 to 79 | Panic | Stability and war support malus, civilian factory output malus |
| 80 to 100 | Hysteria | Larger stability malus, conscription penalty in feeding regions, increased partisan pressure |

Values at the caps: `fear_stability_cap` -0.15, `fear_war_support_cap` -0.10, `fear_output_cap` -0.08.

## Species

Five species, equal draw. Each has a terrain preference, a weakness and a resistance among the five responses of part 3.

| Species | Prefers | Weakness | Resists |
| --- | --- | --- | --- |
| Marsh Thing | Marsh, jungle, rivers | Traps | Hunters |
| Mountain Stalker | Mountain, hills | Night Watch | Aerial Search |
| Wing | Any, prefers open plain | Aerial Search | Traps |
| Burrower | Plains, farmland | Bait | Night Watch |
| Pack | Forest | Hunters | Bait |

Weakness gain multiplier `weakness_factor` 2.0, resistance multiplier `resistance_factor` 0.5.

## Knowledge and the picture

Knowledge thresholds change the event picture and the sighting text: below `knowledge_hint` it is shadows and tracks; at `knowledge_hint` the terrain preference is stated as a hunch; at `knowledge_reveal` the species and its weakness are named. Knowledge is not Trail: it only changes what the player is told. A Master Tracker advisor adds `tracker_knowledge` once.

## Trail

Gains by response per use (before weakness and resistance): Hunters `trail_hunters` 10, Traps `trail_traps` 8 (delayed 30 days, triggered only if the creature feeds in that state), Bait `trail_bait` 6, Aerial Search `trail_aerial` 8, Night Watch `trail_watch` 0 (it protects, see below). Trail cools `trail_cool_per_month` 4. At 100 the creature is cornered.

Night Watch: in the chosen state, the creature avoids feeding and Fear gain from that state drops by `watch_fear_reduction` 25 percent while the garrison stays.

## Final confrontation

Mission "Corner the Beast": hold `corner_divisions` divisions in the creature's state for `corner_days`, then one roll:
P(success) = `corner_base` 0.60 + `corner_weakness_bonus` 0.25 when the last Trail gain used the species' weakness + `corner_extra_divisions_bonus` 0.02 per division above the minimum (cap 0.10). Success slays the creature. Failure: Trail falls by `corner_fail_trail` 30, the garrison suffers `corner_loss_pct` casualties through manpower and equipment losses, and the creature moves immediately to a different state.

## Spoils

Slain creature: the host receives the Trophy spirit (stability, a small political power bonus), and a decision "Study the Carcass" grants one of: army experience, research bonus for `study_days`, or a political power payout. One use.

## Constants table

| Key | Proposed |
| --- | --- |
| cycle_days / cycle_days_player | 10 / 8 |
| player_target_weight_factor | 1.5 |
| feed_food_shock | 15 on the famine shock scale |
| feed_loss_ppm | 200 |
| fear_gain_feed | 4 |
| fear_gain_witnessed | 3 |
| fear_decay_per_month | 6 |
| feeding_ground_days | 60 |
| knowledge_per_sighting | 15 |
| knowledge_hint / knowledge_reveal | 30 / 70 |
| tracker_knowledge | 25 |
| terrain_match_weight | 3 |
| recent_state_penalty | 0.25 |
| spread_days | 240 |
| spread_trail_ceiling | 60 |
| spread_hops_max | 3 |
| creature_life_days | 900 |
| weakness_factor / resistance_factor | 2.0 / 0.5 |
| trail_hunters, traps, bait, aerial | 10, 8, 6, 8 |
| trail_cool_per_month | 4 |
| watch_fear_reduction | 0.25 |
| corner_divisions | 3 |
| corner_days | 10 |
| corner_base | 0.60 |
| corner_weakness_bonus | 0.25 |
| corner_extra_divisions_bonus | 0.02 per division, cap 0.10 |
| corner_fail_trail | 30 |
| corner_loss_pct | 0.15 |
| evo1_chaos_floor / evo1_cycles | 400 / 6 |
| evo2_chaos_floor | 600 |
| learn_trail_penalty | 8 |
| learn_avoid_days | 45 |
| brood_count | 2 |
| chaos_creature_fires | +1 |
| chaos_creature_slain | -1 |
| chaos_brood | +2 |
