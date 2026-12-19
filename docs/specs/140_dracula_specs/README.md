# Event 140: Dracula

Status: unresolved proposal for maintainer acceptance, per CLAUDE.md "Specs and Plans". Nothing here is accepted, implemented or validated.
Prepared 19 December 2026 for implementation on 29 December 2026 by one session.

## Identity

| Field | Value | Basis |
| --- | --- | --- |
| Event ID | 140 | Catalog |
| Name | Dracula | Catalog |
| Catalog idea | Dracula terrorizes Transylvania and can found the Vampire Kingdom, which attacks its former controller and England before threatening the world. The one-battalion "Count Dracula" unit decides the kingdom's fate, and neighbors receive the "Fear of Dracula" national spirit until they confront it. | Catalog |
| Type | Major, fire once | Proposed, `unresolved` (catalog blank) |
| Chaos level | 3 (Rising Chaos) | Proposed, `unresolved` (catalog blank) |
| Cluster | None | Proposed, `unresolved` |
| Evolutions | I The Vampire Kingdom, II Voyage to England, III Night Over the World | Proposed, `unresolved` (catalog blank) |
| World-end scenario | None | Proposed |
| New country tag | One, the Vampire Kingdom | Required by the catalog idea |
| Super-event | One, the founding of the kingdom | Proposed |

## The experience in one paragraph

A night-time terror settles on the Carpathian ring. The state's controller either hunts the Count or watches Terror climb. If Terror reaches its ceiling while the Hunt is weak, the Count founds the Vampire Kingdom from the states he has darkened and marches on the controller who failed, then sails for England. One battalion, the Count himself, is the kingdom's heart: kill it and the kingdom shrivels, lose track of it and the night spreads.

## Package map

| File | Contents |
| --- | --- |
| [Part 1: Core flow and targeting](140_dracula_spec_part_1_core.md) | Phases, controller selection, ring states, ascension rule, evolutions |
| [Part 2: Mechanics and values](140_dracula_spec_part_2_mechanics_and_values.md) | Terror, Hunt, Blood, the Count unit and leader, Fear of Dracula, every constant |
| [Part 3: Decisions, AI and balance](140_dracula_spec_part_3_decisions_ai_balance.md) | Decisions and missions, AI, arithmetic, representative scenarios |
| [Part 4: Integrations and presentation](140_dracula_spec_part_4_integrations_and_presentation.md) | Shared systems, event log, details, super-event, assets, achievements |
| [Acceptance matrix](140_dracula_acceptance_matrix.md) | Every item with its check |

## Open questions for the maintainer

1. Major versus Minor Fire-Once classification and Chaos level 3 (catalog blank).
2. Whether the three proposed evolutions are wanted or the kingdom is the only escalation.
3. Whether the Count is a dedicated sub-unit with its own counter (cost: unit-family registration) or an ordinary infantry battalion carried by a leader's traits (the proposal).
4. Whether an optional Tithe action (paying Blood in civilian lives to slow Terror) is acceptable content.

## Tooling as of 19 December 2026

- Imagegen families (`hoi4.image_*`): `report_event` and `news_event` for the event pictures, `super_event` for the founding, `decision` for the decision icons, `idea_spirit` for Fear of Dracula and the controller spirits, `state_modifier` for ring-state modifiers, `commander_portrait` for Count Dracula and Professor Van Helsing (both fictional, generated through `hoi4.image_portrait`, no real person portrait is needed), `flag` for the Vampire Kingdom, `achievement` for the three achievement states, `gui_texture` for the Terror and Hunt panel, `counter_small` and `counter_large` only if question 3 chooses a dedicated sub-unit.
- Renders: `hoi4.event_render` for the event chain, `hoi4.gui_render` for the Terror and Hunt panel at the supported resolutions, `hoi4.map_inspect` to confirm the ring states, the released kingdom states and the tag file.
- Scenario tests: `hoi4.scenario_test` for the representative scenarios of part 3, `hoi4.mechanic_test` for the Terror, Hunt and ascension arithmetic, `hoi4.probability_analyze` (`analysis = compare`) for the weighted choices.
- Script checks: `hoi4.script_validate` on every changed file, `python -B .tools/check.py quick`.
- Fire test: the daily test overlay fires every event id, including the 140 entry.
- 3D units: none. The Count is an infantry battalion with a unique template and a leader; a bespoke counter is optional (question 3).
- Portraits of real people: none. Vlad III and Bram Stoker are referenced in text and research only.
