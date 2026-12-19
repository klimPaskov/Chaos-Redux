# Event 044 Yakub Returns specification package

## Package identity

- Event ID: `44`
- Repository file prefix: `044`
- Event name: Yakub Returns
- Event slug: `yakub_returns`
- Intended extraction folder: `docs/specs/044_yakub_returns_specs/`
- Package filename: `044_yakub_returns_specs.zip`
- Normal event type: Minor Fire-Once
- Minimum Chaos level: 2
- Cluster: None
- Reserved manual scenario ID: `SCN-023` / raw `23`
- Proposed manual scenario name: Yakubite Uprising

The event replaces the old Event 44 Space Race concept. The source catalog export still contains the old row and must remain untouched because the CSV files are export-only snapshots. Implementation should update the authoritative workbook and regenerate the CSV exports.

## Source specification files

1. `specs/044_yakub_returns_spec_part_1_core_crisis.md`
2. `specs/044_yakub_returns_spec_part_2_new_nation.md`
3. `specs/044_yakub_returns_spec_part_3_diaspora_international.md`
4. `specs/044_yakub_returns_spec_part_4_supremacist_route_world_end_succession.md`
5. `specs/044_yakub_returns_spec_part_5_scenario_connections_balance.md`
6. `specs/044_yakub_returns_spec_part_6_presentation_assets_writing.md`

## Supporting design files

- `research/044_yakub_returns_research_notes.md`
- `diagrams/044_yakub_returns_outcome_map.md`
- `diagrams/044_yakub_returns_focus_architecture.md`
- `matrices/044_yakub_returns_country_package_matrix.md`
- `matrices/044_yakub_returns_ai_strategy_matrix.md`
- `matrices/044_yakub_returns_probability_scenarios.md`
- `matrices/044_yakub_returns_chaos_impact_map.md`
- `quality/044_yakub_returns_acceptance_criteria.md`
- `quality/044_yakub_returns_planning_review.md`
- `quality/044_yakub_returns_source_processing_record.md`
- `quality/044_yakub_returns_package_manifest.md`

## Prompt handoffs

- `prompts/044_yakub_returns_asset_prompt.md`
- `prompts/044_yakub_returns_super_event_prompt.md`
- `prompts/044_yakub_returns_achievement_prompt.md`
- `prompts/044_yakub_returns_decision_mission_prompt.md`
- `prompts/044_yakub_returns_focus_tree_prompt.md`
- `prompts/044_yakub_returns_country_package_prompt.md`
- `prompts/044_yakub_returns_scenario_prompt.md`
- `prompts/044_yakub_returns_coding_prompt.md`
- `prompts/044_yakub_returns_goal_prompt.md`

## Package design decisions

The crisis exposes one persistent public value, `Yakubite Influence`. Hidden state scores, chapter strength, institutional reach, faction strength, intelligence penetration, grievance pressure, and regional suitability may remain numerous. They feed the public value and qualitative state statuses.

The American crisis uses an ordinary decision category with a clear meter, state highlights, a static category picture, and phase-based decisions. A separate scripted GUI would add complexity without improving the main choices.

A formed Yakubite state is a human country. It may be registered as a special Chaos country for shared event-routing purposes. It must stay outside `is_actual_nonhuman_country` and must continue using normal civilian, famine, migration, occupation, population, and diplomatic systems.

The design creates no race-percentage simulation, racial unit bonus, biological racial modifier, protected-class target selector, or race-specific death mechanic. Yakub's claims remain movement doctrine. Objective narration never treats them as scientific truth.

The event uses normal land units, equipment, ships, and aircraft. No custom 3D model or custom unit family is required.

The design keeps the event outside the cluster system. Its domestic, separatist, international, and terminal stages already provide sufficient escalation.

## Planning status

This package is a source design handoff.
It does not claim repository implementation, MCP evidence, asset production, spreadsheet updates, or live-game testing.
The source-processing and planning-review files retain package-generation evidence, not current tooling health or a record of attributable acceptance for every expanded requirement.
Acceptance claims lacking an explicit original user or parent decision remain unresolved.
The user-authorized 2026-10-07 central allocation reserves `SCN-023` / raw `23` for Yakubite Uprising, superseding the original `SCN-015` proposal.
The [shared identifier registry](../shared_identifier_registry.md) records this identity reservation; it does not approve scenario content or register gameplay.
Historical processing and planning-review records retain their original proposal as evidence.

## Tooling as of 19 December 2026

- Pictures and icons come from the hoi4-imagegen MCP, which plans, generates, processes, validates, previews, reviews and installs each asset by family: event picture, news picture, super-event picture, decision icons, idea icons, achievement icons, portraits, flags, focus icons.
- Character portraits follow the portrait route (`hoi4.image_portrait` for fictional subjects, the sourced-placeholder route for grounded subjects), and each flag follows `hoi4.image_flag`.
- Events and the ordinary decision surface are checked with HOI4 Agent Tools event and GUI renders plus script validation on every changed script file.
- Scenario and mechanic tests replace manual playtests for the acceptance items in `quality/044_yakub_returns_acceptance_criteria.md`, and the weighted scenarios in `matrices/044_yakub_returns_probability_scenarios.md` are run through the HOI4 probability analyzer, covering firing and targeting, evolution transitions, AI choices, Chaos and cluster registration, and cleanup.
- The spec has no custom units, so the 3D pipeline and unit counters are not used.
