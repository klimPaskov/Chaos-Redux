# Event 138 The Kingdom of the Mountains, part 2: mechanics and values

This part defines how the Republic turns claims into states without a single road to conquest, what hosts feel and every tunable constant.
Constants are `script_constants` entries read as `constant:<category>.<key>`.
Terrain, combat, resource and building modifier keys named here are working names confirmed against the installed modifiers documentation during implementation.

## Public values

- E138-S052 [derived] The mechanic shows two persistent values. Highland Share is the share of all matching states the Republic owns. Allegiance is the mood of one claimed state, shown in the state's own tooltip. Everything else stays internal.
- E138-S053 [derived] Highland Share appears on the Peaks Doctrine spirit and in Event Details as owned states over total matching states.

## Three roads to the highlands

- E138-S054 [derived] War uses the standard claim wargoal. The Republic is built to fight in the mountains and is weak outside them, which the Peaks Doctrine below makes explicit.
- E138-S055 [derived] The Compact is a negotiated cession by a willing host. It is the road of the strong diplomat.
- E138-S056 [derived] The plebiscite is the road of the patient organiser. A claimed state grows warm to the Republic and then votes to join.
- E138-S057 [derived] The three roads trade speed for cost. War is fast and draws allies and Chaos. The Compact is slow and costs equipment. The plebiscite is the slowest and costs the least, and a Contested plebiscite turns into a justified war.

## Peaks Doctrine

- E138-S058 [derived] The Republic holds the Peaks Doctrine spirit for as long as it exists. Its divisions in matching states gain attack `highland_peaks.attack` and defence `highland_peaks.defence`, move faster by `highland_peaks.move` and take no mountain or hill attrition. Its divisions outside matching states lose organisation recovery by `highland_peaks.outside_org`.
- E138-S059 [derived] Matching states the Republic owns yield `highland_peaks.mine_output` more resource extraction.
- E138-S060 [derived] Every matching state the Republic owns holds at least `highland_force.fort_level` land fort levels after the founding and after each acquisition, at no cost to the Republic.
- E138-S061 [derived] The Republic has an unmistakable identity. It cannot be pushed out of its mountains and it cannot afford to leave them.

## Opening forces

- E138-S062 [derived] The founding raises `highland_force.guard_divisions` Highland Guard divisions of vanilla mountaineers with the standard support companies, placed in the Republic's matching states in proportion to their victory point value.
- E138-S063 [derived] The founding grants the mountaineer infantry technology when missing. The exact technology key is confirmed against the technology files at implementation.
- E138-S064 [derived] The Raise Highland Levies decision in part 4 turns infantry divisions into mountaineers over time.
- E138-S065 [derived] No new unit, counter or 3D model is needed. The vanilla mountaineers sub-unit and its vanilla counter are used as they are.

## Hosts and the Highland Question

- E138-S066 [derived] Every host holds the Highland Question spirit, which tracks the mood of its claimed states. Each claimed state moves through four moods by its Allegiance. Quiet is below `highland_allegiance.stirring`. Stirring is from `highland_allegiance.stirring`. Rising is from `highland_allegiance.rising`. Ready is from `highland_allegiance.ready`.
- E138-S067 [derived] A Stirring state loses local manpower `highland_question.stirring_manpower`. A Rising state loses local manpower `highland_question.rising_manpower` and building speed `highland_question.rising_building`. A Ready state allows the Republic to call a plebiscite.
- E138-S068 [derived] The host receives one event at the first Stirring state. It offers Hold the Passes, Open Talks and Ignore. Hold the Passes opens the garrison decision in part 4, Open Talks opens a Compact conversation and Ignore does nothing.

## Allegiance

- E138-S069 [derived] Allegiance of a claimed state runs from 0 to `highland_allegiance.max` and starts at `highland_allegiance.start`.
- E138-S070 [derived] Each host has one pulse event every `highland_allegiance.pulse_days` days that visits only that host's claimed states in a bounded loop. The pulse stops when the host owns no claimed state.
- E138-S071 [derived] Each pulse adds `highland_allegiance.base_gain`, plus `highland_allegiance.network_gain` when the Republic funds a Highland Network in that state, plus `highland_allegiance.war_gain` when the host is at war, plus `highland_allegiance.unstable_gain` when the host's stability is below `highland_allegiance.unstable_below`.
- E138-S072 [derived] Each pulse subtracts `highland_allegiance.garrison_loss` per host division stationed in the state up to `highland_allegiance.garrison_cap`, and subtracts `highland_allegiance.compact_loss` when the host has signed a Compact with the Republic.
- E138-S073 [derived] Allegiance of a state in a Compact, a host reservation, a coordinator plan or an open war between the Republic and the host's overlord does not move.

## The Compact

