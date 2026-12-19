# Event 157 Change capital, part 2: mechanics and values

This part defines Seat Fit, the three answers a country can give, the strain that follows a move, the old capital and every constant.
Constants are `script_constants` entries read as `constant:<category>.<key>`.
Modifier keys named here are working names confirmed against the installed modifiers documentation during implementation.

## Public values

- E157-S044 [derived] The mechanic shows two persistent values. Seat Fit is a band of Poor, Fair, Good or Excellent that describes the current capital. Strain is the stage of the Government in Transit spirit while it lasts. Evolution I adds Ministry Link as a third value and nothing else is shown.
- E157-S045 [derived] The numeric Seat Fit score, the distance and the draw tier stay internal and appear only in the Event Details row of the country.

## Seat Fit

- E157-S046 [derived] Seat Fit is a score from 0 to `capital_seat.max` built from the drawn state. It adds `capital_seat.core` when the state is a core, `capital_seat.infrastructure` when infrastructure is at or above `capital_seat.infrastructure_level`, `capital_seat.rail` when the state has a railway connection to the old capital, `capital_seat.hub` when it has a supply hub, `capital_seat.coast` when it is coastal, `capital_seat.industry` when it holds at least `capital_seat.industry_buildings` industrial buildings and `capital_seat.victory_point` when it holds a victory point of at least `capital_seat.vp_value`.
- E157-S047 [derived] Seat Fit loses `capital_seat.front_penalty` when any neighbouring state is controlled by an enemy at war with the country, and loses `capital_seat.island_penalty` when the state is an island state with no land link to the old capital.
- E157-S048 [derived] The bands are Poor below `capital_seat.fair_min`, Fair from `capital_seat.fair_min`, Good from `capital_seat.good_min` and Excellent from `capital_seat.excellent_min`.
- E157-S049 [derived] The Seat spirit stays until the capital changes again. Poor gives political power gain `capital_seat.poor_pp` and stability `capital_seat.poor_stability`. Fair gives nothing. Good gives political power gain `capital_seat.good_pp`. Excellent gives political power gain `capital_seat.excellent_pp` and stability `capital_seat.excellent_stability`.
- E157-S050 [derived] The bands reward luck as the draw does. A Poor seat is meant to hurt and an Excellent seat is meant to feel like a gift.

## The three answers

- E157-S051 [derived] Move at once changes the capital on the commit day and starts Strain at stage one.
- E157-S052 [derived] Move in stages keeps the old capital for `capital_move.staged_days` days. During that time the country holds Packing Ministries, which has half of the stage one modifiers and freezes `capital_move.staged_construction` percent of civilian construction capacity. The move then happens and Strain starts at stage two, so the total strain duration is cut by `capital_move.staged_cut` percent.
- E157-S053 [derived] Seek a better seat is offered once per transaction and only when the tier holds at least `capital_move.min_reroll_pool` valid states. It costs `capital_move.reroll_pp` political power, freezes `capital_move.reroll_construction` percent of civilian construction capacity for `capital_move.reroll_days` days and adds a stability loss `capital_move.reroll_stability` for `capital_move.reroll_stability_days` days. It then draws again as in part 1 and commits the second draw at once.
- E157-S054 [derived] The default answer when a human does not answer is Move at once.
- E157-S055 [derived] Each answer's tooltip names its cost and its effect on strain in full, including the freeze of construction capacity, so no resource is a surprise.

## Strain

- E157-S056 [derived] Total strain days are `capital_strain.base_days` plus `capital_strain.far_days` when the distance between the old and new capital is above `capital_strain.far_min`, plus `capital_strain.disconnected_days` when there is no railway connection between them, plus `capital_strain.war_days` when the country is at war, plus `capital_strain.occupied_days` when any part of the country is occupied. The sum is capped at `capital_strain.max_days`.
- E157-S057 [derived] Strain has three stages of equal length. Stage one is Packing at full strength. Stage two is Transit at `capital_strain.stage_two_share` of full strength. Stage three is Settling at `capital_strain.stage_three_share` of full strength. Each stage is a separate spirit replaced by a delayed country event.
- E157-S058 [derived] Full strength gives stability `capital_strain.stability`, political power gain `capital_strain.pp`, command power gain `capital_strain.cp`, war support `capital_strain.war_support` and a construction speed loss `capital_strain.construction`.
- E157-S059 [derived] The values are large on purpose. Moving a government is a hard thing to do in the middle of a war and every country should feel it for a few months.
- E157-S060 [derived] A country holding at least `capital_strain.prepared_hubs` supply hubs outside the old capital state, or a stored Capital Garrison from the decisions in part 3, has its strain duration cut by `capital_strain.prepared_cut` percent.

