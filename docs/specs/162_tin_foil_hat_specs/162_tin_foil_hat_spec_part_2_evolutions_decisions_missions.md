# Event 162 Tin foil hat, part 2: evolutions, decisions and missions

Costs favour aluminium, radar equipment, army experience and consumer goods over political power.
Each Chaos tier carries at most one evolution.

## Evolutions

- E162-S036 [derived] Active entry applies the evolution to an existing Coalition. Pre-fire opening means the firing is already in the evolved form because the Chaos requirement was met at the firing.
- E162-S037 [derived] Evolution I, The Hat Catches On, Chaos 400. Active entry. Countries with Dread at least `tfh_evo.catch_min` that are not in the Coalition receive a leader hat news item and a choice to Adopt the Hat, which gives them Dread and Resolve values as a member. Adoption by a country that is already in another faction gives the Foil Hat Fashion spirit instead of membership.
- E162-S038 [derived] Pre-fire opening. The first invitation round already includes non-ally countries at the Dread threshold.
- E162-S039 [derived] Log direction is a hat appearing in photographs at foreign ministries.
- E162-S040 [derived] Evolution II, Vindication or Paranoia, Chaos 600. Active entry. After `tfh_evo.truth_days` days the event resolves toward Vindication when an alien event has occurred since the firing and toward Paranoia otherwise. The resolution is computed from the saved flags and no random choice is used for the main branch.
- E162-S041 [derived] Vindication gives the founder the Told You So spirit, raises Resolve by `tfh_evo.vindicate_resolve` for every member and lifts the Coalition's research speed in radar and detection by `tfh_evo.vindicate_research`.
- E162-S042 [derived] Paranoia raises false alarms. Each month a member in Panic may suffer a friendly-fire incident against one neighbour's border state, with probability `tfh_evo.incident_chance`, costing a small amount of the victim's opinion `tfh_evo.incident_opinion`, a few damaged radar installations and a Chaos award in part 3. The incident is capped at `tfh_evo.incident_cap` per country per year and never kills units or starts a war by itself.
- E162-S043 [derived] Pre-fire opening. The resolution clock starts at the firing.
- E162-S044 [derived] Log direction is a night of sirens answered by nobody.
- E162-S045 [derived] Evolution III, The Welcome Committee, Chaos 800. Active entry. A rival bloc named the Welcome Committee forms around the country with the lowest Dread among the Coalition's border neighbours, or around the highest-opinion non-member when none qualifies. Members of the Welcome Committee receive the Open Arms spirit and may not be invited to the Coalition. The two blocs are stored as a pair so a joint decision applies to both.
- E162-S046 [derived] The Welcome Committee's first state banquet is a candidate for a super-event. It is `open` until the maintainer accepts it.
- E162-S047 [derived] Pre-fire opening. The rival bloc is offered at the firing.
- E162-S048 [derived] Log direction is long tables set for guests who do not arrive.

## Decision categories

- E162-S049 [derived] The Sky Watch is a decision category for the founder and members.
- E162-S050 [derived] The Welcome Committee is a decision category under Evolution III.

| Decision | Who sees it | Cost beyond political power | Effect |
| --- | --- | --- | --- |
| E162-S051 [derived] Sky Watch Radar Ring | Member | `tfh_decision.radar_equipment` radar equipment and `tfh_decision.radar_al` aluminium | Raises detection in coastal and border states and raises Resolve |
| E162-S052 [derived] Foil Reserve | Member | `tfh_decision.foil_al` aluminium and consumer goods `tfh_decision.foil_goods` | Raises the stockpile spirit used by the hat trait |
| E162-S053 [derived] Debunking Commission | Member | `tfh_decision.debunk_goods` consumer goods and stability `tfh_decision.debunk_stability` | Lowers Dread by `tfh_dread.debunk` and reduces false alarms |
| E162-S054 [derived] Alert Drill | Member | `tfh_decision.drill_xp` army experience and `tfh_decision.drill_manpower` thousand manpower | Raises Resolve by `tfh_resolve.drill` |
| E162-S055 [derived] Coalition Levy | Founder | None, paid by members as `tfh_resolve.cost` Resolve | Collects shared radar output and raises detection for the whole Coalition |
| E162-S056 [derived] Hat Summit | Founder | `tfh_decision.summit_goods` consumer goods | Raises opinion between members by `tfh_decision.summit_opinion` |
| E162-S057 [derived] Leave the Coalition | Member | Stability `tfh_coalition.leave_stability` | Ends membership |
| E162-S058 [derived] State Banquet | Welcome Committee member | `tfh_decision.banquet_goods` consumer goods | Raises opinion with the Coalition and weakens the Coalition's Dread by `tfh_decision.banquet_dread` |
| E162-S059 [derived] Take the Hat Off | Founder | Stability `tfh_decision.hat_off_stability` | Removes the trait and lowers Resolve, the honest exit |

## Missions

- E162-S060 [derived] Clear Skies. The founder holds Resolve above `tfh_mission.skies_resolve` for `tfh_mission.skies_days` days. Success grants the Watchful Nation spirit with stability `tfh_mission.skies_stability`.
- E162-S061 [derived] Proof. The founder is vindicated by Evolution II. Success unlocks the Told You So spirit.
- E162-S062 [derived] A Quiet Night. A member goes `tfh_mission.peace_days` days without a false alarm. Success grants Level Head with Dread lowered by `tfh_mission.peace_dread`.

## Constants

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `tfh_evo.catch_min` | 40 | `tfh_evo.truth_days` | 540 |
| `tfh_evo.vindicate_resolve` | 10 | `tfh_evo.vindicate_research` | 0.15 |
| `tfh_evo.incident_chance` | 0.05 | `tfh_evo.incident_opinion` | -15 |
| `tfh_evo.incident_cap` | 2 | `tfh_decision.radar_equipment` | 400 |
| `tfh_decision.radar_al` | 3000 | `tfh_decision.foil_al` | 2000 |
| `tfh_decision.foil_goods` | 0.03 | `tfh_decision.debunk_goods` | 0.02 |
| `tfh_decision.debunk_stability` | -0.02 | `tfh_decision.drill_xp` | 15 |
| `tfh_decision.drill_manpower` | 10 | `tfh_decision.summit_goods` | 0.04 |
| `tfh_decision.summit_opinion` | 15 | `tfh_decision.banquet_goods` | 0.03 |
| `tfh_decision.banquet_dread` | -5 | `tfh_decision.hat_off_stability` | -0.03 |
| `tfh_mission.skies_resolve` | 60 | `tfh_mission.skies_days` | 365 |
| `tfh_mission.skies_stability` | 0.05 | `tfh_mission.peace_days` | 270 |
| `tfh_mission.peace_dread` | -10 | | |
