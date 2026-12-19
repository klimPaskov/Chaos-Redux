# Event 078: Border Conflict

Start with [the core specification](078_border_conflict_spec_part_1_core.md).
This package holds the proposed source design for worldwide native border-conflict waves, evolving frontiers, territorial stakes, and achievements.
Its design statements are requirements and capability gates, not evidence of current implementation or acceptance of every author-added choice.

| Part | Source design |
| --- | --- |
| 1 | [Core experience and lifecycle](078_border_conflict_spec_part_1_core.md) |
| 2 | [Frontiers and chains](mechanics/078_border_conflict_spec_part_2_frontiers_and_chains.md) |
| 3 | [Evolutions, tuning and Chaos](mechanics/078_border_conflict_spec_part_3_evolutions_tuning_and_chaos.md) |
| 4 | [Worked campaigns](mechanics/078_border_conflict_spec_part_4_worked_campaigns.md) |
| 5 | [Player, AI and writing direction](presentation/078_border_conflict_spec_part_5_player_ai_and_writing.md) |
| 6 | [Achievement design](achievements/078_border_conflict_spec_part_6_achievement_design.md) |
| 7 | [Asset brief](presentation/078_border_conflict_spec_part_7_asset_brief.md) |

[Planning entrypoint](../../plans/078_border_conflict_plans/README.md) contains coding, goal, asset, achievement and decision prompts, integration contracts, research receipts, probability scenarios and acceptance cases.
Keep actual implementation plans and specialist reports under that event's plans directory.
Apply current [event](../../../.claude/skills/chaos-redux-events/SKILL.md), [planning](../../../.claude/skills/chaos-redux-event-planning/SKILL.md) and [subagent](../../../.claude/skills/chaos-redux-subagents/SKILL.md) guidance before using those instructions.
The parent owns final integration and evidence review; the user owns live-game validation.

## Changelog

### 2026-10-10 spec audit

- A settled border-war capture now requests the same bounded war-flight pressure and food assessment as a hostile wartime capture, through a migration-owned border-war entry. The shared capture adapter requires a normal war, so without this a border state could change hands with no civilian consequence.
- The outbreak and broad-spread Chaos grants fall from 5 to 2 and 3, and the per-wave ceiling from 15 to 10. A repeatable wave of limited fights with no normal war should not outweigh a major war declaration on its opening alone; the five-capture chain keeps its 5 because it is a real conquest.

## Tooling as of 19 December 2026

- Pictures and icons come from the hoi4-imagegen MCP, which plans, generates, processes, validates, previews, reviews and installs each asset by family: event picture, news picture, achievement icons.
- Events and the ordinary decision surface are checked with HOI4 Agent Tools event and GUI renders plus script validation on every changed script file.
- Scenario and mechanic tests replace manual playtests for the acceptance items recorded in the spec parts, covering firing and targeting, evolution transitions, AI choices, Chaos and cluster registration, and cleanup.
- The spec has no custom units, so the 3D pipeline and unit counters are not used.
