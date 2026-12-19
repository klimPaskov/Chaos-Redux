# Event 155 Prophet, part 3: evolutions, decisions and missions

This part defines the three evolutions with both entry paths, the decision categories and the missions.
Costs avoid default political power and command power wherever the story allows, and each decision names the resource it spends.

## Evolutions

- E155-S094 [derived] Each evolution belongs to one Chaos tier and each tier carries at most one evolution. The baseline stages are the visit sequence in part 1 and are never logged as evolutions.
- E155-S095 [derived] Active-event entry means the evolution becomes available while the pilgrimage is walking or while at least one saying spirit exists. Pre-fire evolved opening means the entry event fires when the evolution's Chaos requirement is already met and the pilgrimage starts in the evolved form.
- E155-S096 [derived] Chaos tier raises the opening strength and probability of evolved content. It never locks the ordinary visit sequence.

### Evolution I, The Following, Chaos 400

- E155-S097 [derived] Active entry. Every country holding a saying at Hearing at or above `prophet_following.min_hearing` receives the Following spirit, whose effect scales with Hearing. It adds stability `prophet_following.stability` and a war support loss `prophet_following.war_support` for any offensive war.
- E155-S098 [derived] Disciples carry the saying forward through the Carry the Saying Abroad decision. The decision gives a neighbour a Quiet-form Secondhand Saying for `prophet_following.spread_days` days, up to `prophet_following.spread_cap` neighbours per saying.
- E155-S099 [derived] Pre-fire opening. The origin country starts Devout and the first `prophet_following.opening_visits` visits start with Hearing raised by `prophet_following.opening_bonus`.
- E155-S100 [derived] The log entry direction is a crowd that gathers behind a walking figure. It names no country and gives no number.

### Evolution II, The Echo, Chaos 600

- E155-S101 [derived] Active entry. A second voice begins to walk one stop behind the prophet along the already stored route. In each country that has heard a saying the Echo event offers one of three Echo sayings.
- E155-S102 [derived] Echo sayings are The Sword Is Patient (army attack `prophet_echo.x1_attack`, war support `prophet_echo.x1_war_support`, opinion with all neighbours `prophet_echo.x1_opinion`), No Quarter (resistance suppression `prophet_echo.x2_suppression`, Condemnation `prophet_echo.x2_condemnation` as a Deaths-linked consequence) and Whoever Walks Last (stability `prophet_echo.x3_stability` while at war and the country cannot make peace for `prophet_echo.x3_days` days).
- E155-S103 [derived] A country holding both a saying and an Echo saying receives Contested Faith for as long as both stand. It carries stability `prophet_echo.contested_stability` and halves both benefits. The Settle the Dispute decision keeps one voice and removes the other.
- E155-S104 [derived] Pre-fire opening. The Echo walks ahead of the prophet, so the first `prophet_echo.opening_visits` countries meet the Echo first and the prophet's saying arrives second.
- E155-S105 [derived] The log entry direction is a second set of footprints on the same road. It gives no origin and no motive.

### Evolution III, The Last Pilgrimage, Chaos 800

- E155-S106 [derived] Active entry. The pilgrimage ends at the country with the highest Strife Score at the departure after the entry instead of the quiet ending. The prophet stays `prophet_last.stay_days` days and a Truce on the Field opens.
- E155-S107 [derived] During the Truce on the Field every war that includes at least one Devout country is offered a mediation through the White Peace owner. A side accepts on its own weights from part 4 and a war that both sides accept ends in white peace.
- E155-S108 [derived] A war whose combatants refuse leaves each combatant with Hearing reduced by `prophet_last.unheard_loss`. The prophet is not seen again after the stay.
- E155-S109 [derived] Pre-fire opening. The visit budget is cut to `prophet_last.opening_budget_share` of its normal value and the Last Pilgrimage is scheduled from entry.
- E155-S110 [derived] The Truce on the Field is the candidate moment for a super-event. It is gated by the consequence in part 6 and by the research handoff, and it is not written here.
- E155-S111 [derived] The log entry direction is a long road that ends at a front line, with the number of wars that stopped shown only in Event Details.

## Decision categories

- E155-S112 [derived] The Prophet's Road is a decision category visible while a country has the prophet present or holds an active saying. It has one category picture and one decision icon per decision.
- E155-S113 [derived] The Pilgrim Road is a second category visible only while the country is Devout.

