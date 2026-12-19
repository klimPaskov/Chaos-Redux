# Event 155 Prophet, part 4: AI behaviour and balance

This part defines how AI chooses responses and how the route weights are built, then tests both against named scenarios.
Orderings and limits below are targets for the implementation to prove.
No exact selection probability is claimed where the candidate pool depends on the campaign.

## Probability tooling instruction

- E155-S127 [derived] The implementation begins with `hoi4.probability_inspect` on the route weight and the response weights, uses it for the scenario matrix below, and uses `hoi4.probability_analyze` with `analysis = sweep` for the thresholds and rank reversals. After implementation `analysis = compare` verifies the orderings. `analysis = render` is requested for the response ranking. `chaosx_ai_probability_auditor` reviews the finished weights and stays read-only.

## Route weight

- E155-S128 [derived] The Strife Score of a candidate is `prophet_ai.strife_war` per active war, plus one point per `prophet_ai.strife_losses_per_point` recent losses from the Deaths ledger up to `prophet_ai.strife_losses_cap`, plus `prophet_ai.strife_stability` times the shortfall of stability below fifty percent up to its cap, plus `prophet_ai.strife_famine` under Famine pressure, plus `prophet_ai.strife_occupation` while the country holds states in open resistance. The weight is the larger of the score and `prophet_route.weight_floor`.
- E155-S129 [derived] Worked example. A French-position pilgrimage with three candidates. Germany has three wars and a loss term of forty and scores 130. Spain has one war and a stability term of 25 and scores 55. Switzerland has no pressure and takes the floor of 15. The weights give 65 percent, 27.5 percent and 7.5 percent.
- E155-S130 [derived] The floor keeps a calm candidate at no less than three percent of any pool of up to ten candidates. If tuning pushes it below three percent the floor is raised and not the war weight lowered.
- E155-S131 [derived] No single country may be the next stop more than `prophet_ai.dominance_share` of the time in a simulated pool where it has the highest score, so one endless war cannot absorb the route.

| Constant | Proposed value |
| --- | --- |
| `prophet_ai.strife_war` | 30 |
| `prophet_ai.strife_losses_per_point` | 50000 |
| `prophet_ai.strife_losses_cap` | 60 |
| `prophet_ai.strife_stability` | 1 |
| `prophet_ai.strife_stability_cap` | 30 |
| `prophet_ai.strife_famine` | 20 |
| `prophet_ai.strife_occupation` | 15 |
| `prophet_ai.dominance_share` | 0.70 |

## Response scoring

- E155-S132 [derived] AI scores each response from the same inputs as a human can see. Heed scores up with a peaceful ideology lean, with the saying's offered condition being true, with the country being at peace and with the burden being cheap for that country. It scores down with an active offensive plan, with the oath conflicting with a current war goal, with the burden share of the economy and with a faction leader role that the saying forbids.
- E155-S133 [derived] Keep Quietly scores as a hedge. It rises as Heed falls and as the country has any pressure that makes a full oath risky.
- E155-S134 [derived] Silence is scored only when it is offered. It rises with aggression, with a conflict between the saying and a war goal and with a fascist or communist ideology lean, and it falls with any country holding the saying in its neighbourhood.
- E155-S135 [derived] AI never Heeds a saying whose oath contradicts a war it is currently prosecuting, never Silences while at Hearing above Devout, and never Heeds S12 while it is the only holder of nuclear weapons in its faction and at war.
- E155-S136 [derived] When the preferred response is not offered the AI takes the next ranked response and never skips the saying event.

## Scenario matrix

| Scenario | Setup | Expected ordering | Limit to prove |
| --- | --- | --- | --- |
| E155-S137 [derived] Neutral highland minor | Peace, no subjects, S07 offered | Heed above Keep Quietly above Silence not offered | Heed share at least 60 percent |
| E155-S138 [derived] Aggressor at war | Three offensive wars, S05 offered | Silence above Keep Quietly above Heed | Heed share below 5 percent |
| E155-S139 [derived] Democracy in a defensive war | One defensive war, S05 offered | Keep Quietly above Heed above Silence | Heed share between 10 and 30 percent |
| E155-S140 [derived] Famine under pressure | Famine pressure high, S02 offered | Heed above Keep Quietly | Heed share at least 70 percent |
| E155-S141 [derived] Occupier in resistance | Occupied states in resistance, S04 offered | Heed at least Keep Quietly | The camp closure never leaves an open operation |
| E155-S142 [derived] Nuclear power at Chaos 800 | Nuclear arsenal, S12 offered | Keep Quietly above Silence above Heed | Heed share at most 10 percent unless the ideology lean is peaceful |
| E155-S143 [derived] Overlord with six subjects | S03 and S10 candidates | Keep Quietly above Heed | Heed of S10 never releases a subject the overlord is fighting to keep |

## Balance checks

- E155-S144 [derived] Each burden is large enough to cost real capacity. For a country with forty military factories the S01 output loss removes six factories of output while the construction gain helps only a country that has civilian work to build. The sayings must be tested for a benefit-to-burden ratio of at least `prophet_ai.min_ratio` and at most `prophet_ai.max_ratio` so no saying is a free reward and none is a pure penalty.
- E155-S145 [derived] Heed starts at 60 and gains 4 per pulse, so the country is Devout after three pulses and reaches the Open the Pilgrim Road mission after twelve more. Keep Quietly gains 2 per pulse and cannot become Devout inside the usual pilgrimage window, which is intended.
- E155-S146 [derived] An oath break costs stability 15 percent and war support 10 percent for a year, which is larger than the benefit of any saying for the same period. Breaking an oath is a decision a country makes only to win a war.
- E155-S147 [derived] Disavow costs stability 5 percent and frees the country of the oath but not of the Heed cost already paid. S11 and S12 therefore cannot be farmed, because their costs are destroyed stocks.
- E155-S148 [derived] Hearing is capped at 100 and falls by the war and atrocity terms, so a country cannot bank Hearing and then fight.
- E155-S149 [derived] S03 and S10 raise subject independence pressure. The interaction with Event 144 is accepted because it is the intended cost of the sayings, and Event 144 reads the saying flags rather than being disabled by them.
- E155-S150 [derived] The human guarantee gives every player one visit at no matter what moment, but not an equal saying. Each player receives the saying that best fits their situation, so a player at war and a player at peace see different benefits.

| Constant | Proposed value |
| --- | --- |
| `prophet_ai.min_ratio` | 0.8 |
| `prophet_ai.max_ratio` | 2.5 |