- E138-S074 [derived] The Compact is offered to one host for one to `highland_compact.max_states` claimed states of its choice from the Republic's side. The Republic names the states.
- E138-S075 [derived] The Republic pays with a Guarantee of the host's independence, with military access through the ceded highlands for `highland_compact.access_days` days and with an equipment shipment of `highland_compact.equipment` infantry equipment per ceded state. The Republic picks the mix and each term has its own cost line.
- E138-S076 [derived] A Compact cannot cede more than `highland_compact.max_share` of the host's states and cannot cede a host's capital, its last matching state or any state in a reservation. The host-survival rule of the Liberation Release Coordinator applies in spirit and the host keeps at least one state.
- E138-S077 [derived] The host accepts or refuses on its own weights. The weights are in part 5.
- E138-S078 [derived] On acceptance the state moves through the ownership-transfer effect with the owner and controller both set, the claim clears, the Fort levels apply and the Allegiance record is deleted.

## The plebiscite

- E138-S079 [derived] The Republic can call a plebiscite for a Ready state, and no more than `highland_plebiscite.monthly_cap` per month. Each call costs Highland Network supplies described in part 4.
- E138-S080 [derived] The host chooses Allow, Contest or Suppress.
- E138-S081 [derived] Allow transfers the state, gives the host opinion `highland_plebiscite.allow_opinion` with the Republic and clears the claim.
- E138-S082 [derived] Contest sends garrison divisions and reduces Allegiance by `highland_plebiscite.contest_loss` and the Republic receives no wargoal.
- E138-S083 [derived] Suppress costs the host `highland_plebiscite.suppress_xp` army experience and `highland_plebiscite.suppress_equipment` infantry equipment, resets Allegiance to `highland_plebiscite.suppress_reset` and gives the Republic a justified wargoal against the host over that state.
- E138-S084 [derived] Human hosts get a full popup and AI hosts use the weights in part 5.

## Roof of the World

- E138-S085 [derived] When Highland Share reaches `highland_roof.share` the Republic receives the Roof of the World spirit. It stays for as long as Highland Share stays above `highland_roof.hold`.
- E138-S086 [derived] The spirit gives combat bonuses of `highland_roof.combat` in matching states, factory output `highland_roof.output`, manpower `highland_roof.manpower` and grants attackers in matching states an attrition penalty of `highland_roof.enemy_attrition`.
- E138-S087 [derived] The values are deliberately overpowered for a special chaos country that has taken most of the world's mountains. They are tied to terrain and to a share that only a long route can reach, so ordinary countries cannot reach them by accident.

## Tunable constants

- E138-S088 [derived] Registry, founder and claim constants.

| Constant | Proposed value | Meaning |
| --- | --- | --- |
| `highland_registry.mountain_share` | 0.5 | Share of mountain provinces that makes a Mountain state |
| `highland_registry.highland_share` | 0.6 | Share of mountain and hills provinces that makes a Hill state |
| `highland_founder.min_states` | 3 | Matching states a candidate must own |
| `highland_founder.min_ratio` | 0.5 | Matching share of owned states |
| `highland_founder.max_faction` | 6 | Largest faction a leader candidate may lead |
| `highland_founder.capital_bonus` | 1.0 | Score bonus for a matching capital |
| `highland_founder.shortlist` | 3 | Candidates in the weighted pick |
| `highland_claims.near_distance` | 2 | Neighbour graph hops that make a state Near |
| `highland_claims.core_days` | 180 | Control time before the Core decision opens |

- E138-S089 [derived] Peaks, force and roof constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `highland_peaks.attack` | 0.25 | `highland_peaks.defence` | 0.30 |
| `highland_peaks.move` | 0.25 | `highland_peaks.outside_org` | -0.20 |
| `highland_peaks.mine_output` | 0.50 | `highland_force.fort_level` | 2 |
| `highland_force.guard_divisions` | 6 | `highland_roof.share` | 0.6 |
| `highland_roof.hold` | 0.5 | `highland_roof.combat` | 0.60 |
| `highland_roof.output` | 0.35 | `highland_roof.manpower` | 0.50 |
| `highland_roof.enemy_attrition` | 0.50 | | |

- E138-S090 [derived] Allegiance, Compact and plebiscite constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `highland_allegiance.max` | 100 | `highland_allegiance.start` | 10 |
| `highland_allegiance.stirring` | 30 | `highland_allegiance.rising` | 60 |
| `highland_allegiance.ready` | 80 | `highland_allegiance.pulse_days` | 30 |
| `highland_allegiance.base_gain` | 1 | `highland_allegiance.network_gain` | 4 |
| `highland_allegiance.war_gain` | 3 | `highland_allegiance.unstable_gain` | 2 |
| `highland_allegiance.unstable_below` | 0.5 | `highland_allegiance.garrison_loss` | 2 |
| `highland_allegiance.garrison_cap` | 8 | `highland_allegiance.compact_loss` | 5 |
| `highland_question.stirring_manpower` | -0.10 | `highland_question.rising_manpower` | -0.20 |
| `highland_question.rising_building` | -0.15 | `highland_compact.max_states` | 4 |
| `highland_compact.access_days` | 730 | `highland_compact.equipment` | 2000 |
| `highland_compact.max_share` | 0.25 | `highland_plebiscite.monthly_cap` | 2 |
| `highland_plebiscite.allow_opinion` | 20 | `highland_plebiscite.contest_loss` | 25 |
| `highland_plebiscite.suppress_xp` | 30 | `highland_plebiscite.suppress_equipment` | 4000 |
| `highland_plebiscite.suppress_reset` | 40 | | |
