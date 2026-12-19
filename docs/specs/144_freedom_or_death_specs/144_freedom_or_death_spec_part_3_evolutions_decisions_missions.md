# Event 144 Freedom or Death, part 3: evolutions, decisions and missions

This part defines three evolutions with both entry paths, the decision categories and the missions.
Costs favour equipment, manpower, army experience, trains and consumer goods over political power.
Per-pair and per-member work is driven by delayed events and never by an all-country action.

## Evolutions

- E144-S075 [derived] Each evolution belongs to one Chaos tier and each tier carries at most one evolution. The declaration, settlement and wars are the baseline and are not logged as evolutions.
- E144-S076 [derived] Active entry means the evolution applies to a Front that already exists. Pre-fire opening means the firing itself happens in the evolved form because the Chaos requirement was met when the event fired.
- E144-S077 [derived] Chaos tier raises the strength of evolved content and never gates the baseline declaration.

### Evolution I, The People Under Arms, Chaos 600

- E144-S078 [derived] Active entry. Each member whose independence is contested or at war raises Front Militia, a number of vanilla infantry divisions equal to its state count divided by `fod_evo.states_per_militia` rounded up and capped at `fod_evo.militia_cap`. The divisions receive `fod_evo.militia_equipment_share` of full equipment from the member's own stockpile and the rest is filled as production allows.
- E144-S079 [derived] Members also gain defence `fod_evo.home_defence` inside their own states while their independence is contested.
- E144-S080 [derived] Pre-fire opening. The militias exist on the firing day and members at war start with equipment share raised by `fod_evo.opening_equipment_bonus`.
- E144-S081 [derived] The log entry direction is farmers learning drill in a market square.

### Evolution II, Every Flag Rises Behind Them, Chaos 800

- E144-S082 [derived] Active entry. The Front's overlords that hold directly owned territory with an Event 006 package are asked for a joint release. Event 144 asks the Event 006 allocator through the Liberation Release Coordinator for a number of packages equal to the Front Solidarity divided by `fod_evo.wave_divisor`, rounded and held between `fod_evo.wave_min` and `fod_evo.wave_max`. Event 006 chooses the packages, the states and the country content by its own rules.
- E144-S083 [derived] A new country created this way keeps its Event 006 origin and receives an invitation to the Front. AI invitees answer by the weights in part 4 and human invitees decide by popup.
- E144-S084 [derived] When Event 006 returns no valid package the evolution applies no release and records the empty result. Event 144 never creates a country on its own.
- E144-S085 [derived] Pre-fire opening. The release is a joint coordinator plan at the firing day, in the order the coordinator already uses for a joint Event 005 and Event 006 incident.
- E144-S086 [derived] The log entry direction is new flags appearing in places that had none.

### Evolution III, Freedom or Death, Chaos 1000

- E144-S087 [derived] Active entry. Members take the Death Clause spirit. It gives war support `fod_evo.death_ws`, manpower `fod_evo.death_manpower` and surrender limit `fod_evo.death_surrender` while the member is in a war against its former overlord.
- E144-S088 [derived] A member that signs a separate peace with its former overlord while holding the Death Clause breaks the oath. It loses the spirit and receives Broken Oath with stability `fod_evo.oath_stability` for `fod_evo.oath_days` days.
- E144-S089 [derived] Overlords fighting independence wars gain Colonial Fatigue. It lowers war support by `fod_evo.fatigue_ws` per active independence war up to `fod_evo.fatigue_cap`.
- E144-S090 [derived] When at least `fod_evo.congress_share` of the declarers are independent `fod_evo.congress_days` days after the firing, the Front Congress event fires for the leader. It makes the Front permanent as the World Charter, gives every member the opinion `fod_evo.charter_opinion` with every other member and lifts Solidarity by `fod_evo.charter_gain`.
- E144-S091 [derived] The Front Congress is a candidate for a super-event. It is gated by the Congress consequence and it is `open` until the maintainer accepts it.
- E144-S092 [derived] Pre-fire opening. The Death Clause applies from the firing day and the Congress threshold uses `fod_evo.congress_days_opening` days.
- E144-S093 [derived] The log entry direction is delegates from many countries signing in one room.

## Decision categories

- E144-S094 [derived] The Declarations is a decision category for an overlord with an unanswered pair or an active independence war. It has one category picture.
- E144-S095 [derived] The Front Council is a decision category for a member of the Front.
- E144-S096 [derived] The Loyal Subject is a decision category for a Loyal Subject and a human subject that remained loyal.

