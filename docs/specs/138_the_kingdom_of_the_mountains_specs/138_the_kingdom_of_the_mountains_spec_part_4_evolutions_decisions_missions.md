# Event 138 The Kingdom of the Mountains, part 4: evolutions, decisions and missions

This part defines the three evolutions with both entry paths, the decision categories and the missions.
Decisions spend equipment, army experience, divisions, construction capacity and time before political power.
Per-host and per-state work is driven by delayed events and never by an all-country action.

## Evolutions

- E138-S130 [derived] Each evolution belongs to one Chaos tier and each tier carries at most one evolution. Founding, claims and the three roads are the baseline and are not logged as evolutions.
- E138-S131 [derived] Active entry means the evolution applies to a Republic that already exists. Pre-fire opening means the founding itself happens in the evolved form because the Chaos requirement was met when the event fired.
- E138-S132 [derived] Chaos tier raises the strength of evolved content and never gates the baseline roads.

### Evolution I, The Peaks Answer, Chaos 400

- E138-S133 [derived] Active entry. Every host with Near Highlands claimed states gains `highland_evo.seed` Allegiance in those states and receives the Highland Question event again, and the Republic gains one free Highland Network slot.
- E138-S134 [derived] Pre-fire opening. Allegiance starts at `highland_evo.opening_start` in every Near Highlands state at the founding.
- E138-S135 [derived] The log entry direction is bell towers answering each other across passes.

### Evolution II, The Crown or the Charter, Chaos 600

- E138-S136 [derived] Active entry. The Republic unlocks the political fork in the focus tree. The Crown of the Peaks makes the country the Kingdom of the Mountains under a fictional monarch and gives stability `highland_evo.crown_stability` and war support `highland_evo.crown_war_support`. The Federal Charter makes it the Highland Federation and gives Compact hosts the partner status and the Compact cost reduction `highland_evo.federal_discount`.
- E138-S137 [derived] The two forks exclude each other for the rest of the campaign.
- E138-S138 [derived] Pre-fire opening. The founding event itself offers the choice between the Crown and the Charter to a human founder and applies the weighted AI choice from part 5 to an AI founder. The tree then starts with the fork already taken.
- E138-S139 [derived] The coronation of the Kingdom of the Mountains is a candidate for a super-event. It is gated by the Republic holding at least `highland_evo.crown_states` matching states beyond its founding states, and it is `open` until the maintainer accepts it.
- E138-S140 [derived] The log entry direction is a crown carried up a mountain road.

### Evolution III, The Highland Union, Chaos 800

- E138-S141 [derived] Active entry. The Republic can invite every independent country whose matching states are at least `highland_union.min_ratio` of its owned states and which owns at least `highland_union.min_states` matching states. Acceptance is voluntary annexation. A human invitee decides by popup and an AI invitee uses the weights in part 5.
- E138-S142 [derived] An accepted invitee becomes part of the Republic with its divisions kept as Highland Divisions and its leader, if any, offered an advisor seat of the matching kind. Its states receive Peaks Doctrine effects.
- E138-S143 [derived] Pre-fire opening. The founding merges up to `highland_union.founders` shortlisted founders in the same firing, subject to the same acceptance rules.
- E138-S144 [derived] The log entry direction is neighbouring ranges counted as one.

## Decision categories

- E138-S145 [derived] The Highland Banner is a decision category for the Republic with one category picture. It holds the Republic's decisions below.
- E138-S146 [derived] The Highland Question is a decision category for a host with at least one claimed state. It holds the host decisions below.

