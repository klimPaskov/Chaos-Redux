# Event 139: Mysterious creature

Status: unresolved proposal for maintainer acceptance, per CLAUDE.md "Specs and Plans". Nothing here is accepted, implemented or validated.
Prepared 19 December 2026 for implementation on 29 December 2026 by one session.

## Identity

| Field | Value | Basis |
| --- | --- | --- |
| Event ID | 139 | Catalog |
| Name | Mysterious creature | Catalog |
| Catalog idea | A creature feeds on crops and people in a random major country or the player, spreading fear until it is hunted. | Catalog |
| Type | Minor, repeatable | Proposed, `unresolved` (catalog blank) |
| Chaos level | 1 (Calm World) | Proposed, `unresolved` |
| Cluster | None | Proposed, `unresolved` |
| Evolutions | I It Learns, II The Brood | Proposed, `unresolved` |
| World-end scenario | None | Proposed |
| New country tag | None | |
| Super-event | None | |

## The experience in one paragraph

Fields are flattened overnight and a barn is found empty. The creature has no name, no confirmed shape and no schedule, only a trail of feeding sites. A country must learn what it is, choose how to hunt it and keep its people from panic while the creature moves from state to state and, if left alone, across the border. The hunt is a puzzle of partial information: five species, each with a terrain preference, a weakness and a resistance, revealed only through sightings.

## Package map

| File | Contents |
| --- | --- |
| [Part 1: Core flow and targeting](139_mysterious_creature_spec_part_1_core.md) | Target selection, phases, movement, spread, endings, evolutions |
| [Part 2: Mechanics and values](139_mysterious_creature_spec_part_2_mechanics_and_values.md) | Fear, Trail, species table, feeding, final confrontation, constants |
| [Part 3: Decisions, AI and balance](139_mysterious_creature_spec_part_3_decisions_ai_balance.md) | Responses, AI, arithmetic, scenarios |
| [Part 4: Integrations and presentation](139_mysterious_creature_spec_part_4_integrations_and_presentation.md) | Shared systems, log, text direction, art, achievements |
| [Acceptance matrix](139_mysterious_creature_acceptance_matrix.md) | Every item with its check |

## Open questions for the maintainer

1. Repeatable minor (proposal) versus fire-once.
2. Whether the Brood evolution is wanted, since it multiplies workload for the player.
3. Whether cluster 11 Various Anomalies (currently Chaos level 4 and fire-once members) should take it.
4. Which food-shock adapter of the famine system is the intended input (`docs/systems/famine_system.md`); the spec names the intent and leaves the exact call to the implementer after reading the adapters.

## Tooling as of 19 December 2026

- Imagegen families (`hoi4.image_*`): `report_event` for five species sighting pictures and the kill picture, `news_event` for two newspaper pictures (panic, spread), `decision` for eight decision icons, `decision_category_picture` and `decision_category_icon` for the category, `idea_spirit` for Panic, Hysteria, Trophy of the Hunt and Legend, `state_modifier` for Feeding Ground, `advisor_card` for the Master Tracker (fictional, through `hoi4.image_portrait`), `achievement` for the three states of each achievement.
- Renders: `hoi4.event_render` for the event chain, `hoi4.decision_inspect` for the category and its targets, `hoi4.map_inspect` to confirm adjacency of the sample states.
- Scenario tests: `hoi4.scenario_test` for the movement, spread and kill scenarios, `hoi4.mechanic_test` for the Fear and Trail arithmetic, `hoi4.probability_analyze` for the confrontation roll and species draw.
- Script checks: `hoi4.script_validate`, `python -B .tools/check.py quick`.
- Fire test: the daily test overlay fires event 139.
- 3D units: none. The creature is never a map unit; it exists as state variables and pictures. This is a deliberate choice so no model, counter or animation is needed.
- Portraits of real people: none.
