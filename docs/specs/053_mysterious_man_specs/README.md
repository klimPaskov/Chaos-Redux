# Event 53: Mysterious Man

## Authority and current workflow

The [scope review](quality/design_scope_and_closure.md) preserves the no-counterplay premise. Its accepted label does not independently approve every elaborated adapter or package.
Use current [planning](../../../.claude/skills/chaos-redux-event-planning/SKILL.md), [events](../../../.claude/skills/chaos-redux-events/SKILL.md), [assets](../../../.claude/skills/chaos-redux-event-assets/SKILL.md), and [routing](../../../.claude/skills/chaos-redux-subagents/SKILL.md) guidance.
Unattributed design remains `unresolved`; rediscover current tools and source state before a separately authorized implementation task.

This package is the source specification for Chaos Redux Event 53.

## Catalog identity

| Field | Accepted value |
| --- | --- |
| Event ID | `53` |
| Event name | Mysterious Man |
| Event type | Minor Fire-Once |
| Chaos level | `1` |
| Cluster | None |
| Member severity | Not applicable |
| Current catalog status | To Be Reworked |

The parent event fires once and selects one valid player-controlled country. Every later visit is a follow-up event attached to that country. Later visits do not count as new Event 53 firings.

## Design promise

An ordinary-looking man appears inside places that should be inaccessible. He makes one demand and waits for an answer. Paying settles the current visit. Refusing, or being unable to pay, causes one substantial harmful consequence selected uniformly from every currently valid Event 53 consequence package. He leaves after either answer and returns later.

The event never explains who he is, how he enters secure places, why he chooses the country, how he causes consequences, or where he goes. No mechanic can arrest, expose, deter, kill, trap, investigate, delay, or permanently satisfy him.

## Package map

The `specs` folder defines the complete design, lifecycle, demand engine, consequence system, evolutions, system connections, presentation, multiplayer rules, balance targets, and implementation architecture.

The `quality` folder contains the registry manifest, adapter contracts, probability scenarios, validation scenarios, design-scope closure review, and source-reading record.

The `catalog` folder records the required Event 53 catalog correction without editing the export-only CSV.

The `prompts` folder contains a compact goal prompt, a full implementation prompt, an asset-production prompt, and context-complete prompts for the relevant project subagents.

## Authoritative rules

The following rules outrank optional tuning suggestions elsewhere in this pack:

1. The original selected player country remains the target for the chain.
2. The man cannot be countered or prevented.
3. Every refusal selects exactly one registered package.
4. Every valid registered package appears exactly once in the active pool.
5. Every entry in the active pool has exactly equal probability.
6. Severity variants, target variants, and flavour variants never receive extra ballots.
7. Borrowed systems keep ownership of their gameplay package and cleanup.
8. Borrowed source events do not count as having fired.
9. Event 53 owns selection, attribution, recurrence, and lifecycle state.
10. The event uses recurring country-scoped follow-ups and no whole-world daily or monthly scan.
11. An unrelated `world_end` flag does not cancel the chain while the selected target remains valid.

## Working labels

Names for packages, helpers, events, files, sprites, and engineering states in this specification are working implementation labels. They are not final localisation. Final player-facing text must be written during implementation under the event writing rules and then reviewed by the localisation auditor.

## Changelog

### 2026-10-10 spec audit

- Subagent instructions use the Claude-first wording (self-contained prompt, no inherited parent context) and skill links point to `.claude/skills/`; historical planning-environment records are unchanged.
- `mm_b19` and `mm_ii11` now open famine the way the current famine owner allows: reserves are emptied and a starting stage is committed through a Hunger Lines-style scenario seam, after which famine moves one stage at a time. The old wording asked for an immediate severe incident, which the stage hold rules forbid.
- The famine adapter section records the current owner facts (one adapter per cause, the Food Crisis modifier already charges Stability and War Support, the player's real food decisions), so Event 53 adds no duplicate famine penalty.
- The implementation order names the first playable tranche: eleven direct or gateway packages at baseline that need no new owner system, with every new-owner package reserved until its owner exists. This keeps the equal-ballot rule while making the event shippable without twelve new crisis owners.

## Tooling as of 19 December 2026

- Pictures and icons come from the hoi4-imagegen MCP, which plans, generates, processes, validates, previews, reviews and installs each asset by family: event picture, news picture, achievement icons.
- Events and the ordinary decision surface are checked with HOI4 Agent Tools event and GUI renders plus script validation on every changed script file.
- Scenario and mechanic tests replace manual playtests for the acceptance items in `quality/validation_scenarios.md`, and the weighted scenarios in `quality/probability_scenarios.md` are run through the HOI4 probability analyzer, covering firing and targeting, evolution transitions, AI choices, Chaos and cluster registration, and cleanup.
- The spec has no custom units, so the 3D pipeline and unit counters are not used.