| Decision | Who sees it | Cost beyond political power | Effect | AI view |
| --- | --- | --- | --- | --- |
| E138-S147 [derived] Offer the Highland Compact | Republic against a host | Infantry equipment per ceded state, guarantee obligations and the access agreement | Opens the cession offer to the host | Taken against hosts that are weak, at war or already in the Stirring mood |
| E138-S148 [derived] Fund a Highland Network | Republic, for one claimed state | `highland_decision.network_trucks` trucks, `highland_decision.network_xp` army experience and `highland_decision.network_manpower` thousand manpower, lasting `highland_decision.network_days` days with a concurrent limit | Adds the network gain to that state's Allegiance pulse | Taken on Near Highlands states of a host at war |
| E138-S149 [derived] Call a Plebiscite | Republic, for a Ready state | The network funding of that state is spent and `highland_decision.plebiscite_stability` stability is risked on a Contested result | Asks the host to answer | Taken whenever a state is Ready and the host is weaker |
| E138-S150 [derived] Fortify the Passes | Republic | Civilian construction capacity for `highland_decision.fortify_days` days and artillery equipment | Raises forts in a matching state by one level up to `highland_decision.fort_cap` | Taken at war on the front |
| E138-S151 [derived] Raise Highland Levies | Republic | Infantry equipment and manpower per converted division | Converts infantry divisions into mountaineer divisions over time | Taken when equipment stock is above need |
| E138-S152 [derived] Core the Highlands | Republic, for a held state | `highland_decision.core_pp` political power and `highland_decision.core_days` days of construction capacity in the state | Adds the core and ends the claim | Taken when time and capacity allow |
| E138-S153 [derived] Trigger the Avalanche | Republic, after the Avalanche Doctrine focus | `highland_decision.avalanche_equipment` artillery equipment and a cooldown of `highland_decision.avalanche_cooldown` days | Gives attackers in one state attrition for `highland_decision.avalanche_days` days | Taken when attacked in a matching state by a larger force |
| E138-S154 [derived] Invite the Highland Countries | Republic under Evolution III | Army experience and a share of the invitee's manpower pledged as garrison | Sends the voluntary annexation offer | Taken when an invitee has weak diplomacy |
| E138-S155 [derived] Garrison the Highlands | Host | Divisions stationed in claimed states for as long as the decision stands | Reduces Allegiance by the garrison loss for each division | Taken when a state is Stirring or higher |
| E138-S156 [derived] Answer the Republic | Host | Varies by response | Answers the Compact or plebiscite request | Weighted by part 5 |

## Missions

- E138-S157 [derived] Hold the Passes. Offered at founding. The Republic holds every founding matching state without losing control for `highland_mission.hold_days` days. Success grants fort levels, stability `highland_mission.hold_stability` and a free Highland Network slot. Failure removes the stability bonus and leaves the rest.
- E138-S158 [derived] The First Compact. Offered with the first Compact offer. The Republic concludes one Compact within `highland_mission.first_days` days. Success gives the Compact cost reduction `highland_mission.first_discount` for the rest of the campaign. Failure leaves the cost unchanged.
- E138-S159 [derived] The Roof of the World. Offered when Highland Share reaches `highland_mission.roof_offer`. The Republic reaches the Roof of the World share and holds it for `highland_mission.roof_days` days. Success adds the national project Highland Mandate in part 2. Failure removes the offer until the share is reached again.

## Constants

- E138-S160 [derived] Evolution, decision and mission constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `highland_evo.seed` | 20 | `highland_evo.opening_start` | 30 |
| `highland_evo.crown_stability` | 0.15 | `highland_evo.crown_war_support` | 0.10 |
| `highland_evo.federal_discount` | 0.30 | `highland_evo.crown_states` | 10 |
| `highland_union.min_ratio` | 0.5 | `highland_union.min_states` | 2 |
| `highland_union.founders` | 3 | `highland_decision.network_trucks` | 500 |
| `highland_decision.network_xp` | 10 | `highland_decision.network_manpower` | 3 |
| `highland_decision.network_days` | 180 | `highland_decision.plebiscite_stability` | -0.05 |
| `highland_decision.fortify_days` | 60 | `highland_decision.fort_cap` | 4 |
| `highland_decision.core_pp` | 100 | `highland_decision.core_days` | 90 |
| `highland_decision.avalanche_equipment` | 100 | `highland_decision.avalanche_cooldown` | 120 |
| `highland_decision.avalanche_days` | 30 | `highland_mission.hold_days` | 365 |
| `highland_mission.hold_stability` | 0.10 | `highland_mission.first_days` | 365 |
| `highland_mission.first_discount` | 0.25 | `highland_mission.roof_offer` | 0.4 |
| `highland_mission.roof_days` | 180 | | |
