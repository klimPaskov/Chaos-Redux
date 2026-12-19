# Event 138: The Kingdom of the Mountains

This package specifies Event 138 for the maintainer.
All design below is a proposal and is recorded as `unresolved` until the maintainer accepts it, per `CLAUDE.md` Specs and Plans.
The only locked item is the catalog premise.
Nothing here has been implemented or run.

## Identity

| Field | Value |
| --- | --- |
| E138-S001 [locked] Event ID and name | 138, The Kingdom of the Mountains. Basis: catalog row 138 |
| E138-S002 [derived] Catalog idea | A mountain and hill country forms the Mountain Republic and claims every matching state |
| E138-S003 [open] Type | Proposed Minor Fire-Once. A country is founded once per campaign. Unresolved |
| E138-S004 [open] Chaos level | Proposed 2, Gathering Storm. Unresolved |
| E138-S005 [open] Cluster | Proposed Formables, High severity. Unresolved |
| E138-S006 [derived] Catalog status | Unavailable, with blank Type, Chaos and cluster fields in the current export |
| E138-S007 [derived] Evolutions | Three proposed at Chaos 400, 600 and 800 |
| E138-S008 [open] Country tag | Proposed `MTR`, pending the tag collision audit |

## Design in one paragraph

A country whose states are mostly mountain or hill terrain turns into the Mountain Republic and claims every such state in the world.
Terrain is classified offline from the vanilla province data because the engine cannot test it per state.
The Republic reaches its claims by war, by the Compact that willing hosts accept for equipment and guarantees, or by funded networks that raise the mood of a state until it can vote to join.
It cannot be pushed out of the mountains and it is weak outside them.
Evolutions seed the networks, offer a crown or a federal charter and finally invite whole mountain countries into a union, and a Republic that holds most of the world's peaks receives the Roof of the World, which is meant to be overpowered.

## Read the design

| File | What it defines |
| --- | --- |
| [Part 1](138_the_kingdom_of_the_mountains_spec_part_1_core_and_targeting.md) | Highland classification, founder selection, founding and claims |
| [Part 2](138_the_kingdom_of_the_mountains_spec_part_2_mechanics_and_values.md) | Peaks Doctrine, the three roads, Allegiance, Compact, plebiscite, Roof of the World and constants |
| [Part 3](138_the_kingdom_of_the_mountains_spec_part_3_country_package_and_focus_tree.md) | Country package and the five-lane Highland focus tree |
| [Part 4](138_the_kingdom_of_the_mountains_spec_part_4_evolutions_decisions_missions.md) | Three evolutions with both entry paths, decisions and missions |
| [Part 5](138_the_kingdom_of_the_mountains_spec_part_5_ai_and_balance.md) | Founder, host and invitee AI, scenarios and tempo checks |
| [Part 6](138_the_kingdom_of_the_mountains_spec_part_6_integrations_and_chaos.md) | Shared owners, Chaos map, log and cluster |
| [Part 7](138_the_kingdom_of_the_mountains_spec_part_7_presentation_and_achievements.md) | Text direction, asset inventory, portraits and four achievements |
| [Acceptance matrix](138_the_kingdom_of_the_mountains_acceptance_matrix.md) | Twenty-five planned cases with evidence class |

## Questions for the maintainer

- E138-S009 [open] Whether `MTR` is the right tag after the collision audit.
- E138-S010 [open] Whether the narrow state ownership hook that refreshes claims is acceptable.
- E138-S011 [open] Whether Compact and plebiscite transfers may use the Liberation Release Coordinator's host reservation effect, or must use an event-owned check.
- E138-S012 [open] Which `.tools` folder owns the terrain registry generator.
- E138-S013 [open] Whether the coronation earns a super-event.
- E138-S014 [open] Type, Chaos level and cluster as listed under Identity.

## Tooling as of 19 December 2026

- E138-S015 [derived] The hoi4-imagegen MCP families apply as listed in part 7: flat flags in three sizes, two fictional portraits, focus icons at 94 by 86, idea icons at 64 by 64, decision icons at 32 by 32, decision category pictures, report and news event pictures, achievement triplets and the optional super-event picture and map mode glyphs.
- E138-S016 [derived] The two portraits are fictional leaders of a fictional polity and go to `chaosx_portrait_creator` through the generated route. No real person is portrayed.
- E138-S017 [derived] HOI4 Agent Tools renders apply to the focus tree through `hoi4.focus_render`, to the registry through `hoi4.map_inspect`, and to events and Event Details through `hoi4.event_render` and `hoi4.gui_render`.
- E138-S018 [derived] `hoi4.scenario_test` and `hoi4.mechanic_test` cover the founding, the three roads, the evolutions and the Chaos awards. `hoi4.probability_inspect` and `hoi4.probability_analyze` cover the founder pick and the host and invitee weights.
- E138-S019 [derived] No 3D unit, model or animation is needed because the vanilla mountaineers sub-unit and counter are used.
- E138-S020 [derived] The daily fire test covers the founding, a pulse and each evolution entry. No agent plays the game.