## The old capital

- E157-S061 [derived] The old capital state receives Emptied Offices for `capital_move.old_days` days with a building speed loss of `capital_move.old_construction` and a local manpower loss of `capital_move.old_manpower`. The state remains owned, held and fully usable otherwise.
- E157-S062 [derived] Victory points do not move. Capture rules that name the capital use the new capital, and the old capital's victory point keeps its ordinary score value.

## Seat Denied

- E157-S063 [derived] A country with a Tier 3 draw receives Seat Denied, with stability `capital_move.denied_stability` and political power gain `capital_move.denied_pp` for `capital_move.denied_days` days. The capital does not move and the country can end the spirit early by recapturing any owned state, which clears it at once.

## Tunable constants

- E157-S064 [derived] Transaction and answer constants.

| Constant | Proposed value | Meaning |
| --- | --- | --- |
| `capital_move.retry_days` | 15 | Delay before a deferred country is retried |
| `capital_move.retry_max` | 6 | Retries before a country is dropped from this firing |
| `capital_move.previous_generation` | 2 | Firings a previous capital stays excluded |
| `capital_move.answer_days` | 7 | Human answer window |
| `capital_move.staged_days` | 30 | Packing period |
| `capital_move.staged_construction` | 40 | Construction capacity frozen while packing, in percent |
| `capital_move.staged_cut` | 30 | Strain reduction from staging, in percent |
| `capital_move.min_reroll_pool` | 4 | Pool size needed for a reroll |
| `capital_move.reroll_pp` | 100 | Reroll political power cost |
| `capital_move.reroll_construction` | 50 | Construction capacity frozen by a reroll, in percent |
| `capital_move.reroll_days` | 45 | Freeze duration |
| `capital_move.reroll_stability` | -0.05 | Stability factor after a reroll |
| `capital_move.reroll_stability_days` | 60 | Duration of that factor |
| `capital_move.old_days` | 180 | Emptied Offices duration |
| `capital_move.old_construction` | -0.20 | Building speed factor in the old capital |
| `capital_move.old_manpower` | -0.10 | Local manpower factor in the old capital |
| `capital_move.denied_days` | 120 | Seat Denied duration |
| `capital_move.denied_stability` | -0.10 | Seat Denied stability factor |
| `capital_move.denied_pp` | -0.20 | Seat Denied political power factor |

- E157-S065 [derived] Seat Fit constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `capital_seat.max` | 100 | `capital_seat.core` | 20 |
| `capital_seat.infrastructure` | 15 | `capital_seat.infrastructure_level` | 4 |
| `capital_seat.rail` | 20 | `capital_seat.hub` | 15 |
| `capital_seat.coast` | 10 | `capital_seat.industry` | 10 |
| `capital_seat.industry_buildings` | 4 | `capital_seat.victory_point` | 10 |
| `capital_seat.vp_value` | 5 | `capital_seat.front_penalty` | -25 |
| `capital_seat.island_penalty` | -25 | `capital_seat.fair_min` | 30 |
| `capital_seat.good_min` | 55 | `capital_seat.excellent_min` | 80 |
| `capital_seat.poor_pp` | -0.25 | `capital_seat.poor_stability` | -0.05 |
| `capital_seat.good_pp` | 0.15 | `capital_seat.excellent_pp` | 0.25 |
| `capital_seat.excellent_stability` | 0.05 | | |

- E157-S066 [derived] Strain constants.

| Constant | Proposed value | Meaning |
| --- | --- | --- |
| `capital_strain.base_days` | 90 | Base duration |
| `capital_strain.far_days` | 45 | Added for a far move |
| `capital_strain.far_min` | 12 | Distance in `distance_to` units beyond which a move is far, measured at implementation |
| `capital_strain.disconnected_days` | 60 | Added when no railway connects the two capitals |
| `capital_strain.war_days` | 30 | Added at war |
| `capital_strain.occupied_days` | 30 | Added with any occupied state |
| `capital_strain.max_days` | 270 | Cap |
| `capital_strain.stage_two_share` | 0.6 | Stage two strength |
| `capital_strain.stage_three_share` | 0.3 | Stage three strength |
| `capital_strain.stability` | -0.15 | Full stability factor |
| `capital_strain.pp` | -0.40 | Full political power gain factor |
| `capital_strain.cp` | -0.50 | Full command power gain factor |
| `capital_strain.war_support` | -0.05 | Full war support factor |
| `capital_strain.construction` | -0.25 | Full construction speed factor |
| `capital_strain.prepared_hubs` | 2 | Supply hubs that count as preparation |
| `capital_strain.prepared_cut` | 25 | Strain reduction from preparation, in percent |
