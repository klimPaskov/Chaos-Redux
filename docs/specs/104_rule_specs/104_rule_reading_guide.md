# Event 104 Rule: full specification package

Rule changes an actual campaign game-rule option globally and persistently during play.
This package expands the user's Event 104 brief into a six-part design with complete evolution, selection, campaign interaction, achievement, presentation, and implementation contracts.
The event remains Minor Repeatable, Chaos level 1, with Randomizations membership at Medium role.

The original planning session did not certify a native runtime writer or installed rule inventory.
The native mutation requirement and pool breadth remain indispensable capability questions for implementation.
Unavailable optional checks limit evidence and do not require waiting for user-owned game testing.
The package does not substitute a country permission effect or a parallel policy system for the requested native rule change.

## Installation and first reading

The package was imported into `docs/specs/104_rule_specs/` on 10 October 2026.
Import and documentation review preserve the submitted design without authorizing its embedded implementation commands or establishing design acceptance from folder placement.
The package's reported earlier brief and review decisions retain their original provenance in the authority and closure documents.
The user's 10 October 2026 choice of uploaded IDs accepts 104 Rule and companion 105 Random Idea as planning identities.
The user explicitly authorized adopting the uploaded IDs and migrating the catalog on 24 October 2026. Rule is catalog identity 104; its former catalog row 107 was released to Lootboxes, and former Random Idea row 110 moved with Random Idea to 105. See the [shared identifier registry](../shared_identifier_registry.md#imported-event-identity-proposals) for the current map. This authorizes identity and catalog migration only; it does not approve additional gameplay design or make the event available in runtime.
Current catalog observations and implementation facts are recorded in [parent import evidence](../../plans/104_rule_plans/104_import_evidence_2026-10-10.json).
The current documentation handoff is [the import review](../../plans/104_rule_plans/subagent_handoffs/104_import_review_2026-10-10.md).
New implementation plans and unresolved evidence belong under `docs/plans/104_rule_plans/`.

Read the core specification first, followed by the rule pool and evolutions.
Read the feasibility report before beginning implementation.

| File | Purpose |
| --- | --- |
| `104_rule_spec_part_1_core.md` | Campaign experience, native-rule identity, baseline firing, persistence, repeatability, and completion standard. |
| `104_rule_spec_part_2_rule_pool_and_selection.md` | Admission tests, twelve candidate families, evidenced native option names, protected settings, rule-first selection, compatibility, and failure behaviour. |
| `104_rule_spec_part_3_evolutions_and_chaos.md` | Four evolution lifecycles, exact count formulas, IV mix, independent toggles, dynamic timing, and bounded Chaos novelty. |
| `104_rule_spec_part_4_campaign_interactions.md` | Diplomacy, partitions, warlords, Random Idea, pending objectives, save/load, executor loss, and same-day requests. |
| `104_rule_spec_part_5_achievements.md` | Three difficult adaptation achievements with exact conditions, deadlines, provenance, tracking, and art direction. |
| `104_rule_spec_part_6_presentation_and_assets.md` | Report and history requirements, direction-only writing, ten runtime texture targets, canonical references, and visual acceptance. |

## Implementation and production prompts

| File | Purpose |
| --- | --- |
| `104_rule_coding_prompt.md` | Complete implementation brief with native proof as the first blocking gate. |
| `104_rule_asset_prompt.md` | Production handoff for the report and achievement art, exact paths, owners, provenance, and validation. |
| `104_rule_achievement_prompt.md` | Shared achievement implementation and evidence requirements. |
| `104_rule_goal_prompt.md` | Goal text within the planning skill's 4000-character maximum. |

## Evidence, integration, and review

| File | Purpose |
| --- | --- |
| `104_rule_native_feasibility.md` | Pinned repository research, native writer uncertainty, exact source evidence, scoped negative findings, and blocking proof sequence. |
| `104_rule_implementation_handoff.md` | File ownership, proposed state, pre-fire mutation, immutable receipts, shared accounting, migration, and registration. |
| `104_rule_validation_matrix.md` | Named native, selection, evolution, lifecycle, campaign, achievement, presentation, and probability scenarios. |
| `104_rule_subagent_and_mcp_usage_map.md` | Actual agent work and explicit future implementation roles and MCP evidence routes. |
| `104_rule_source_and_authority.md` | Full source coverage, current authority, recovered clipping, and catalog/version conflicts. |
| `104_rule_source_read_ledger.json` | Portable per-copy source identities and exact full-read ranges for all 132 supplied text copies. |
| `104_rule_improvement_loop_closure.md` | Independent architecture, near-completion design, and documentation review findings with parent dispositions. |

## Key design decisions

The baseline changes one fresh rule.
Evolution I sometimes changes a second rule.
Evolution II admits previously touched rules when another valid non-default destination exists.
Evolution III scales to a requested two through five rules with current Chaos.
Evolution IV requests a larger mixed batch, reaching seven or eight when Chaos and the revisable footprint support it.
Actual batches shorten when the available compatible pool is smaller.

Every destination differs from both default and current.
A binary rule at its sole non-default option is exhausted even after revisions unlock.
The later stages therefore require genuine multi-option native rules, and the base-game acceptance targets explicitly test that breadth.

No-op candidates do not count as changes.
Clean zero-success requests do not consume a successful occurrence.
An ambiguous native write stops further Rule mutations and retains a durable incident record until verified reconciliation.
Every successful report uses immutable old/new results, preserving its meaning even if another firing occurs before the player reads it.

The original planning record reports all 132 supplied text-file copies read across its parent and three agents before substantive research and specification writing.
Repeated archive copies were read separately.
Clipped read attempts were recovered in full before being credited.
Installed engine documents, runtime validation, generated assets, and a certified implementation are not claimed.

## Tooling as of 19 December 2026

- The report picture ART104-01 and the three achievement triplets ART104-02 to ART104-10 are produced with the hoi4-imagegen MCP (hoi4.image_* tools).
- Events, effects and the native rule writer are checked with HOI4 Agent Tools event renders and hoi4.script_validate, and the spec has no scripted GUI.
- Scenario and mechanic tests replace manual playtests for the N, S, E, L, C and V groups in `104_rule_validation_matrix.md`, starting with the native proof cases N01 to N03.
- The unavailable-route statements in `104_rule_native_feasibility.md` line 6 and the fallback wording in `104_rule_validation_matrix.md` lines 160 and 181 are superseded by this section.
- The spec adds no units, so it needs no 3D pipeline work.
