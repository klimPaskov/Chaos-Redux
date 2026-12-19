# Event 123 Equipment Choice specifications

This package expands the complete Equipment Choice draft into a six-part gameplay specification, separate implementation prompts, source evidence, concrete validation cases, and specialist/tool handoffs.
The design preserves the universal independent shipment choice and both requested evolutions.
All named actions and narrative labels are working directions for later localisation.

This folder is the complete active package for Event 123.
The historical evidence records are in `docs/plans/123_equipment_choice_plans/imported_review/`, and the import review is in `docs/plans/123_equipment_choice_plans/subagent_handoffs/import_review_2026-10-24.md`.

Working implementation plans, audits, and subagent handoffs belong separately under `docs/plans/123_equipment_choice_plans/`.
The reviewed findings have been promoted into this final design and summarized in the acceptance record.

## Reading order

| File | Content |
| --- | --- |
| [Part 1](123_equipment_choice_spec_part_1_core.md) | Universal national opportunity, five conventional groups, selection flow, delivery formats, and campaign purpose |
| [Part 2](123_equipment_choice_spec_part_2_manifests_and_value.md) | Recipient-aware quantities, equipment value, complete manifests, DLC handling, and delivery integrity |
| [Part 3](123_equipment_choice_spec_part_3_evolutions_and_consequences.md) | Both evolutions, six existing unusual families, temporary handling consequences, and finite Chaos impact |
| [Part 4](123_equipment_choice_spec_part_4_ai_and_lifecycle.md) | Useful AI priorities, repeatable national receipts, overlap, country lifecycle, and both clusters |
| [Part 5](123_equipment_choice_spec_part_5_presentation_and_assets.md) | Ordinary category presentation, direction-only writing briefs, and complete visual requirements |
| [Part 6](123_equipment_choice_spec_part_6_achievements.md) | Three difficult achievements, exact proof requirements, expiry, and disqualification |
| [Implementation handoff](123_equipment_choice_implementation_handoff.md) | File and API ownership, transaction contracts, Subagent Usage Map, MCP Usage Map, and catalog workflow |
| [Source evidence](../../plans/123_equipment_choice_plans/imported_review/123_equipment_choice_source_evidence.md) | Complete supplied-source gate, current repository findings, real workbook collision, source conflicts, and limits |
| [Acceptance and validation](123_equipment_choice_acceptance_and_validation.md) | Confirmed planning arithmetic, disposed review findings, and 32 future implementation cases |

## Standalone prompts

- [Coding prompt](123_equipment_choice_coding_prompt.md)
- [Decision and confirmation prompt](123_equipment_choice_decision_prompt.md)
- [Asset production prompt](123_equipment_choice_asset_prompt.md)
- [Achievement prompt](123_equipment_choice_achievement_prompt.md)
- [Goal prompt](123_equipment_choice_goal_prompt.md)

The goal prompt stays below the required 4,000-character limit.
The other prompts preserve full task detail and point back to the complete specification.

## Evidence records

[Source-reading ledger](../../plans/123_equipment_choice_plans/imported_review/123_equipment_choice_source_reading_ledger.json) records all 152 distinct supplied text contents, reading coverage, reader ownership, verified hashes, and duplicate paths.
[Calculation evidence](../../plans/123_equipment_choice_plans/imported_review/123_equipment_choice_calculation_evidence.json) records complete declared score and probability pools, value examples, rounding, durations, timing inputs, and bounded material consequences.
The calculation record separates the original review snapshot from final parent clarifications.

## What is established

The full supplied source set was read before planning, with every truncated initial read replaced by complete bounded reads.
Current repository evidence is pinned to commit `41bc4e5045a7b5c131be69dda2f08079d478634c`.
The actual catalog workbook was obtained and its relevant cells inspected, with no workbook changes.
Event 123 is the catalog identity, and former catalog ID 135 is retained as provenance.

At the pinned revision the workbook still held The Partition at 123 and Equipment choice at 135.
The shared identifier registry now records the accepted migration: Equipment choice at 123 (former catalog 135), The Partition at 113 (former catalog 123), and Wrestling Tournament at 108 (former catalog 113).
Workbook rows must be confirmed against that registry before runtime or catalog mutation.
Other concrete implementation gates are useful choices for special military economies, lawful non-owner unusual stock, finished variant costs and producer rules, exact timed modifiers, and truthful battlefield queries for achievements.
They are documented with owners and acceptance cases.

Design status: the gameplay mechanics, classification, cluster memberships, cluster 18 cooldown, and the worldwide per-firing distribution are unresolved planning proposals until the parent accepts them.
Catalog identity 123 is accepted by parent decision, and the registry states that identity adoption does not approve the proposed mechanics.
The worldwide distribution also requires explicit user permission under AGENTS section 1, rule 8, before implementation.
The import review lists these and the other open items.

Design status: the gameplay mechanics, classification, cluster memberships, cluster 18 cooldown, and the worldwide per-firing distribution are unresolved planning proposals until the parent accepts them.
Catalog identity 123 is accepted by parent decision, and the registry states that identity adoption does not approve the proposed mechanics.
The worldwide distribution also requires explicit user permission under AGENTS section 1, rule 8, before implementation.
The import review lists these and the other open items.

This is a complete planning package.
It does not claim gameplay implementation, generated assets, final localisation, catalog mutation, MCP success, or live engine validation.
All requested core content and both evolutions remain present.
The package avoids silent substitutions and records its technical limits explicitly.

## Tooling as of 19 December 2026

- Pictures and icons are produced by the hoi4-imagegen MCP (hoi4.image_* tools) for these families: event picture (EC-ART-01 to EC-ART-03), category picture, decision icon (EC-ICON-01 to EC-ICON-10), idea icon (EC-IDEA-01 to EC-IDEA-03) and achievement icon (EC-ACH-01 to EC-ACH-03).
- The spec has no scripted GUI, so the category decisions and reports are checked with HOI4 Agent Tools event renders and hoi4.script_validate.
- Scenario and mechanic tests replace manual playtests for cases EC-A01 onward in 123_equipment_choice_acceptance_and_validation.md.
- The spec needs no 3D pipeline work because Part 5 certifies no unit models and adds none.