| Decision | Who sees it | Cost beyond political power | Effect | AI view |
| --- | --- | --- | --- | --- |
| E144-S097 [derived] Answer the Declaration | Overlord, one per pair | Fight costs `fod_decision.fight_xp` army experience and war support `fod_decision.fight_ws`. Reform costs consumer goods `fod_decision.reform_goods` and stability `fod_decision.reform_stability`. Buy Out costs `fod_decision.buyout_equipment` infantry equipment and `fod_decision.buyout_fuel` fuel. Accept costs nothing | Chooses the stance in part 2 | Weighted by part 4 |
| E144-S098 [derived] Mobilise the Colonial Reserve | Overlord at war with a declarer | `fod_decision.reserve_manpower` thousand manpower, `fod_decision.reserve_equipment` infantry equipment and `fod_decision.reserve_trains` trains | Reinforces divisions engaged in independence wars | Taken when losing a war |
| E144-S099 [derived] Reinforce the Garrisons | Overlord with a Loyal Subject | Divisions stationed in the subject's states | Reduces that subject's loyalty risk for the rest of the crisis | Taken when Loyal Subjects remain and divisions are idle |
| E144-S100 [derived] Offer a Dominion Charter | Overlord, for a Front member | Stability `fod_decision.charter_stability` and consumer goods `fod_decision.charter_goods` | Offers Reform at any time | Taken when the Front is Fractured |
| E144-S101 [derived] Pooled Arms | Front member | `fod_decision.pooled_equipment` infantry equipment from the donor | Delivers the equipment to a member at war and raises Solidarity | Taken by members with surplus stock |
| E144-S102 [derived] Volunteer Brigades | Front member | `fod_decision.volunteer_manpower` thousand manpower and `fod_decision.volunteer_xp` army experience | Sends volunteer divisions to a member at war | Taken by members at peace |
| E144-S103 [derived] Joint Offensive | Front leader | `fod_decision.joint_fuel` fuel and supply capacity | Synchronises war goals so members attack together for a period | Taken when two or more members are at war with the same overlord |
| E144-S104 [derived] Recognition Drive | Front leader | Relations with neutral countries | Raises the opinion of neutral countries toward members by `fod_decision.recognition_opinion` | Taken when several members are Contested |
| E144-S105 [derived] Seize the Garrison Depots | Member at war | `fod_decision.depot_manpower` thousand manpower and `fod_decision.depot_xp` army experience | Moves equipment from the overlord's stockpile to the member, up to what the overlord holds | Taken at the start of a war |
| E144-S106 [derived] Leave the Front | Member | Stability `fod_front.leave_stability` | Ends membership and its bonuses | Taken when Solidarity is Fractured and an offer is better |
| E144-S107 [derived] Accept the Dominion Terms | Loyal Subject | None | Raises autonomy gain for a term | Taken when pressure was near the threshold |

## Missions

- E144-S108 [derived] Hold the Declaration. Offered to each member. The member stays independent for `fod_mission.hold_days` days. Success grants the Hard-Won Freedom spirit with stability `fod_mission.hold_stability` and manpower `fod_mission.hold_manpower`. Failure applies only when the country is subjugated again, which ends the mission.
- E144-S109 [derived] Break the Front. Offered to each overlord with an independence war. The overlord wins `fod_mission.break_wars` of them. Success grants Order Restored with stability `fod_mission.break_stability` and war support `fod_mission.break_ws`. Failure leaves the offer open.
- E144-S110 [derived] The Charter. Offered to the Front leader under Evolution III. Solidarity stays above `fod_mission.charter_solidarity` for `fod_mission.charter_days` days. Success fires the Front Congress early.

## Constants

- E144-S111 [derived] Evolution constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `fod_evo.states_per_militia` | 2 | `fod_evo.militia_cap` | 6 |
| `fod_evo.militia_equipment_share` | 0.5 | `fod_evo.home_defence` | 0.20 |
| `fod_evo.opening_equipment_bonus` | 0.2 | `fod_evo.wave_divisor` | 12 |
| `fod_evo.wave_min` | 2 | `fod_evo.wave_max` | 8 |
| `fod_evo.death_ws` | 0.25 | `fod_evo.death_manpower` | 0.30 |
| `fod_evo.death_surrender` | 0.30 | `fod_evo.oath_stability` | -0.20 |
| `fod_evo.oath_days` | 365 | `fod_evo.fatigue_ws` | -0.05 |
| `fod_evo.fatigue_cap` | -0.25 | `fod_evo.congress_share` | 0.6 |
| `fod_evo.congress_days` | 540 | `fod_evo.congress_days_opening` | 365 |
| `fod_evo.charter_opinion` | 40 | `fod_evo.charter_gain` | 15 |

- E144-S112 [derived] Decision and mission constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `fod_decision.fight_xp` | 25 | `fod_decision.fight_ws` | -0.05 |
| `fod_decision.reform_goods` | 0.05 | `fod_decision.reform_stability` | -0.05 |
| `fod_decision.buyout_equipment` | 5000 | `fod_decision.buyout_fuel` | 5000 |
| `fod_decision.reserve_manpower` | 50 | `fod_decision.reserve_equipment` | 8000 |
| `fod_decision.reserve_trains` | 30 | `fod_decision.charter_stability` | -0.05 |
| `fod_decision.charter_goods` | 0.05 | `fod_decision.pooled_equipment` | 3000 |
| `fod_decision.volunteer_manpower` | 20 | `fod_decision.volunteer_xp` | 15 |
| `fod_decision.joint_fuel` | 3000 | `fod_decision.recognition_opinion` | 20 |
| `fod_decision.depot_manpower` | 10 | `fod_decision.depot_xp` | 10 |
| `fod_mission.hold_days` | 365 | `fod_mission.hold_stability` | 0.10 |
| `fod_mission.hold_manpower` | 0.15 | `fod_mission.break_wars` | 3 |
| `fod_mission.break_stability` | 0.10 | `fod_mission.break_ws` | 0.10 |
| `fod_mission.charter_solidarity` | 70 | `fod_mission.charter_days` | 180 |
