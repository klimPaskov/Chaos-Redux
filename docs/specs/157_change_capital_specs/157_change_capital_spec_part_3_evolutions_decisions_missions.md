# Event 157 Change capital, part 3: evolutions, decisions and missions

This part defines three evolutions with both entry paths, the decision category and the missions.
Costs use construction capacity, trains, equipment, divisions and army experience before political power.
Per-country work is driven by that country's own delayed events and never by an all-country action.

## Evolutions

- E157-S067 [derived] Each evolution belongs to one Chaos tier and each tier carries at most one evolution. The baseline move and its strain are never logged as evolutions.
- E157-S068 [derived] Active entry means the evolution applies to countries that already hold a moved capital from this event. Pre-fire opening means the first firing starts in the evolved form because the Chaos requirement is already met.
- E157-S069 [derived] Chaos tier raises how strong and how likely evolved content is and never gates the baseline move.

### Evolution I, Ministries Scatter, Chaos 400

- E157-S070 [derived] Active entry. Each country with a moved capital draws three ministry seats, Defence, Economy and Foreign Affairs. Each seat is a uniform draw from the owned and controlled states of the country outside the capital state, never two ministries in one state.
- E157-S071 [derived] A ministry is Linked when its state has a railway connection to the capital and Cut Off otherwise. Linked Defence gives command power gain `capital_ministry.defence_cp`. Linked Economy gives industrial output `capital_ministry.economy_output`. Linked Foreign Affairs gives political power gain `capital_ministry.foreign_pp`. A Cut Off ministry gives the same amount as a loss.
- E157-S072 [derived] Ministry Link is the public value and shows how many of the three ministries are Linked. It is checked by the ministry's own delayed event every `capital_ministry.check_days` days and when a railway is built in its state.
- E157-S073 [derived] Pre-fire opening. The first firing draws the ministry seats together with the capital, and each country begins with its Strain stage one already shortened by `capital_ministry.opening_cut` percent so the new content is not stacked on a full strain.
- E157-S074 [derived] The log entry direction is government offices turning up in towns that never had any.

### Evolution II, The Wandering Seat, Chaos 600

- E157-S075 [derived] Active entry. A country whose Seat Fit is below Fair starts a wander timer of `capital_wander.days` days. At its end the capital moves again by the part 1 draw with no answer window and a Strain that lasts `capital_wander.strain_share` of the normal duration. The country's Seat Fit is recomputed and the timer restarts while the seat stays below Fair.
- E157-S076 [derived] A country stops wandering when it completes the Settle the Seat mission or when its Seat Fit reaches Fair after a move.
- E157-S077 [derived] Pre-fire opening. Every country draws a Primary and a Reserve capital. The government moves to the Primary seat at once and to the Reserve seat after `capital_wander.opening_days` days unless it settles.
- E157-S078 [derived] The log entry direction is a convoy that never unpacks.

### Evolution III, The Old Capital Remembers, Chaos 800

- E157-S079 [derived] Active entry. A former capital with a victory point of at least `capital_remember.vp_min` becomes Loyal to the Old Seat. It carries resistance growth `capital_remember.resistance`, local manpower `capital_remember.manpower` and the country receives Divided Loyalty with stability `capital_remember.stability`.
- E157-S080 [derived] The country resolves it by Return to the Old Seat, which moves the capital back, or by Let It Go, which turns the state into a permanent Former Seat with the baseline Emptied Offices only. Loyalty ends in either case. Returning counts as a new move and starts a Strain at `capital_remember.return_share` of its normal duration.
- E157-S081 [derived] A country that ignores it for `capital_remember.days` days sees the state's resistance grow with each month, and the state counts as a contested core for the occupation rules of the shared occupation owner.
- E157-S082 [derived] Pre-fire opening. Loyalty starts at the commit with its modifiers raised by `capital_remember.opening_multiplier`.
- E157-S083 [derived] The log entry direction is old government districts whose lamps are lit again.