| Decision | Who sees it | Cost beyond political power | Effect | AI view |
| --- | --- | --- | --- | --- |
| E155-S114 [derived] Walk Beside Him | Visited country during the stay | `prophet_decision.walk_manpower` thousand manpower sent as the delegation and `prophet_decision.walk_fuel` fuel | Hearing at the saying event starts higher by `prophet_decision.walk_hearing` | Taken when the country is at peace and the Strife Score is low |
| E155-S115 [derived] Feed the Procession | Visited country during the stay | `prophet_decision.feed_trucks` support equipment trucks from stockpile | Hearing `prophet_decision.feed_hearing` and opinion `prophet_decision.feed_opinion` with the neighbour the prophet came from | Taken when truck stock exceeds the army's need |
| E155-S116 [derived] Ceasefire Petition | Country with Weapons Laid Down at Dusk | War support loss `prophet_decision.petition_war_support` | Offers white peace through the White Peace owner | Taken when the war score is negative |
| E155-S117 [derived] Offer the One Table | Country with One Table | Envoy slot and `prophet_decision.table_stability` stability | Opens mediation between two enemies at war with each other | Taken when the country is losing and neutral parties exist |
| E155-S118 [derived] Mediate | Country with Mediator's Mantle | `prophet_decision.mediate_relations` relations spent with each side | One mediation per cooldown | Taken when two neighbours are at war |
| E155-S119 [derived] Disavow the Saying | Any holder of a saying | Stability `prophet_decision.disavow_stability` | Removes the saying without the broken penalty | Taken when the oath is already unavoidable |
| E155-S120 [derived] Carry the Saying Abroad | Devout country at peace | `prophet_decision.carry_pp` political power and `prophet_decision.carry_xp` army experience | Gives a neighbour a Secondhand Saying | Taken by peaceful AI with a large peaceful neighbour |
| E155-S121 [derived] Open the Pilgrim Road | Devout country | Construction capacity in `prophet_decision.hostel_states` states for `prophet_decision.hostel_days` days | Stability `prophet_decision.hostel_stability` and trade income `prophet_decision.hostel_trade` | Taken when construction capacity is idle |
| E155-S122 [derived] Settle the Dispute | Country with Contested Faith | Hearing `prophet_decision.settle_hearing` of the voice that is dropped | Keeps one voice and ends Contested Faith | Chooses the voice with the higher current benefit |

## Missions

- E155-S123 [derived] Keep the Saying. Starts at Heed. The country holds the saying without breaking the oath for `prophet_mission.keep_days` days. Success upgrades the spirit to a Kept Saying with benefit raised by `prophet_mission.keep_bonus` and burden halved. Failure is the Broken Saying.
- E155-S124 [derived] The Open Road. Starts when the country becomes Devout. The country stays Devout for `prophet_mission.road_pulses` consecutive pulses. Success adds the Open the Pilgrim Road decision permanently and failure leaves it locked.
- E155-S125 [derived] Hold the Table. Starts with One Table. The country reaches a white peace within `prophet_mission.table_days` days. Success grants Hearing `prophet_mission.table_hearing` and a Chaos relief in part 5. Failure ends the saying and costs stability `prophet_mission.table_stability`.

## Constants

- E155-S126 [derived] Evolution, decision and mission constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `prophet_following.min_hearing` | 50 | `prophet_following.stability` | 0.10 |
| `prophet_following.war_support` | -0.15 | `prophet_following.spread_days` | 540 |
| `prophet_following.spread_cap` | 3 | `prophet_following.opening_visits` | 5 |
| `prophet_following.opening_bonus` | 20 | `prophet_echo.x1_attack` | 0.15 |
| `prophet_echo.x1_war_support` | 0.10 | `prophet_echo.x1_opinion` | -30 |
| `prophet_echo.x2_suppression` | 0.40 | `prophet_echo.x2_condemnation` | 0.30 |
| `prophet_echo.x3_stability` | 0.15 | `prophet_echo.x3_days` | 365 |
| `prophet_echo.contested_stability` | -0.10 | `prophet_echo.opening_visits` | 4 |
| `prophet_last.stay_days` | 60 | `prophet_last.unheard_loss` | 30 |
| `prophet_last.opening_budget_share` | 0.6 | `prophet_decision.walk_manpower` | 5 |
| `prophet_decision.walk_fuel` | 2000 | `prophet_decision.walk_hearing` | 15 |
| `prophet_decision.feed_trucks` | 500 | `prophet_decision.feed_hearing` | 10 |
| `prophet_decision.feed_opinion` | 15 | `prophet_decision.petition_war_support` | -0.05 |
| `prophet_decision.table_stability` | -0.05 | `prophet_decision.mediate_relations` | 15 |
| `prophet_decision.disavow_stability` | -0.05 | `prophet_decision.carry_pp` | 75 |
| `prophet_decision.carry_xp` | 15 | `prophet_decision.hostel_states` | 4 |
| `prophet_decision.hostel_days` | 150 | `prophet_decision.hostel_stability` | 0.10 |
| `prophet_decision.hostel_trade` | 0.15 | `prophet_decision.settle_hearing` | 30 |
| `prophet_mission.keep_days` | 365 | `prophet_mission.keep_bonus` | 0.50 |
| `prophet_mission.road_pulses` | 12 | `prophet_mission.table_days` | 120 |
| `prophet_mission.table_hearing` | 25 | `prophet_mission.table_stability` | -0.10 |
