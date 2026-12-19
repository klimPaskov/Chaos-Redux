# Event 162: Tin foil hat

This package specifies Event 162 for the maintainer.
All design below is a proposal and is recorded as `unresolved` until the maintainer accepts it, per `CLAUDE.md` Specs and Plans.
The only locked item is the catalog premise.
Nothing here has been implemented or run.

## Identity

| Field | Value |
| --- | --- |
| E162-S001 [locked] Event ID and name | 162, Tin foil hat. Basis: catalog row 162 |
| E162-S002 [derived] Catalog idea | Alien fears lead the United States to form an anti-alien coalition, with its leader adopting a tin foil hat |
| E162-S003 [open] Type | Proposed Minor Fire-Once. Unresolved |
| E162-S004 [open] Chaos level | Proposed 2. Unresolved |
| E162-S005 [open] Cluster | Proposed Alien Invasions, cluster 17, Low severity. Unresolved |
| E162-S006 [derived] Evolutions | Three proposed at Chaos 400, 600 and 800 |

## Design in one paragraph

The United States forms the Anti-Alien Coalition around two public values, Alien Dread and Coalition Resolve, and its leader takes the Tin Foil Hat trait.
Members build radar rings and foil reserves paid in aluminium, radar and consumer goods, and a Debunking Commission pushes Dread down.
The first evolution spreads the hat as a fashion, the second resolves the coalition to Vindication or Paranoia from the world's actual alien history, and the third raises a rival Welcome Committee.
The humour is dry satire at the institution and never at anyone harmed.

## Read the design

| File | What it defines |
| --- | --- |
| [Part 1](162_tin_foil_hat_spec_part_1_core_and_values.md) | Targeting, public values, the hat, coalition and constants |
| [Part 2](162_tin_foil_hat_spec_part_2_evolutions_decisions_missions.md) | Three evolutions, decisions, missions and constants |
| [Part 3](162_tin_foil_hat_spec_part_3_ai_balance_and_integrations.md) | AI, scenarios, balance and shared systems |
| [Part 4](162_tin_foil_hat_spec_part_4_presentation_and_achievements.md) | Text direction, portraits, assets and achievements |
| [Acceptance matrix](162_tin_foil_hat_acceptance_matrix.md) | Fifteen planned cases with evidence class |

## Questions for the maintainer

- E162-S007 [open] Whether a United States that already leads a faction gets a second faction or the charter route.
- E162-S008 [open] Which sitting leader needs the sourced hat portrait variant at implementation.
- E162-S009 [open] Whether the dry satire tone is wanted.
- E162-S010 [open] Whether the Welcome Committee banquet earns a super-event.
- E162-S011 [open] Type, Chaos level and cluster as listed under Identity.

## Tooling as of 19 December 2026

- E162-S012 [derived] The hoi4-imagegen MCP families apply as listed in part 4: two faction emblems, report and news event pictures, idea icons at 64 by 64, one trait icon, decision icons at 32 by 32, decision category pictures, achievement triplets and the optional super-event picture.
- E162-S013 [derived] A real leader's hat portrait goes through `chaosx_portrait_creator` as a sourced placeholder and the user supplies the final.
- E162-S014 [derived] HOI4 Agent Tools renders apply to the founder popup, the History row and Event Details through `hoi4.event_render` and `hoi4.gui_render`.
- E162-S015 [derived] `hoi4.scenario_test` and `hoi4.mechanic_test` cover values, invitations, evolutions and incidents. `hoi4.probability_inspect` and `hoi4.probability_analyze` cover the invitation weights and incident probability.
- E162-S016 [derived] No 3D unit or model is needed.
- E162-S017 [derived] The daily fire test covers the founding and each evolution entry. No agent plays the game.
