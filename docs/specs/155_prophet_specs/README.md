# Event 155: Prophet

This package specifies Event 155 for the maintainer.
All design below is a proposal and is recorded as `unresolved` until the maintainer accepts it, per `CLAUDE.md` Specs and Plans.
The only locked item is the catalog premise.
Nothing here has been implemented or run.

## Identity

| Field | Value |
| --- | --- |
| E155-S001 [locked] Event ID and name | 155, Prophet. Basis: catalog row 155 |
| E155-S002 [derived] Catalog idea | A prophet travels the world preaching peace, leaving sayings in every country he visits |
| E155-S003 [open] Type | Proposed Minor Fire-Once. One pilgrimage per campaign, with replay carried by origin, route and sayings. Unresolved |
| E155-S004 [open] Chaos level | Proposed 2, Gathering Storm, because a preacher of peace needs wars to matter. Unresolved |
| E155-S005 [open] Cluster | Proposed Peace, cluster 4, Medium severity. Unresolved |
| E155-S006 [derived] Catalog status | Unavailable, with blank Type, Chaos and cluster fields in the current export |
| E155-S007 [derived] Evolutions | Three proposed at Chaos 400, 600 and 800 |

## Design in one paragraph

One prophet walks a route that is built a stop at a time and weighted toward wars.
Each visited country receives a saying chosen to fit its situation and answers it in one of three ways.
Heeding carries a real burden and an oath, keeping quietly carries half of both, and silencing him costs standing.
Hearing measures how well a country keeps its saying, and Devout countries open a Pilgrim Road.
Evolutions add a following that carries sayings to neighbours, a counter voice that preaches the opposite, and a last pilgrimage that ends at the largest war with an offer of truce.

## Read the design

| File | What it defines |
| --- | --- |
| [Part 1](155_prophet_spec_part_1_core_and_targeting.md) | Entry, origin, route building, visit sequence and ending |
| [Part 2](155_prophet_spec_part_2_sayings_and_values.md) | Twelve sayings, three responses, Hearing, the oath and every constant |
| [Part 3](155_prophet_spec_part_3_evolutions_decisions_missions.md) | Three evolutions with both entry paths, two decision categories, missions |
| [Part 4](155_prophet_spec_part_4_ai_and_balance.md) | Route weight, response scoring, named scenarios and balance checks |
| [Part 5](155_prophet_spec_part_5_integrations_and_chaos.md) | Shared owners, cross-event links, Chaos map, log and cluster |
| [Part 6](155_prophet_spec_part_6_presentation_and_achievements.md) | Text direction, super-event, asset inventory and four achievements |
| [Acceptance matrix](155_prophet_acceptance_matrix.md) | Twenty-four planned cases with evidence class |

## Questions for the maintainer

- E155-S008 [open] Whether a narrow hook on the native declaration of war for the oath rule is acceptable. The alternative is an oath checked only at each saying pulse, which lets a war start and be punished up to thirty days later.
- E155-S009 [open] Whether the prophet should ever be killable. The proposal says never, so no country can end the pilgrimage early.
- E155-S010 [open] Whether the Truce on the Field earns a super-event.
- E155-S011 [open] Whether Keep Quietly, which carries no oath, should exist. It makes the choice a hedge, and removing it makes every answer a commitment.
- E155-S012 [open] Type, Chaos level and cluster as listed under Identity.

## Tooling as of 19 December 2026

- E155-S013 [derived] The hoi4-imagegen MCP families apply as listed in part 6: report event and news event pictures, idea icons at 64 by 64, decision icons at 32 by 32, decision category pictures, achievement triplets and one optional super-event picture. No flag, portrait, unit or focus family is needed.
- E155-S014 [derived] HOI4 Agent Tools renders apply to the saying event, the arrival event and the Event Details route view through `hoi4.event_render` and `hoi4.gui_render`.
- E155-S015 [derived] `hoi4.scenario_test` and `hoi4.mechanic_test` cover the route, the responses, the three evolutions, the Chaos awards and the achievement conditions. `hoi4.probability_inspect` and `hoi4.probability_analyze` cover the route and response weights through the scenarios in part 4.
- E155-S016 [derived] No 3D unit, model or animation is needed.
- E155-S017 [derived] No portrait is needed because the prophet has no face. If the maintainer later adds an advisor, it goes to `chaosx_portrait_creator` as a fictional generated portrait.
- E155-S018 [derived] The daily fire test covers the entry, a visit and the ending. No agent plays the game.
