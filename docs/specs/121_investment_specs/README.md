# Investment planning package

This package expands the supplied Investment brief into a complete proposed design for Chaos Redux. It covers the ordinary event, all four industrial sectors, Megaproject Fever at Chaos 200+, Impossible Industry at Chaos 600+, their decisions, incidents, consequences, AI, presentation, achievements and implementation contracts.

The 2026-10-24 user decision accepts the uploaded identities Event 121 Investment and Event 122 Gandhi, and authorizes the catalog migration. For Investment, that catalog identity migration is implemented in the registry and workbook; the catalog status remains Unavailable and no runtime event root is implemented. It does not accept gameplay mechanics or classification. The package proposes **Minor Repeatable**, minimum Chaos **1**, **Positive Economy**, severity **Low**. The imported pre-migration snapshot listed The Pact at 121 and Investment at 132 as **Unavailable**; the current registry records Investment at 121 and preserves The Pact as a displaced concept. “To Be Reworked” describes the historical brief, not catalog status.

The pre-migration workbook evidence assigned **121 to The Pact** and **132 to Investment**, both **Unavailable**. The user authorized adopting Investment 121 and migrating the catalog while preserving displaced concepts; the current registry records that migration as complete. The Pact is preserved as a displaced concept without an invented replacement ID. The current Investment catalog status remains **Unavailable**, and runtime implementation remains separate. Other design proposals remain unresolved.

Terms such as “accepted design” in this imported package reflect historical author wording and source claims. They do not establish current acceptance of Investment's mechanics, values, or classifications. The explicit 2026-10-24 user decision covers the Event 121 identity and catalog migration only. The current registry confirms Investment at 121, catalog status Unavailable, runtime root absent, and The Pact preserved as a displaced concept.

## Reading order

All eight specifications are controlling documents. The shorter prompts are execution aids and do not replace any part.

| Part | File | Main decisions |
|---|---|---|
| 1 | [121_investment_spec_part_1_core.md](121_investment_spec_part_1_core.md) | Country eligibility, equal access for viable AI minors, one-charter loop, real funding and two public values |
| 2 | [121_investment_spec_part_2_sector_projects.md](121_investment_spec_part_2_sector_projects.md) | Civilian, military, naval and special projects, physical outputs, work envelopes and native-feature alternatives |
| 3 | [121_investment_spec_part_3_evolutions_and_consequences.md](121_investment_spec_part_3_evolutions_and_consequences.md) | Both evolutions, corruption, delay, overrun, failure, licensed anomalies and safe closure |
| 4 | [121_investment_spec_part_4_decisions_costs_and_lifecycle.md](121_investment_spec_part_4_decisions_costs_and_lifecycle.md) | Exact quotes, paid work, actions, missions, deadlines, salvage and terminal transactions |
| 5 | [121_investment_spec_part_5_presentation_and_achievements.md](121_investment_spec_part_5_presentation_and_achievements.md) | Compact interface, writing direction, 39 planned DDS outputs and five achievement conjunctions |
| 6 | [121_investment_spec_part_6_ai_and_validation.md](121_investment_spec_part_6_ai_and_validation.md) | Legality-first AI, raw choice scores, analytical probability checks and named acceptance scenarios |
| 7 | [121_investment_spec_part_7_integration_and_ownership.md](121_investment_spec_part_7_integration_and_ownership.md) | Transaction identity, capacity ownership, callbacks, capture, Event 35 handoff and catalog migration |
| 8 | [121_investment_spec_part_8_delivery_and_usage_maps.md](121_investment_spec_part_8_delivery_and_usage_maps.md) | Full implementation sequence, canonical role assignments, tool usage and evidence requirements |

## Execution prompts

| Prompt | Purpose |
|---|---|
| [121_investment_goal_prompt.md](121_investment_goal_prompt.md) | Compact overall assignment, within 4,000 characters |
| [121_investment_coding_prompt.md](121_investment_coding_prompt.md) | Complete implementation and iterative correction |
| [121_investment_decision_mission_prompt.md](121_investment_decision_mission_prompt.md) | Decision, cost, timer and lifecycle implementation and audit |
| [121_investment_asset_prompt.md](121_investment_asset_prompt.md) | Consumer-linked scene, icon and achievement asset production |
| [121_investment_achievement_prompt.md](121_investment_achievement_prompt.md) | Five receipt-driven achievements, wording and icon states |

## Evidence and review

- [121_investment_sources_and_review.md](121_investment_sources_and_review.md) records source authority, research, resolved review findings and validation limits.
- [121_investment_source_coverage.json](121_investment_source_coverage.json) preserves the full Project Source reading ledger, hashes, copies, byte ranges and actual reader attribution.
- [121_investment_repository_evidence.json](121_investment_repository_evidence.json) records pinned repository evidence and its targeted inspection scope.

The root assistant and three source readers collectively read all **152 distinct supplied text files**, covering **194 text occurrences**, **five archive occurrences** and **3,211,939 distinct text bytes**, before substantive design and repository work. Distinct versions were read separately. Exact duplicate copies were matched by SHA-256. Initially truncated source ranges were reread before the gate passed. The ledger reports team coverage and does not claim that one reader personally read every file.

Repository research is pinned to `hoops-mccann-dev/Chaos-Redux@41bc4e5045a7b5c131be69dda2f08079d478634c`. Those external files received the relevant inspections described in the evidence record. Full repository review is not claimed. Future implementation must follow current `AGENTS.md`, read owning skills and task-relevant references, and inspect current definitions/callers that it changes. Reuse evidence while inputs remain unchanged; re-read and recheck changed inputs.

## Installation and use

Extract the single `121_investment_specs` folder under `docs/specs/`. The resulting specification directory is `docs/specs/121_investment_specs/`. Store execution plans, assignments and implementation evidence under `docs/plans/121_investment_plans/`.

Some links intentionally point from that installed location to the repository's current `.claude/skills/` files. They resolve in the project checkout rather than inside this standalone archive. All package-internal links resolve within this folder.

This is a planning deliverable. It contains authored rules, source-grounded integration requirements and analytical checks. It does not contain implemented event scripts, finished art or final player-facing localisation. No HOI4 MCP service, installed-game validation, native interface render or live game ran in this session. Part 8 names the required future checks and finite fallbacks without making user live testing a completion gate.

## Tooling as of 19 December 2026

- Pictures and icons are produced with the hoi4-imagegen MCP (hoi4.image_* tools): five report event pictures (R01 to R05), two news pictures, the category icon and picture, nine decision icons, three mission icons, three idea icons and five achievement icons (the 39 planned DDS outputs in Part 5).
- Event renders and hoi4.script_validate check the charter, incident and consequence events and the decision categories, because Part 5 specifies summaries and site rows without a dedicated window.
- Scenario and mechanic tests replace manual playtests for the named scenarios (AI-, COST- and the other families) in 6.8 of 121_investment_spec_part_6_ai_and_validation.md.
- The design adds no units or models, so it needs no 3D pipeline work.
- The statements at line 15 of 121_investment_spec_part_5_presentation_and_achievements.md and line 120 of 121_investment_sources_and_review.md that no HOI4 MCP, GUI render or art production ran are superseded by this section.
