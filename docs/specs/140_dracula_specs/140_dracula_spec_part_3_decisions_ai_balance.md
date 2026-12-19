# Event 140 Dracula, part 3: decisions, missions, AI and balance

Follow `chaos-redux-decisions-missions` for implementation. Costs are named constants; every decision has a trigger tooltip and effect description. Decisions are listed once here, with category `dracula_hunt` (warden and neighbors), and `dracula_court` (the kingdom).

## Decisions for the warden (category dracula_hunt)

| Id | Purpose | Cost | Effect | Cooldown |
| --- | --- | --- | --- | --- |
| Hunting Expedition | Send hunters into the ring | `expedition_manpower_k` manpower, `expedition_pp` political power, `expedition_equipment` small arms | Roll `expedition_success_pct`: success Hunt `+expedition_hunt_success`, failure Hunt `+expedition_hunt_failure` and `expedition_loss_k` manpower lost | `expedition_cooldown_days` |
| Fortified Villages | Raise stone, garlic and lamps | Construction slots in a ring state (one civilian factory worth, taken from the real build queue) | Terror suppression for `fortified_days` | `fortified_cooldown_days` |
| Evacuate the Valleys | Move residents out | Uses the migration system request with a ring state as origin | Reduces ring population exposed, grants `evacuation_suppression` | Per migration rules |
| Summon the Professor | Recruit Van Helsing | `professor_pp` | Adds the advisor "Professor Van Helsing": Hunt gains from expeditions multiplied by `professor_hunt_factor`. One-time. | Once |
| Tithe | Pay the Count's price | `tithe_deaths_k` civilian deaths in a ring state, Condemnation exposure, Deaths ledger entry | Terror gain halved for `tithe_days`; Hunt unchanged | `tithe_cooldown_days` |
| Burn the Coffin | Destroy a known coffin (phase 3 only) | `burn_manpower_k`, an owned or occupied coffin state | Removes that coffin | Per coffin |

Missions (timed objectives, native `mission` syntax):
- The Stake, phase 3: hold state 84 for `stake_hold_days` with at least `stake_divisions` divisions in it while the Count unit is present; success deletes the Count and starts the coffin grace clock; failure resets progress.
- Close the Passes, neighbors: keep `pass_divisions` divisions in the border states for `pass_days`; success removes Fear of Dracula for that country.
- The Coffin Ship, kingdom: hold a coastal port for `voyage_mission_days`; success sails the Count and levies to England.

## Decisions for neighbors (category dracula_hunt)

- Seal the Border: diplomatic cost, reduces refugee and Thrall movement across the border for `seal_days`.
- Join the Hunt: send `join_hunt_hunt_gain` Hunt to the warden's ring; costs manpower; available to any non-hostile neighbor, giving a rare reason for the AI to cooperate with the warden.

## Decisions for the kingdom (category dracula_court)

| Id | Purpose | Cost | Effect |
| --- | --- | --- | --- |
| Raise the Thralls | Levy | `blood_thrall_cost` Blood, manpower from held states | New battalions in held states |
| Rise from the Coffin | Resurrect | `blood_coffin_cost` Blood | Count recreated at a coffin state, Hunt loss |
| Darken the Land | Spread terror | Blood | Raises Fear scaling and enemy war support malus for `darken_days` |
| Set Sail | Begin the Voyage | `blood_voyage_cost` Blood | Starts The Coffin Ship |

## AI

AI warden uses `ai_will_do` with a MTTH-style base from `chaos-redux-mtth` if clutter needs reduction. Weight for Hunting Expedition: base `ai_expedition_base` multiplied by 1 when manpower is above `ai_manpower_reserve_k`, by 0.5 when at war with a major, by 2 when Terror is above 50. Tithe weight is zero for democracies and `ai_tithe_weight` for any country at war with a major, so a few AI wardens will make the dark bargain. Join the Hunt weight rises with the neighbor's Fear stage. The kingdom's AI strategy: priority 1 war on the former warden, then Thralls, then Coffin when no Count, then Set Sail once Blood exceeds the Voyage cost, and an `add_ai_strategy` conquest weight against England in phase 4. Review with `chaosx_ai_probability_auditor` before completion.

## Balance arithmetic

Notation: Terror at month n with no response.
- Months 1 to 12: gain 3.0 + 0.25n; cumulative after 12 months = 36 + 0.25 times 78 = 55.5, plus start 10 gives 65.5.
- Months 13 onward: gain 6.0 (cap 3.0 escalation); Terror reaches 100 at about month 18.
- Expedition expected Hunt per attempt = 0.70 times 20 + 0.30 times 5 = 15.5; one expedition per 30-day cooldown needs 6.5 expeditions, about 7 months, by which time unresponded Terror would be 10 + 21 + 0.25 times 28 = 38.
- With Professor (factor 1.5): expected 23.25 per attempt, 4.3 expeditions, about 5 months.
- Suppression of 3.0 (full garrison and villages) reduces gain to 0 to 3.0 early and keeps Terror below 100 for roughly the whole of phase 1.
- Ascension needs Hunt below 60 at Terror 100; an expedition every other month (average Hunt gain 7.75 per month) reaches Hunt 60 by month 8 and prevents ascension in the unresponded timeline.

## Representative scenarios

| Scenario | Warden | Expected outcome |
| --- | --- | --- |
| A | AI Romania, at peace, 400k manpower | Expeditions from month 1, Count slain around month 8 to 10 in most runs; roughly one run in six reaches Terror 100 after unlucky rolls, with Last Stand rescue at Hunt at or above 60 |
| B | AI Hungary at war with Yugoslavia and USSR | Expeditions suppressed by war weighting; Terror reaches 100 near month 18 in most runs; kingdom founded |
| C | Player Germany after taking Romania, full war | Player clock 1.25 times faster, Terror reaches 100 near month 14 if ignored; a player making one expedition per cooldown wins before month 10 |
| D | AI warden with Tithe weight active | Terror growth halves while Tithe runs; Deaths ledger and Condemnation costs make it a poor long-term choice and keep the kingdom later |
| E | Kingdom founded, former warden is a minor | Kingdom conquers its former warden in 3 to 5 months, then reaches the Voyage thresholds |

Use `hoi4.probability_analyze` (compare, sequence) on the expedition roll and the ascension roll, and `hoi4.mechanic_test` on the Terror arithmetic. Record before and after values if any AI weight is changed.
