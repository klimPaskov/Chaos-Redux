# Event 166: The Custerdome

Status: unresolved proposal for maintainer acceptance, per CLAUDE.md "Specs and Plans". Nothing here is accepted, implemented or validated.
Prepared 19 December 2026 for implementation on 29 December 2026 by one session.

## Identity

| Field | Value | Basis |
| --- | --- | --- |
| Event ID | 166 | Catalog |
| Name | The Custerdome | Catalog |
| Catalog idea | The campaign can end in the Custerdome when chaos stays low through 1944, opening a rare place of wealth and peace. | Catalog (full row; Evo, cluster and Chaos columns are blank) |
| Type | Major | Catalog |
| Chaos level | 1 as the minimum tier, plus a maximum-Chaos streak condition | Proposed, `unresolved` (the event system has minimum tiers only) |
| Cluster | None | Proposed |
| Evolutions | I Gate Receipts, II The Open Dome | Proposed, `unresolved` |
| Endings | Retiring to the Dome (a country), Pax Custeriana (the world), the Dome Closes (failure) | Proposed, `unresolved` |
| New country tag | One, the Custerdome free city | Proposed |
| Super-events | Two, The Dome Opens and Pax Custeriana | Proposed |
| Manual scenario | Proposed, id to be allocated from `docs/specs/shared_identifier_registry.md` at implementation (the registry holds SCN-001 to SCN-033 on 19 December 2026) | `unresolved` |

## Reading of the name

The catalog row does not define the Custerdome. The proposal reads it as a domed arena free city on the old Montana frontier, named for General Custer (who appears in text only, never as a character) and echoing the arena of a famous post-apocalyptic film without ever quoting or depicting it. In the Dome, disputes are settled by champions before a paying crowd, and the gate receipts make everyone rich. This reading is the maintainer's to confirm (question 1).

## The experience in one paragraph

If the world keeps its head through 1944, a domed arena city rises on the Montana plain on New Year's Day 1945. Countries may join its Accord, share in its gate receipts and settle their wars as spectacle instead of slaughter. If enough of the great powers join and keep the peace, the campaign ends in the Custerdome, a rare world of wealth and peace. If Chaos returns the gates close.

## Package map

| File | Contents |
| --- | --- |
| [Part 1: Core flow and targeting](166_the_custerdome_spec_part_1_core.md) | The streak, the fire rule, the site, phases, endings |
| [Part 2: Mechanics and values](166_the_custerdome_spec_part_2_mechanics_and_values.md) | Accord, Treasury, Duels, prosperity, evolutions, every constant |
| [Part 3: Decisions, AI and balance](166_the_custerdome_spec_part_3_decisions_ai_balance.md) | Decisions, AI joining and duel acceptance, arithmetic, scenarios |
| [Part 4: Integrations and presentation](166_the_custerdome_spec_part_4_integrations_and_presentation.md) | Shared systems, window, super-events, assets, achievements |
| [Acceptance matrix](166_the_custerdome_acceptance_matrix.md) | Every item with its check |

## Open questions for the maintainer

1. Confirm the reading of the name (arena free city) or give the intended meaning.
2. Whether the event fires automatically on the first monthly tick after the streak completes (proposal) or is drawn through the Major pool with a weight.
3. Whether a positive world ending may use the world-end catalog, and whether the global Disable World End setting should switch Pax Custeriana off (proposal: it is listed as an ending with its own checkbox and the global switch also disables it, for consistency).
4. Whether the Chaos ceiling for "low" is the Calm World tier (below 200, proposal) or a larger bound.

## Tooling as of 19 December 2026

- Imagegen families (`hoi4.image_*`): `report_event` and `news_event` for the site, the first duel and the closing pictures, `super_event` for The Dome Opens and Pax Custeriana, `decision` for decision icons, `decision_category_picture` and `decision_category_icon`, `idea_spirit` for Dome Prosperity and Accord Member, `state_modifier` for the Dome site, `building` for the Dome landmark, `flag` for the Custerdome, `leader_portrait` for the fictional Ringmaster of the Dome (through `hoi4.image_portrait`), `faction_logo` for the Accord emblem, `gui_texture` for the Accord window, `achievement` for achievement states, `anim_blend_glow` optional for the Dome lights.
- Renders: `hoi4.gui_render` for the Accord window at each supported resolution, `hoi4.event_render` for the chain and endings, `hoi4.map_inspect` for the Dome site and the tag file.
- Scenario tests: `hoi4.scenario_test` for the streak cases, the fire rule, joining, duels, breach, collapse and both endings, `hoi4.mechanic_test` for the Treasury and dividend arithmetic, `hoi4.probability_analyze` for duel probabilities and AI joining weights.
- Script checks: `hoi4.script_validate`, `python -B .tools/check.py quick`.
- Fire test: the daily test overlay fires event 166 regardless of the streak, through the manual scenario path.
- 3D units: none. A Dome building uses an existing building entity unless the maintainer wants a landmark model (not proposed).
- Portraits of real people: none. General Custer and any other historical figure appear in text only.
