# Event 059: The Offensive

This folder is the source-of-truth planning package for the rework of Event 059.

## Design authority and current workflow

The package attributes its premise to the supplied user brief.
The original user message and claim-level acceptance record are not reproduced here, so approval of expanded mechanics remains unresolved until the implementation owner records the supporting user decision or parent acceptance.
Historical planning reviews, catalog snapshots, and package status labels do not establish approval or current implementation.
Use current [AGENTS.md](../../../AGENTS.md), [event guidance](../../../.claude/skills/chaos-redux-events/SKILL.md), [asset guidance](../../../.claude/skills/chaos-redux-event-assets/SKILL.md), and [subagent guidance](../../../.claude/skills/chaos-redux-subagents/SKILL.md) for execution.
The source design remains in the files listed below.

## Accepted catalog identity

| Field | Accepted value |
| --- | --- |
| Event ID | `59` |
| Event name | The Offensive |
| Slug | `059_the_offensive` |
| Type | Minor Fire-Once |
| Minimum Chaos level | 1 |
| Primary cluster | Diplomacy |
| Member severity | High |
| Cluster role and chance | Authoritative Diplomacy defaults after registry inspection |
| Status after implementation | Needs Testing |

The supplied CSV snapshot still uses the superseded cluster name Diplomatic Panic. A later accepted cluster update merges that identity into Diplomacy and assigns Event 59 to Diplomacy with High member severity. This package follows the later instruction. The numeric cluster ID, required or optional role, participation chance when relevant, and member minimum tier must be read from the authoritative registry during implementation.

## Read order

1. `specs/059_the_offensive_spec_part_1_core.md`
2. `specs/059_the_offensive_spec_part_2_ai_strategy.md`
3. `specs/059_the_offensive_spec_part_3_evolutions.md`
4. `specs/059_the_offensive_spec_part_4_interactions_and_edge_cases.md`
5. `specs/059_the_offensive_spec_part_5_presentation_and_assets.md`
6. The matrices under `matrices/`
7. The implementation prompts under `prompts/`
8. The design and audit records under `quality/`
9. The implementation handoff under `docs/plans/059_the_offensive_plans/`

## Core design in one paragraph

The Offensive is a permanent global change to AI strategic behavior. It does not give direct combat, production, research, organisation, planning, or supply bonuses. AI countries become more willing to prepare, launch, support, and sustain sensible offensive operations. Higher evolutions add operational persistence, predatory use of legal war opportunities, and greater multi-theater risk. Human-controlled countries never use the event's AI strategy layers. The behavior follows current control, including player takeover, handback to AI, hotjoin, released countries, civil-war tags, and countries created later in the campaign.

## Package boundary

This package defines design, balance intent, AI scenarios, evolution pacing, presentation direction, asset requirements, achievement requirements, Chaos feedback, and acceptance criteria. It does not contain gameplay code, final localisation, final art, workbook edits, or live-game validation.

## Changelog

### 2026-10-10 spec audit

- The one-time activation Chaos gain falls from 15 to 25 to 5 to 10. The old band exceeded a first nuclear detonation (10) for a posture change that kills no one, while every war it encourages is already counted by the shared war, annexation, and Deaths sources. The `docs/plans/059_the_offensive_plans/` handoff still quotes the old band and should follow this spec.
- Event Details no longer explains takeover and handback mechanics or the absence of direct bonuses; it states that the change affects governments not under player control.
- Subagent instructions use the Claude-first wording.

## Tooling as of 19 December 2026

- Pictures and icons come from the hoi4-imagegen MCP, which plans, generates, processes, validates, previews, reviews and installs each asset by family: event picture, news picture, achievement icons.
- Events and the ordinary decision surface are checked with HOI4 Agent Tools event and GUI renders plus script validation on every changed script file.
- Scenario and mechanic tests replace manual playtests for the acceptance items in `matrices/059_the_offensive_acceptance_matrix.md`, and the weighted scenarios in `matrices/059_the_offensive_ai_scenario_matrix.md` are run through the HOI4 probability analyzer, covering firing and targeting, evolution transitions, AI choices, Chaos and cluster registration, and cleanup.
- The spec has no custom units, so the 3D pipeline and unit counters are not used.
