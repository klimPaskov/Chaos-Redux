# Event 144: Freedom or Death

This package specifies Event 144 for the maintainer.
All design below is a proposal and is recorded as `unresolved` until the maintainer accepts it, per `CLAUDE.md` Specs and Plans.
The only locked item is the catalog premise.
Nothing here has been implemented or run.

## Identity

| Field | Value |
| --- | --- |
| E144-S001 [locked] Event ID and name | 144, Freedom or Death. Basis: catalog row 144 |
| E144-S002 [derived] Catalog idea | Subjects across the world declare independence and form the National Liberation Front. Their former masters can accept the separation or fight the simultaneous wars |
| E144-S003 [open] Type | Proposed Major, because it is a world-scale shock that fires once. Unresolved |
| E144-S004 [open] Chaos level | Proposed 3, Rising Chaos. Unresolved |
| E144-S005 [open] Cluster | Proposed Liberations, cluster 2, High severity. Unresolved |
| E144-S006 [derived] Catalog status | Unavailable, with blank Type, Chaos and cluster fields in the current export |
| E144-S007 [derived] Evolutions | Three proposed at Chaos 600, 800 and 1000 |

## Design in one paragraph

On one day nearly every subject in the world is scored for Independence Pressure, and at least seventy percent of them declare and join the National Liberation Front.
Each overlord answers every declarer with Accept, Reform, Buy Out or Fight, and a war gate keeps the resulting wars simultaneous and still playable.
The event releases nothing by itself.
It goes through the Event 063 in-place release primitive under a Liberation Release Coordinator plan, and asks Event 006 for new-country releases in the second evolution.
The Front has one visible value, Solidarity, that rises with victories and falls with betrayals, and the last evolution adds the Death Clause and a Congress that makes the Front permanent.

## Read the design

| File | What it defines |
| --- | --- |
| [Part 1](144_freedom_or_death_spec_part_1_core_and_targeting.md) | Pool, Independence Pressure, who declares, the Front and its leader and the firing order |
| [Part 2](144_freedom_or_death_spec_part_2_settlement_front_and_values.md) | Posture, stances, outcomes, the war gate, the Front and every constant |
| [Part 3](144_freedom_or_death_spec_part_3_evolutions_decisions_missions.md) | Three evolutions with both entry paths, three decision categories and missions |
| [Part 4](144_freedom_or_death_spec_part_4_ai_and_balance.md) | Worked pressure examples, AI stances, scenarios and balance checks |
| [Part 5](144_freedom_or_death_spec_part_5_integrations_and_chaos.md) | Event 063, coordinator, Event 006, Pact rule, Chaos map and registration |
| [Part 6](144_freedom_or_death_spec_part_6_presentation_and_achievements.md) | Text direction, super-events, asset inventory and four achievements |
| [Acceptance matrix](144_freedom_or_death_acceptance_matrix.md) | Twenty-five planned cases with evidence class |

## Questions for the maintainer

- E144-S008 [open] Whether Pact members that declare should be Associates of the Front as proposed, or leave the Pact through the Pact owner and join the Front.
- E144-S009 [open] Whether the coordinator's joint dispatcher grows a third participant or Event 144 opens a second plan for Event 006.
- E144-S010 [open] Whether the net-target Chaos compensation is wanted, since native independence awards would otherwise make a mass liberation reduce Chaos.
- E144-S011 [open] Whether human subjects may choose to Remain Loyal at a stability cost.
- E144-S012 [open] Whether the seventy percent declaration floor is right for a near-universal declaration.
- E144-S013 [open] Type, Chaos level and cluster as listed under Identity.

## Tooling as of 19 December 2026

- E144-S014 [derived] The hoi4-imagegen MCP families apply as listed in part 6: one faction emblem, report and news event pictures, idea icons at 64 by 64, decision icons at 32 by 32, decision category pictures, achievement triplets and the optional super-event pictures and map mode glyphs. No flag, portrait, unit or focus family is needed.
- E144-S015 [derived] HOI4 Agent Tools renders apply to the overlord board event, the Event Details declarer list and the optional pressure map mode through `hoi4.event_render`, `hoi4.gui_render` and `hoi4.map_inspect`.
- E144-S016 [derived] `hoi4.scenario_test` and `hoi4.mechanic_test` cover the pool, the pressure arithmetic, the settlement outcomes, the war gate, the Front, the evolutions and the Chaos awards. `hoi4.probability_inspect` and `hoi4.probability_analyze` cover the stance weights and the Reform acceptance.
- E144-S017 [derived] No 3D unit, model or animation is needed because Front Militia use vanilla infantry.
- E144-S018 [derived] The daily fire test covers the declaration, one settlement pair and each evolution entry. No agent plays the game.