## Decision category

- E157-S084 [derived] The Seat of Government is one decision category visible for a country with an active strain, a ministry record or Loyalty. It has one category picture.

| Decision | Who sees it | Cost beyond political power | Effect | AI view |
| --- | --- | --- | --- | --- |
| E157-S085 [derived] Capital Garrison | Country with Strain | `capital_decision.garrison_divisions` divisions stationed in the new capital for the stage, and `capital_decision.garrison_equipment` infantry equipment | Strain duration is cut by the prepared reduction and the capital gets an entrenchment bonus | Taken at war when a front is near the capital |
| E157-S086 [derived] Link the Ministry | Country with a Cut Off ministry | Civilian construction capacity for a railway and `capital_decision.link_trains` trains | The ministry becomes Linked once the railway exists | Taken when a ministry is Cut Off and trains are available |
| E157-S087 [derived] Rehome a Ministry | Country with a ministry | `capital_decision.rehome_days` days of construction capacity and `capital_decision.rehome_xp` army experience | The ministry draws a new state from the owner's choice of two uniform candidates | Taken when the current seat is Cut Off and no railway is possible |
| E157-S088 [derived] Return to the Old Seat | Country with Loyalty | Construction capacity frozen for `capital_decision.return_days` days and a new Strain | Moves the capital back | Taken when the old capital is safer than the new one |
| E157-S089 [derived] Let It Go | Country with Loyalty | Stability `capital_decision.letgo_stability` | Ends Loyalty without moving | Taken otherwise |
| E157-S090 [derived] Fortify the Seat | Country with a new capital | Construction capacity and `capital_decision.fortify_levels` levels of land fort in the capital state | Raises defence of the capital state and the stability of a held capital | Taken when at war and the seat is near an enemy |

## Missions

- E157-S091 [derived] Settle the Seat. Offered to any country with a Fair or better seat, or with the wander timer running. The country holds its capital without losing control for `capital_mission.settle_days` days and completes `capital_mission.settle_levels` levels of infrastructure in the capital state. Success ends wandering, removes any remaining Strain and gives a permanent step of `capital_mission.settle_bonus` on the political power gain of the Seat spirit. Failure leaves the country wandering.
- E157-S092 [derived] Reunite the Ministries. Offered under Evolution I. All three ministries are Linked for `capital_mission.ministries_days` days. Success grants command power gain and industrial output equal to one extra Linked ministry for the rest of the campaign. Failure leaves the ministries Cut Off with their decisions available.

## Constants

- E157-S093 [derived] Evolution, decision and mission constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `capital_ministry.defence_cp` | 0.30 | `capital_ministry.economy_output` | 0.12 |
| `capital_ministry.foreign_pp` | 0.25 | `capital_ministry.check_days` | 30 |
| `capital_ministry.opening_cut` | 40 | `capital_wander.days` | 180 |
| `capital_wander.strain_share` | 0.5 | `capital_wander.opening_days` | 120 |
| `capital_remember.vp_min` | 5 | `capital_remember.resistance` | 0.30 |
| `capital_remember.manpower` | -0.15 | `capital_remember.stability` | -0.10 |
| `capital_remember.return_share` | 0.6 | `capital_remember.days` | 240 |
| `capital_remember.opening_multiplier` | 1.5 | `capital_decision.garrison_divisions` | 2 |
| `capital_decision.garrison_equipment` | 3000 | `capital_decision.link_trains` | 20 |
| `capital_decision.rehome_days` | 60 | `capital_decision.rehome_xp` | 20 |
| `capital_decision.return_days` | 90 | `capital_decision.letgo_stability` | -0.05 |
| `capital_decision.fortify_levels` | 2 | `capital_mission.settle_days` | 365 |
| `capital_mission.settle_levels` | 2 | `capital_mission.settle_bonus` | 0.10 |
| `capital_mission.ministries_days` | 180 | | |
