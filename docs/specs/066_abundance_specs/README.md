# Event 066 Abundance Specification Pack

## Authority and disposition

The user-brief coverage matrix records reported user requirements; the decision log records planner choices.
Provider architecture, deduplication, pending-choice handling, Chaos, and achievements require acceptance independently of that coverage label.
Acceptance remains `unresolved` where the original user brief or attributable parent decision cannot be recovered; preserve those claims for review under [AGENTS.md](../../../AGENTS.md#specs-and-plans).
The [design record](quality/066_abundance_design_decision_log.md) and numbered specifications are the design map; [current event guidance](../../../.claude/skills/chaos-redux-events/SKILL.md) and [subagent routing](../../../.claude/skills/chaos-redux-subagents/SKILL.md) own implementation workflow.
Original source-reading, repository-baseline, tooling-failure, and manual-review reports are historical planning evidence, not current source verification, service-health findings, or completed independent audits.
The parent’s 2026-10-07 allocation sets Sudden Abundance to cluster ID `15` after workbook/runtime occupancy verification; see the [shared identifier registry](../shared_identifier_registry.md).
The user authorized unused identifier assignments; this numeric allocation does not approve the broader design.


## Catalog identity

- Event ID: `66`
- Event name: Abundance
- Event type: Minor Repeatable
- Minimum Chaos level: `1`
- Cluster: Sudden Abundance
- Logical cluster slots: Low, Medium, High
- Specification folder: `docs/specs/066_abundance_specs/`

## Design summary

Every valid country receives four independently generated choices.
Each choice names one value at baseline, while later evolutions can combine two or three values.
The selected value or bundle becomes absurdly abundant through the owning system's safe abundance operation.
Helpful, harmful, strange, rare, country-specific, DLC-specific, and Chaos Redux values remain eligible when they are valid for that country.

The event core does not maintain a favored resource list.
It consumes an extensible provider registry in which each system publishes the semantic values it owns, the conditions under which each value is valid, how it is displayed, how excess is applied, and how AI evaluates it.
This is the practical meaning of full dynamic coverage in HOI4, whose script environment cannot be treated as a reflective database of every raw variable.

## Reading order

1. `specs/066_abundance_spec_part_1_core.md`
2. `specs/066_abundance_spec_part_2_dynamic_value_space.md`
3. `specs/066_abundance_spec_part_3_choice_generation.md`
4. `specs/066_abundance_spec_part_4_abundance_application.md`
5. `specs/066_abundance_spec_part_5_evolutions_and_cluster.md`
6. `specs/066_abundance_spec_part_6_global_flow_ai_multiplayer.md`
7. `specs/066_abundance_spec_part_7_presentation_logs_connections.md`
8. `specs/066_abundance_spec_part_8_achievements_assets.md`
9. `specs/066_abundance_spec_part_9_acceptance_criteria.md`

The `research/` folder contains provider coverage, catalog, and probability matrices.
The `prompts/` folder contains implementation handoffs.
The `quality/` folder records design decisions, source reading, tooling limits, and specialist-role review.

## Source conflict resolved by this pack

The supplied event catalog export still lists Event 66 as `CIC`, with a random-major international-market grant and no cluster assignment.
The user's Event 66 brief supersedes that old planning row.
The authoritative workbook was not supplied, so this pack records the required workbook changes without editing the export-only CSV files.

## Core non-negotiables

- Four choices are generated independently for each country.
- Candidate generation never scores whether a value helps the country.
- AI utility affects the AI's choice after generation, not the contents of its four cards.
- Every selected value is applied through its owner callback.
- Raw hidden implementation variables are not candidates unless their owner exposes a spoiler-safe semantic value.
- Pair and triple cards contain independently drawn values, with no authored packages or thematic combinations.
- Rolls are stored before display and cannot change through reopening, save loading, or tooltip refresh.
- Cluster duplicate slots coalesce into one Event 66 wave per cluster firing.
- The event creates one global pacing and history transaction per firing, not one transaction per recipient country.
- Event 66 uses the standard event interface with four dynamic option shells.

## Status

This package is a source specification and implementation handoff.
It does not claim that Event 66 has been implemented, tested in HOI4, added to the authoritative workbook, or validated through the HOI4 MCP tools.

## Changelog

### 2026-10-10 spec audit

- The famine provider now has two defined cards, Food Reserves and Hunger, with concrete owner operations that respect famine's one-stage-at-a-time rules. Food Security and Relief Access are not cards because they are derived values, and migration exposes no card because its values come from real cohorts. The earlier wording allowed abundance to jump a famine stage directly, which the current famine owner forbids.
- Subagent instructions use the Claude-first wording.

## Tooling as of 19 December 2026

- Pictures and icons come from the hoi4-imagegen MCP, which plans, generates, processes, validates, previews, reviews and installs each asset by family: event picture, news picture, decision icons, idea icons, achievement icons.
- Events and the ordinary decision surface are checked with HOI4 Agent Tools event and GUI renders plus script validation on every changed script file.
- Scenario and mechanic tests replace manual playtests for the acceptance items in `specs/066_abundance_spec_part_9_acceptance_criteria.md`, and the weighted scenarios in `research/066_abundance_probability_scenario_matrix.md` are run through the HOI4 probability analyzer, covering firing and targeting, evolution transitions, AI choices, Chaos and cluster registration, and cleanup.
- The spec has no custom units, so the 3D pipeline and unit counters are not used.
- The line in `quality/066_abundance_specialist_review_matrix.md` that records a render, tool or test as unavailable, pending or placeholder is superseded by this section.
