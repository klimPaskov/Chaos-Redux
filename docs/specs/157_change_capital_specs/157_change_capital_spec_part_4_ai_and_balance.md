# Event 157 Change capital, part 4: AI behaviour and balance

The draw itself is uniform and carries no AI weight.
AI decides only the answer to the draw and the later decisions in part 3.
Orderings below are targets for the implementation to prove and no exact probability is claimed where the pool depends on the campaign.

## Probability tooling instruction

- E157-S094 [derived] The implementation begins with `hoi4.probability_inspect` on the answer weights, uses it for the scenario matrix below, uses `hoi4.probability_analyze` with `analysis = sweep` for the reroll threshold and the staged threshold and uses `analysis = compare` after implementation. `chaosx_ai_probability_auditor` reviews the finished weights and stays read-only. The uniform draw is checked by `analysis = simulate` over a declared pool so no tier is biased.

## Answer scoring

- E157-S095 [derived] AI buys a reroll when the draw is Poor, the reroll is offered, political power and construction capacity cover its cost and either a neighbouring enemy-held state or an island penalty produced the Poor band. A Poor draw caused only by missing buildings does not justify a reroll because the second draw carries the same risk.
- E157-S096 [derived] AI chooses Move in stages when it is at war, total strain days are at least `capital_ai.staged_min_days` and its civilian construction capacity does not already carry a critical queue.
- E157-S097 [derived] AI chooses Move at once in every other case, including every peacetime move with a Fair or better seat.
- E157-S098 [derived] AI never rerolls from a Fair or better seat, never rerolls when the pool is below the minimum and never chooses staging while its capital is currently under attack.
- E157-S099 [derived] After the move AI takes Capital Garrison when at war and an enemy-held state is within two states of the seat, takes Link the Ministry whenever trains and capacity are available, takes Return to the Old Seat only when the old capital has a safer band than the new seat and takes Let It Go otherwise.
- E157-S100 [derived] The staging and reroll thresholds are tuning values, so a country that is already at the edge of capitulation can still be played into a sensible choice.

| Constant | Proposed value |
| --- | --- |
| `capital_ai.staged_min_days` | 150 |
| `capital_strain.max_cut` | 60 |

## Worked strain durations

- E157-S101 [derived] A country at peace with a rail-connected near draw has 90 days of strain. Each stage lasts 30 days, so the country feels the full strain for one month, 60 percent of it for one month and 30 percent of it for one month.
- E157-S102 [derived] A country at war with a far draw, no railway connection and an occupied province has 90 plus 45 plus 60 plus 30 plus 30 which is 255 days. Staging cuts 30 percent and a stored garrison cuts 25 percent. The cuts add and are capped at 60 percent, so the country has 255 times 0.45 which is about 115 days.
- E157-S103 [derived] If the chance of a Poor draw is 0.4 and the country rerolls only when Poor, the chance of ending Poor falls from 0.4 to 0.16 and the cost is the reroll price once.

## Scenario matrix

| Scenario | Setup | Expected answer ordering | Limit to prove |
| --- | --- | --- | --- |
| E157-S104 [derived] Large power at war | A Tier 1 pool of forty states, a front near three of them, a Poor draw beside the front | Reroll above Staged above At once | Poor draws are rerolled in at least 80 percent of cases where a front produced the Poor band |
| E157-S105 [derived] Island draw for a continental power | A Tier 1 pool where a distant island state is drawn, at peace | Reroll above At once | The chance of ending on an island band after reroll is no more than the square of the first chance |
| E157-S106 [derived] Disconnected war seat | At war, occupied states, far disconnected draw | Staged above At once | Staged is chosen in at least 70 percent of cases |
| E157-S107 [derived] Three-state minor | Pool of two valid states | At once, never Reroll | Reroll is absent from the choice list |
| E157-S108 [derived] Archipelago | Every Tier 1 state is an island | At once above Reroll | Reroll is chosen only when a land link exists on the second pool |
| E157-S109 [derived] Capital under attack | Old capital under enemy attack at the firing | At once | Staging is never chosen |

## Balance checks

- E157-S110 [derived] A full strain removes forty percent of political power gain, fifty percent of command power gain, fifteen percent stability and a quarter of construction speed in stage one. These values are tested against a country with a normal war economy to confirm that the strain is felt, and that no country loses its ability to defend itself because of it.
- E157-S111 [derived] A Poor seat costs a quarter of political power gain until the capital changes again, and an Excellent seat gives a quarter more. The difference of half a political power gain between the two extremes is the intended size of the luck and is tested against the Settle the Seat step.
- E157-S112 [derived] The previous-generation exclusion and the repeat penalty of the event weight keep a country from being drawn in a loop. Two firings can leave a country with a Poor seat in the second, and the strain of the second is not reduced for having a strain in the first.
- E157-S113 [derived] Rerolling is capped at one per transaction, staging never leaves the capital unchanged and no answer can cancel the move, so no answer is a way to keep the old capital.
- E157-S114 [derived] A new capital near an enemy raises the risk of capture. The capital capture rules of the engine apply unchanged and no hidden protection is added, so a bad draw can lose a war and the Capital Garrison and Fortify decisions are the counterplay.
- E157-S115 [derived] Answers are hidden from other humans until the commit so no human reacts to another's reroll.
