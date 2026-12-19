# Event 132 Secret Society Influence: specification package

Start with the [reading guide](132_secret_society_influence_reading_guide.md), which lists the reading order and the authority of each file.
Event 132 is the canonical identity of this concept, and its former catalog ID was 150.

The design, numerical tuning, achievements, presentation text and asset inventory in this folder are authored proposals.
Their existence does not establish user acceptance, implementation, runtime registration, localisation, art or validation.
The catalog status remains Unavailable until the parent completes the registry and workbook migration and an implementation is accepted.

| File | Use |
| --- | --- |
| [Reading guide](132_secret_society_influence_reading_guide.md) | Entry document, reading order and identity notes |
| [Spec part 1: core](132_secret_society_influence_spec_part_1_core.md) | Opening country, public values and domestic outcomes |
| [Spec part 2: investigation and bargains](132_secret_society_influence_spec_part_2_investigation_and_bargains.md) | Investigations, response map, contracts, incidents and cleanup |
| [Spec part 3: evolutions and foreign chapters](132_secret_society_influence_spec_part_3_evolutions_and_foreign_chapters.md) | Rival Lodges, Across the Borders and residual contacts |
| [Spec part 4: Hidden Cabinet and civil war](132_secret_society_influence_spec_part_4_hidden_cabinet_and_civil_war.md) | Prepared takeover, dependent government, claimant package and focus tree |
| [Spec part 5: AI, Chaos and balance](132_secret_society_influence_spec_part_5_ai_chaos_and_balance.md) | Actor priorities, Chaos accounting and validation situations |
| [Spec part 6: presentation and text](132_secret_society_influence_spec_part_6_presentation_and_text.md) | Native presentation, reports, text direction and surfaces |
| [Implementation maps](132_secret_society_influence_implementation_maps.md) | Specialist ownership and bounded MCP or source checks |
| [Coding prompt](132_secret_society_influence_coding_prompt.md) | Full implementation handoff |
| [Decision and mission prompt](132_secret_society_influence_decision_mission_prompt.md) | Native decision and mission implementation |
| [Asset prompt](132_secret_society_influence_asset_prompt.md) | Asset inventory, families, sizes and wiring evidence |
| [Achievement prompt](132_secret_society_influence_achievement_prompt.md) | Six achievement predicates, receipts and icon states |
| [Goal prompt](132_secret_society_influence_goal_prompt.md) | Compact orientation within the 3,500 to 4,000 character budget |

Implementation plans, the imported planning-pass research record and the import review live under [docs/plans/132_secret_society_influence_plans/](../../plans/132_secret_society_influence_plans/).

## Tooling as of 19 December 2026

- Pictures and icons are produced by the hoi4-imagegen MCP (hoi4.image_* tools) for the six report scene families, two news scene families, idea, decision, mission and category icons, the category picture, the claimant focus icons and the six achievement triplets.
- A portrait is requested only for an actual missing consumer, through the portrait route.
- Events and the native decision presentation are checked with HOI4 Agent Tools event renders and hoi4.script_validate, because the spec has no scripted GUI.
- Scenario and mechanic tests replace manual playtests for the named validation situations in 132_secret_society_influence_spec_part_5_ai_chaos_and_balance.md and the scenarios in 132_secret_society_influence_implementation_maps.md.
- The spec adds no units, so it needs no 3D pipeline work.
