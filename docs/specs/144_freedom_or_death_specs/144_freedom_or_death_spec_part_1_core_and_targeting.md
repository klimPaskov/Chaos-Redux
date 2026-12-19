# Event 144 Freedom or Death, part 1: core flow and targeting

This part defines which subjects take part, how many declare, who leads the National Liberation Front and the order of the firing.
Part 2 owns settlement, the war gate and every constant.

## Premise

- E144-S019 [locked] Subjects across the world declare independence and form the National Liberation Front. Their former masters can accept the separation or fight the simultaneous wars. Basis: catalog row 144.
- E144-S020 [derived] Every declaring subject becomes independent in place, exactly as Event 063 does. The country, its states, army, leader, laws, research and diplomacy stay, and only its subject status and the arrangements that depended on it change.
- E144-S021 [derived] Event 063 Subjects Break Free releases a bounded batch and builds a Liberation Pact. Event 144 is the near-universal declaration with a named front and simultaneous mass wars. Neither absorbs the other, as Event 063 part 4 states.
- E144-S022 [derived] Event 144 never changes subject status or ownership by itself. Every release goes through the Event 063 release primitive under a Liberation Release Coordinator plan, and every release of a country that does not yet exist is requested from Event 006 Independence Wave through the same coordinator.

## The frozen pool

- E144-S023 [derived] A subject is in the pool when the country exists, is a subject of another country, owns at least one state, is not a participant of an open coordinator plan, is not inside an open Event 063 transaction and is not a reserved country of Events 005 or 006.
- E144-S024 [derived] The pool is frozen at the firing and the Independence Pressure of each member is computed once from the frozen facts. A release that changes faction membership, strength or autonomy totals never changes the pool or the scores of the remaining members.
- E144-S025 [derived] With fewer than `fod_pool.min_subjects` valid subjects the event is not selectable and the threshold is not relaxed.
- E144-S026 [derived] A human-controlled subject is in the pool and receives its own choice described below.

## Independence Pressure

- E144-S027 [derived] Independence Pressure is `fod_pressure.base` plus the subject's autonomy ratio multiplied by `fod_pressure.autonomy_weight`, plus `fod_pressure.strength_weight` multiplied by the subject's strength as a share of its overlord's up to a cap of one, plus `fod_pressure.war_weight` per active war of the overlord up to `fod_pressure.war_cap`, plus `fod_pressure.unstable_weight` when the overlord's stability is below `fod_pressure.unstable_below`, plus `fod_pressure.ideology_weight` when the subject's ruling ideology differs from the overlord's, plus `fod_pressure.opinion_weight` for each ten points that the subject's opinion of the overlord lies below zero, plus `fod_pressure.chaos_weight` for each Chaos tier above Calm World.
- E144-S028 [derived] Pressure is reduced by `fod_pressure.garrison_weight` for each overlord division stationed in the subject's states up to `fod_pressure.garrison_cap`, and by `fod_pressure.recent_release` when the country was released by another Chaos Redux event in the last `fod_pressure.recent_days` days.
- E144-S029 [derived] Saying Debts Forgiven and Every Flag Is Folded from Event 155 and a recent global autonomy increase from Event 117 add `fod_pressure.link_weight` each when active. The firing reads their flags and no other change is made to those events.
- E144-S030 [derived] Each score and the facts behind it are stored in the pool record so Event Details can show why a subject declared.

## Who declares

- E144-S031 [derived] The declaring set is every pool member with pressure at or above `fod_pressure.declare_threshold`, extended by the highest remaining pressures until at least `fod_pressure.floor_share` of the pool is included. No member with pressure below `fod_pressure.hard_floor` is ever added.
- E144-S032 [derived] A pool member left out of the set is a Loyal Subject. It receives the Loyal Subject spirit, which raises its autonomy gain and its opinion of its overlord, and it may be invited to the Front later.
- E144-S033 [derived] A human subject in the set receives a choice. Declare joins the Front and carries the standard cost of a war of independence. Remain Loyal removes the country from the set, gives it Loyal Subject and costs `fod_pressure.loyal_stability` stability because the country expected freedom.
- E144-S034 [derived] A human who does not answer within `fod_settle.answer_days` days Declares.
- E144-S035 [derived] Members are processed in descending pressure with the lower stable country identifier breaking ties so the set is deterministic.

## The Front and its leader

- E144-S036 [derived] The National Liberation Front is created on the firing day as a faction from a faction template. When Event 063's Liberation Pact is active the Front is that faction under the rule in part 5.
- E144-S037 [derived] Every declarer joins at once. Declarers whose overlord is not at war with them keep their membership through the settlement.
- E144-S038 [derived] The leader is the declarer with the highest Front Standing, which is its industrial output share among declarers plus its army size share among declarers plus `fod_front.autonomy_bonus` when its autonomy was high. A human among the top three is preferred.
- E144-S039 [derived] A human leader receives an event that explains the faction and its council decisions. An AI leader receives the Front strategy in part 4.
- E144-S040 [derived] The faction name is fixed as the National Liberation Front. The emblem and colour are set from the template.

## Firing order

- E144-S041 [derived] Freeze the pool, compute pressure and select the set.
- E144-S042 [derived] Open one coordinator plan with owner Event 144 in the in-place mode and reserve every declarer and its overlord. Rows are written for countries only, because no new tag and no territory are involved. A failed reservation replaces the member by the next highest pressure from the frozen pool before the first release.
- E144-S043 [derived] Release every reserved declarer through the Event 063 primitive in descending pressure. After the first release the pool is not rebuilt and a later invalid member is skipped.
- E144-S044 [derived] Create the Front, add the declarers and elect the leader.
- E144-S045 [derived] Run the overlord settlement of part 2 for every pair.
- E144-S046 [derived] Register every successful release in the shared liberation origin with origin Event 144, publish the summary and clear the plan and every temporary mark.
- E144-S047 [derived] No daily, weekly or monthly all-country action is used. Later steps are driven by delayed events of the countries involved.
