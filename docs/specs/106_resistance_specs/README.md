# 106 Resistance specification package

Event 106 Resistance is a Minor Repeatable event at Chaos level 1, in Domestic Unrest with Low severity. One firing raises current resistance in every valid occupied state under every country. It adds 25 percentage points at baseline, then 50, 75, or 100 through the user's three evolutions, always capped at 100%.

The user authorized adopting uploaded IDs and migrating the catalog on 24 October 2026. Event 106's former catalog row 111 is historical provenance; see the [shared identifier registry](../shared_identifier_registry.md#imported-event-identity-proposals) for the current identity map. Runtime remains Unavailable. The identity decision does not approve gameplay design or implementation.

This package contains the complete expanded design and implementation handoffs. The game catalog status remains **To Be Reworked**. The package does not claim that gameplay, art, localisation, achievements, or catalogs have been implemented.

## Install the specifications

Extract `106_resistance_planning_package.zip` into `docs/specs/`.

The archive has one top-level folder, `106_resistance_specs/`, producing the intended repository location:

`docs/specs/106_resistance_specs/`

The event slug is `resistance`. Numbered parts are the canonical design. The combined reader is generated from those parts and should be regenerated after edits rather than maintained separately.

## Read the design

| File | Contents |
| --- | --- |
| [Part 1: Core](106_resistance_spec_part_1_core.md) | All-country wave, exact occupation coverage, arithmetic, evolutions, stage sampling, repetition, and report cases |
| [Part 2: Local memory](106_resistance_spec_part_2_local_memory.md) | State and occupation identity, actual positive receipts, 365-day fading, strongest-three retention, replay handling, local lifecycle, and consumption |
| [Part 3: Revolts and connections](106_resistance_spec_part_3_revolts_and_connections.md) | Required 095 integration, local force uplift, candidate scoring, up to eight extras, exact territory allocation, native ordering, 097, 110, 006, 113, 116, and Domestic Unrest |
| [Part 4: Aftermath, Chaos, and achievements](106_resistance_spec_part_4_aftermath_chaos_and_achievements.md) | Native recovery and AI, proportional Chaos, bounded containment, and two difficult existing-player achievements |
| [Part 5: Presentation](106_resistance_spec_part_5_presentation.md) | Direction-only text, report viewpoints, shared history and preview behavior, one report image, and two achievement triplets |
| [Part 6: Acceptance](106_resistance_spec_part_6_acceptance.md) | Native, locality, timing, probability, lifecycle, art, and catalog scenarios with exact expected results |
| [Complete reading copy](106_resistance_full_spec.md) | All six numbered parts in one Markdown document |

## Implementation handoffs

| File | Purpose |
| --- | --- |
| [Coding prompt](106_resistance_coding_prompt.md) | Complete implementation order, owner boundaries, source and tool requirements, and closure conditions |
| [Goal prompt](106_resistance_goal_prompt.md) | Compact implementation goal within the planning skill's 4,000-character limit |
| [Asset prompt](106_resistance_asset_prompt.md) | Report production and both achievement triplets, with source, processing, DDS, and consumer review requirements |
| [Achievement prompt](106_resistance_achievement_prompt.md) | Exact cohorts, entry tests, recapture and outcome proof, continuity, assets, and unlock acceptance |
| [Usage and integration map](106_resistance_usage_and_integration_map.md) | Actual planning roles, later subagent assignments, MCP route inputs, expected evidence, owner files, and runtime handoff |

## Evidence and review

| File | Purpose |
| --- | --- |
| [Evidence and decisions](106_resistance_evidence_and_decisions.md) | Source authority, supplied version conflicts, pinned repository findings, parent-selected calibration, and exact implementation gaps |
| [Verification report](106_resistance_verification_report.md) | Final specialist review dispositions and the checks actually performed on this package |
| [Source coverage](106_resistance_source_coverage.json) | Complete supplied-source reading manifest and detailed reader receipts |
| [Reference receipts](106_resistance_reference_receipts.json) | Supplemental source paths, revisions, read ranges, and hashes without redistributing reference text |
| [Design fixtures](106_resistance_design_fixtures.json) | Exact decimal mathematical cases for arithmetic, support, quotas, Chaos, containment, and retention |

## What the expansion adds

Resistance remains an immediate native occupation shock. Its main depth comes from local consequences and later events. A bounded state record carries genuine recent positive waves into 095. The 095 rework can then support additional distinct movements through four bands, up to eight extras in one firing, and can increase each affected state's own force contribution by up to 50%.

The candidate calculation includes zero-support territory in its fixed geographical denominator. Aging, consumption, and failed validation cannot make an occupation look more ready merely by removing weak inputs. Every additional physical release remains limited to its reserved usable affected states.

Real new resistance supplies +2, +3, or +5 Chaos according to actual additions, with a 90-day gate and +30 gross lifetime ceiling. A finite credited footprint can return a limited amount after recovery at two stated checkpoints. Two achievements reward severe occupation recovery and the existing country's active recovery of an occupied homeland after a genuine local 095 result.

The native occupation screen remains the player's management surface. Final art comprises one report texture and six achievement texture states. Finished wording remains an implementation task, with full direction in Part 5.

## Reading and implementation limits

The parent and the three provided specialist roles fully processed all supplied sources before design: 90 distinct text versions, 132 supplied copies including archive contents, and 2,594,283 original distinct-text bytes. Older versions were fully accounted for through exact verified equal spans and complete reading of changed spans. No supplied source remained unread, and no source-content truncation remained unresolved.

Repository research was targeted and pinned. It found legacy 095 behavior and several missing 106 shared mappings. The exact zero-resistance adapter, full-map same-tick coverage, native uprising behavior, movement resolution, continuity hooks, 095 force adapter, and final runtime assets still require implementation evidence.

No HOI4 MCP, installed-game, save, or multiplayer test was run in this planning task. The numerical fixtures verify the specified mathematics, and the reviews verify the planning package. They do not replace those later proofs.

## Tooling as of 19 December 2026

- Pictures and icons are produced by the hoi4-imagegen MCP (hoi4.image_* tools) for the single report event picture and the two achievement icon triplets (six states).
- Events are checked with HOI4 Agent Tools event renders and hoi4.script_validate, and the native occupation screen is the only surface, so no scripted GUI renders are needed.
- Scenario and mechanic tests replace manual playtests for the A, E, V, R, H, S, I, C, T, L, U and P scenario groups in 106_resistance_spec_part_6_acceptance.md and the fixtures in 106_resistance_design_fixtures.json.
- The spec adds no units, so it needs no 3D pipeline work.
