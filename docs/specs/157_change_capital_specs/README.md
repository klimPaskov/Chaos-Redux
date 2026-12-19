# Event 157: Change capital

This package specifies Event 157 for the maintainer.
All design below is a proposal and is recorded as `unresolved` until the maintainer accepts it, per `CLAUDE.md` Specs and Plans.
The only locked item is the catalog premise.
Nothing here has been implemented or run.

## Identity

| Field | Value |
| --- | --- |
| E157-S001 [locked] Event ID and name | 157, Change capital. Basis: catalog row 157 |
| E157-S002 [derived] Catalog idea | Every country moves its capital to a random state |
| E157-S003 [open] Type | Proposed Minor Repeatable. Each firing is an independent transaction and the previous capital is excluded. Unresolved |
| E157-S004 [open] Chaos level | Proposed 2, Gathering Storm. Unresolved |
| E157-S005 [open] Cluster | Proposed Randomizations, cluster 14, High severity, because Event 046 holds the Medium slot. Unresolved |
| E157-S006 [derived] Catalog status | Unavailable, with blank Type, Chaos and cluster fields in the current export |
| E157-S007 [derived] Evolutions | Three proposed at Chaos 400, 600 and 800 |

## Design in one paragraph

On one morning every country draws a new capital uniformly from its safest non-empty tier of owned states.
Each country answers the draw by moving at once, moving in stages or buying one reroll, and then lives through a three-stage strain scaled by distance, rail connection, war and occupation.
Seat Fit grades the new capital from Poor to Excellent and grants a standing modifier that stays until the capital changes again.
Evolutions scatter three ministries to separate states, keep the government wandering until it settles and let old capitals call for their government to come home.
The event also becomes the owner of the shared capital relocation effect that Events 046 and 028 call.

## Read the design

| File | What it defines |
| --- | --- |
| [Part 1](157_change_capital_spec_part_1_core_and_targeting.md) | Firing transaction, roster, state tiers and the uniform draw |
| [Part 2](157_change_capital_spec_part_2_mechanics_and_values.md) | Seat Fit, the three answers, strain, the old capital and every constant |
| [Part 3](157_change_capital_spec_part_3_evolutions_decisions_missions.md) | Three evolutions with both entry paths, decisions and missions |
| [Part 4](157_change_capital_spec_part_4_ai_and_balance.md) | Answer scoring, worked strain durations, scenarios and balance checks |
| [Part 5](157_change_capital_spec_part_5_integrations_and_chaos.md) | Shared owners, the capital consumers audit and the Chaos map |
| [Part 6](157_change_capital_spec_part_6_presentation_and_achievements.md) | Text direction, asset inventory and four achievements |
| [Acceptance matrix](157_change_capital_acceptance_matrix.md) | Twenty-three planned cases with evidence class |

## Questions for the maintainer

- E157-S008 [open] Whether Event 157 should own the shared capital relocation effect for Events 046 and 028, or whether the effect belongs in a neutral shared file.
- E157-S009 [open] Whether Evolution I may place ministries in states the player has not yet connected by rail, which creates immediate Cut Off penalties.
- E157-S010 [open] Whether the Seats of Government state map mode is wanted.
- E157-S011 [open] Whether the reroll should exist at all, since the catalog says random.
- E157-S012 [open] Type, Chaos level and cluster as listed under Identity.

## Tooling as of 19 December 2026

- E157-S013 [derived] The hoi4-imagegen MCP families apply as listed in part 6: report event and news event pictures, idea icons at 64 by 64, decision icons at 32 by 32, one decision category picture, achievement triplets and optional map mode glyphs. No flag, portrait, unit or focus family is needed.
- E157-S014 [derived] HOI4 Agent Tools renders apply to the answer event with its tooltips, the Event Details relocation list and the optional map mode through `hoi4.event_render`, `hoi4.gui_render` and `hoi4.map_inspect`.
- E157-S015 [derived] `hoi4.scenario_test` and `hoi4.mechanic_test` cover the transaction, the draw, the strain, the three evolutions and the Chaos awards. `hoi4.probability_inspect` and `hoi4.probability_analyze` cover the uniform draw and the answer weights.
- E157-S016 [derived] No 3D unit, model or animation is needed.
- E157-S017 [derived] The daily fire test covers the firing and each evolution entry. No agent plays the game.
