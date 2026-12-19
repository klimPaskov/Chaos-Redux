# Event 55 Specification Pack

## Design authority and current workflow

The package attributes its premise to the supplied user brief.
The original user message and claim-level acceptance record are not reproduced here, so approval of expanded mechanics remains unresolved until the implementation owner records the supporting user decision or parent acceptance.
Historical planning reviews, catalog snapshots, and package status labels do not establish approval or current implementation.
Use current [AGENTS.md](../../../AGENTS.md), [event guidance](../../../.claude/skills/chaos-redux-events/SKILL.md), [asset guidance](../../../.claude/skills/chaos-redux-event-assets/SKILL.md), and [subagent guidance](../../../.claude/skills/chaos-redux-subagents/SKILL.md) for execution.
The source design remains in the files listed below.

## The Great Infrastructure Project

This folder is the source design package for Chaos Redux Event 55.

The event is a Minor Repeatable member of the Positive Economy cluster. Its first successful targeting gives one ordinary country maximum constructed infrastructure in every state it owns at that moment. The country then receives a persistent national works program that can survey, finance, build, operate, damage, repair, and expand major transport projects.

The specification keeps the large opening reward requested by the event concept. Balance comes from recipient history, project limits, real construction commitments, route validity, partner consent, maintenance, and the reduced value of later repeat firings. The opening grant is not weakened into a small modifier.

## Reading order

1. `specs/055_the_great_infrastructure_project_spec_part_1_core.md`
2. `specs/055_the_great_infrastructure_project_spec_part_2_candidate_generation.md`
3. `specs/055_the_great_infrastructure_project_spec_part_3_project_lifecycle.md`
4. `specs/055_the_great_infrastructure_project_spec_part_4_project_families.md`
5. `specs/055_the_great_infrastructure_project_spec_part_5_international_corridors_and_crossings.md`
6. `specs/055_the_great_infrastructure_project_spec_part_6_evolutions_and_repeat_firings.md`
7. `specs/055_the_great_infrastructure_project_spec_part_7_ai_balance_and_variants.md`
8. `specs/055_the_great_infrastructure_project_spec_part_8_integrations_cluster_and_persistence.md`
9. `specs/055_the_great_infrastructure_project_spec_part_9_presentation_assets_and_achievements.md`
10. `specs/055_the_great_infrastructure_project_spec_part_10_acceptance_criteria.md`

The prompts folder contains bounded handoffs for implementation, decisions, assets, achievements, weighted logic, catalog alignment, and the reusable scripted system.

The research folder records the historical and institutional sources that shaped the design. Research is used as design support. It does not make the event a historical simulation of any one real project.

The quality folder records source coverage, catalog conflicts, role-based review passes, probability scenarios, and the final planning audit.

## Design limits

Event 55 uses an ordinary decision category with a static category picture and a compact status header. It does not require a dedicated scripted GUI. The category must remain readable at ordinary resolutions and should show no more than six primary actions in one state.

The event uses one persistent public mechanic value. Project progress belongs to the normal mission progress display and does not become a second persistent custom currency.

Fixed links across straits may appear only where a predeclared crossing has engine and map evidence. An unavailable crossing must be excluded before the player sees it. A decorative modifier must never be presented as a functioning land connection.

The design stops at a complete national and multinational project system. Focus trees, new countries, portraits, 3D models, animated sprites, and super-events would add maintenance without improving this event's central play loop.

## Changelog

### 2026-10-10 spec audit

- The project lifecycle keeps its eight internal stages but shows the player four phases (Charter, Construction, Commissioning, Operation); a domestic project passes through Charter once authorized. Eight visible stages were too much management for a Minor Repeatable event.
- Milestone incidents are capped at two per project instead of up to five, and disasters or war damage are handled by repair rules instead of counting as incidents, to cut popup load on long projects.
- Completed projects show four statuses (Operational, Strained, Disrupted, Severed) with one cause each; Dormant and Under repair stay internal because they duplicate Severed and the repair mission.
- Famine and Migration integration now names concrete effects instead of a menu of possibilities: an Operational route is the proven relief corridor that Famine's blockade test looks for, lowers transport pressure in connected states, lets Import Food pay trains instead of convoys, and makes Evacuate Civilians treat the route as safe. This makes a relief railway a real answer to hunger.
- Subagent instructions use the Claude-first wording.

## Tooling as of 19 December 2026

- Pictures and icons come from the hoi4-imagegen MCP, which plans, generates, processes, validates, previews, reviews and installs each asset by family: event picture, news picture, decision icons, idea icons, achievement icons.
- Events and the ordinary decision surface are checked with HOI4 Agent Tools event and GUI renders plus script validation on every changed script file.
- Scenario and mechanic tests replace manual playtests for the acceptance items in `specs/055_the_great_infrastructure_project_spec_part_10_acceptance_criteria.md`, and the weighted scenarios in `quality/055_the_great_infrastructure_project_probability_scenario_matrix.md` are run through the HOI4 probability analyzer, covering firing and targeting, evolution transitions, AI choices, Chaos and cluster registration, and cleanup.
- The spec has no custom units, so the 3D pipeline and unit counters are not used.
