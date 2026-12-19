# Event 158: Tomorrow's Girls

Status: unresolved proposal for maintainer acceptance, per CLAUDE.md "Specs and Plans". Nothing here is accepted, implemented or validated.
Prepared 19 December 2026 for implementation on 29 December 2026 by one session.

## Identity

| Field | Value | Basis |
| --- | --- | --- |
| Event ID | 158 | Catalog |
| Name | Tomorrow's Girls | Catalog |
| Catalog idea | An alien invasion begins through the mysterious song "Tomorrow's Girls" by Donald Fagen. A social game asks whether each girl is human or alien. | Catalog |
| Type | Minor, fire once | Proposed, `unresolved` (catalog blank) |
| Chaos level | 2 (Gathering Storm) | Proposed, `unresolved` |
| Cluster | 17 Alien Invasions, proposed High member alongside Event 43 | Proposed, `unresolved` |
| Evolutions | I The Signal Grows, II The Arrival | Proposed, `unresolved` |
| New country tag | One, the Tomorrow Collective, created only at the Arrival | Proposed |
| Super-event | One, the Arrival | Proposed |

## Writing constraint

The song is named by title only. No lyric, fragment, paraphrase of its words or description of its content appears in any file, localisation key, picture prompt or quote. Donald Fagen is credited as the song's artist in the event details at most; no portrait of him is made, and no real person appears in the event.

## The experience in one paragraph

A song nobody can trace begins on radios everywhere, and people feel slightly better for hearing it. Eight women appear in eight countries, each tied to the signal. Some are human, some are not, and each government must decide, with imperfect clues, which to welcome and which to quarantine. A wrong welcome lets the alien grow the Contact; a wrong quarantine jails a neighbor and costs the country its decency. If Contact reaches its ceiling the sleepers awaken, and the Tomorrow Collective rises out of the welcoming states.

## Package map

| File | Contents |
| --- | --- |
| [Part 1: Core flow and targeting](158_tomorrows_girls_spec_part_1_core.md) | The signal, host selection, dossiers, phases, endings, evolutions |
| [Part 2: Mechanics and values](158_tomorrows_girls_spec_part_2_mechanics_and_values.md) | Tells model, verdicts, Contact, Arrival, Collective, every constant |
| [Part 3: Decisions, AI and balance](158_tomorrows_girls_spec_part_3_decisions_ai_balance.md) | Decisions, AI judgement, Bayesian arithmetic, scenarios |
| [Part 4: Integrations and presentation](158_tomorrows_girls_spec_part_4_integrations_and_presentation.md) | Shared systems, the dossier window, log, super-event, assets, achievements |
| [Acceptance matrix](158_tomorrows_girls_acceptance_matrix.md) | Every item with its check |

## Open questions for the maintainer

1. Minor Fire-Once with cluster 17 membership, or Major (catalog blank).
2. Whether the signal's mild stability bonus before the Arrival is wanted.
3. Whether quarantine of wrongly judged humans may feed the camp and genocide systems (the proposal keeps it separate, with Condemnation only).
4. Whether a dedicated dossier window is acceptable or a decision-only surface is preferred.

## Tooling as of 19 December 2026

- Imagegen families (`hoi4.image_*`): `report_event` and `news_event` for the event pictures, `super_event` for the Arrival, `decision` for decision icons, `idea_spirit` for Signal Euphoria, Witch Hunt and Open Arms spirits, `state_modifier` for awakened cell states, `leader_portrait` for the eight Girls and the Collective's leader (fictional, generated through `hoi4.image_portrait`, shown in the window and the leader slot), `flag` for the Collective, `achievement` for achievement states, `gui_texture` for the dossier board.
- Renders: `hoi4.gui_render` for the dossier window at each supported resolution and state (unknown tells, revealed tells, verdict locked), `hoi4.event_render` for the event chain, `hoi4.map_inspect` for the awakened state set.
- Scenario tests: `hoi4.scenario_test` for the host selection, verdict, revocation and Arrival scenarios, `hoi4.mechanic_test` for the tells model and Contact arithmetic, `hoi4.probability_analyze` for the AI judgement accuracy.
- Script checks: `hoi4.script_validate` on every changed file, `python -B .tools/check.py quick`.
- Fire test: the daily test overlay fires event 158.
- 3D units: none. Collective units are existing infantry and armour sub-units.
- Portraits of real people: none. The eight Girls are fictional, generated through `hoi4.image_portrait` and archived through `chaosx_portrait_creator`. No picture of the artist is produced.
