# Event 049 Doomsday Specification Package

## Authority and current workflow

The [source brief](research/049_doomsday_source_brief.md) records originating Doomsday constraints. Later elaborations need their own explicit acceptance basis.
Use current [planning](../../../.agents/skills/chaos-redux-event-planning/SKILL.md), [events](../../../.agents/skills/chaos-redux-events/SKILL.md), [assets](../../../.agents/skills/chaos-redux-event-assets/SKILL.md), and [routing](../../../.agents/skills/chaos-redux-subagents/SKILL.md) guidance.
Unattributed design remains `unresolved`; rediscover current tools and source state before a separately authorized implementation task.

## Purpose

This package defines the complete planning handoff for Event 049, **Doomsday**, which replaces the unreworked catalog concept **Mass Panic**.

The event is a Major global crisis at Chaos level 4. It creates a dynamic predicted end date, a global belief crisis, country response systems, peace pressure, institutional withdrawal, two evolutions, a shared emergency focus branch for captured governments, a failed-date aftermath, and the public world-end route **The Final Vigil**.

The design keeps the player-facing mechanic within the accepted value budget. The player tracks only **Doomsday Conviction** and **Time Until the End**. Country belief, movement composition, organization, suppression backlash, institutional resilience, peace pressure, and terminal readiness remain hidden or appear as short qualitative statuses.

## Repository location

The package lives at `docs/specs/049_doomsday_specs/`.
The normalized originating brief is [research/049_doomsday_source_brief.md](research/049_doomsday_source_brief.md); its recorded brief constraints do not automatically approve later elaborations.

## Package map

### Specification files

- `specs/049_doomsday_spec_part_1_core.md`
- `specs/049_doomsday_spec_part_2_simulation.md`
- `specs/049_doomsday_spec_part_3_societies_and_responses.md`
- `specs/049_doomsday_spec_part_4_decisions_and_missions.md`
- `specs/049_doomsday_spec_part_5_war_economy_and_institutions.md`
- `specs/049_doomsday_spec_part_6_evolutions.md`
- `specs/049_doomsday_spec_part_7_focus_content.md`
- `specs/049_doomsday_spec_part_8_final_vigil.md`
- `specs/049_doomsday_spec_part_9_last_day_and_aftermath.md`
- `specs/049_doomsday_spec_part_10_integrations_ai_and_balance.md`
- `specs/049_doomsday_spec_part_11_presentation_and_assets.md`
- `specs/049_doomsday_spec_part_12_achievements_and_acceptance.md`

### Prompts

- `prompts/049_doomsday_asset_prompt.md`
- `prompts/049_doomsday_super_event_prompt.md`
- `prompts/049_doomsday_achievement_prompt.md`
- `prompts/049_doomsday_decision_mission_prompt.md`
- `prompts/049_doomsday_focus_tree_prompt.md`
- `prompts/049_doomsday_coding_prompt.md`
- `prompts/049_doomsday_goal_prompt.md`

### Diagrams and matrices

- `diagrams/049_doomsday_route_map.md`
- `diagrams/049_doomsday_decision_phase_map.md`
- `diagrams/049_doomsday_terminal_path_map.md`
- `quality/049_doomsday_probability_scenarios.md`
- `quality/049_doomsday_acceptance_matrix.md`
- `quality/049_doomsday_catalog_alignment.md`

### Research and review records

- `research/049_doomsday_source_brief.md`
- `research/049_doomsday_research_notes.md`
- `research/049_doomsday_bibliography.md`
- `quality/049_doomsday_source_reading_record.md`
- `quality/049_doomsday_manual_improvement_review.md`
- `quality/049_doomsday_subagent_blocker.md`
- `quality/049_doomsday_package_manifest.md`

## Design boundaries

Doomsday administrations remain transformations of existing human countries. Their political identity uses event state, institutional leaders or councils where needed, national spirits, scripted localisation, a shared emergency focus branch, decisions, and Final Assembly membership.

Player interaction uses phased decisions, a compact status header, and a strong category picture. The asset scope is limited to the listed two-dimensional gameplay and presentation families.

The terminal route is public and event-owned. It follows the shared world-end contract, has its own Event Details row and persistent toggle, requires 1000 or more Chaos, and remains separate from the ordinary arrival of the predicted date.

## Original planning status

The design package is complete as a planning handoff. Every supplied project Markdown, TOML, catalog CSV, and extracted subagent definition was read in full.

The required `chaosx_improvement_loop_planner` subagent could not be spawned in this ChatGPT environment because no subagent execution tool was available. The package includes a manual depth and anti-bloat review without treating it as equivalent to the mandated project subagent pass. The implementation runtime should run that subagent before treating the event goal as near complete.

## Tooling as of 19 December 2026

- Pictures and icons come from the hoi4-imagegen MCP, which plans, generates, processes, validates, previews, reviews and installs each asset by family: event picture, news picture, super-event picture, decision icons, idea icons, achievement icons, portraits, focus icons.
- Character portraits follow the portrait route (`hoi4.image_portrait` for fictional subjects, the sourced-placeholder route for grounded subjects).
- Events and the ordinary decision surface are checked with HOI4 Agent Tools event and GUI renders plus script validation on every changed script file.
- Scenario and mechanic tests replace manual playtests for the acceptance items in `quality/049_doomsday_acceptance_matrix.md`, and the weighted scenarios in `quality/049_doomsday_probability_scenarios.md` are run through the HOI4 probability analyzer, covering firing and targeting, evolution transitions, AI choices, Chaos and cluster registration, and cleanup.
- The spec has no custom units, so the 3D pipeline and unit counters are not used.
