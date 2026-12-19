# Wrestling Tournament specification package

Event 108 gives countries a continuing international sporting competition with named wrestlers, substantial preparation, an actual seeded knockout draw, and careers that survive the end of an edition.
The player chooses whom to send, how to prepare them, which risks to accept, and how to approach each opponent.
The bracket remains the authoritative public account of the competition after the player's wrestler loses.

## Reading order

| File | What it settles |
| --- | --- |
| 01 - Tournament, Countries and Careers.md | Edition rhythm, entry, country and wrestler eligibility, candidate pools, careers and return |
| 02 - Preparation, Decisions and Scandals.md | Funding, all seven training directions, medical decisions, ordinary controversies and investigation rules |
| 03 - Seeding, Matches and Championships.md | Draw construction, qualifiers, match model, tactics, result types, awards and historical amendments |
| 04 - Evolutions and Cross-event Connections.md | Four independent evolution tracks, existing-owner capability gates and direct Chaos consequences |
| 05 - Wrestling Tournament Bracket and Portrait Handoff.md | Native bracket layout, data consumers, the large portrait pipeline, art, animation and sound |
| 06 - AI and Probability Handoff.md | Complete decision families, information limits, named balance fixtures and later probability evidence |
| 07 - Achievements.md | Achievement conditions, exclusions, evidence and icon directions |
| 08 - Technical State and Integration Handoff.md | Authoritative records, transactions, callbacks, scope, persistence, migration and shared integration |
| 09 - Implementation, Subagent and MCP Usage Maps.md | Implementation order, canonical agent ownership and executable native verification requirements |
| 10 - Historical and Portrait Research Register.md | Historical sources, identity leads, provenance status and remaining production work |
| 11 - Requirements and Validation Matrix.md | Brief coverage, design checks, acceptance fixtures and review dispositions |
| 12 - Source and Repository Evidence.md | Historical source-reading record, pinned repository evidence and its limits |
| 13 - Portrait Production Backlog.md | Eighty explicit starting work items, with researched people separated from unresolved identity tasks and expansion beyond the initial floor |
| 108_wrestling_tournament_coding_prompt.md | Parent coding assignment after this package is installed |
| 108_wrestling_tournament_asset_prompt.md | Coordinated portrait, event art, icon, animation and sound production assignment |
| 108_wrestling_tournament_decision_mission_prompt.md | Action integrity, costs, timers, responses and AI assignment |
| 108_wrestling_tournament_achievement_prompt.md | Achievement implementation and triplet icon assignment |
| 108_wrestling_tournament_goal_prompt.md | Compact continuation prompt for the coding environment |
| User Brief - Wrestling Tournament.md | Immutable source brief for the intended event design |
| Archived intake, repository and review receipts | [Imported completion review](../../plans/108_wrestling_tournament_plans/imported_review/Review%20-%20Completion.md) and adjacent receipts: immutable historical evidence, not current checkout or acceptance proof |
| Design Math Check.py | Not part of the active package; retained only in the ignored original import snapshot for the assigned probability auditor |

Extract the single `108_wrestling_tournament_specs/` folder into `docs/specs/`.
The resulting canonical path is `docs/specs/108_wrestling_tournament_specs/`.
Implementation working plans and subsequent audit reports belong under `docs/plans/108_wrestling_tournament_plans/`.
Promote any later accepted design changes into the relevant numbered specification rather than leaving an incompatible addendum active.

## Decisions carried through the package

The user's 10 October 2026 identity decision confirms Wrestling Tournament as Event 108. The immutable brief separately supplies original catalog ID 113, Minor Repeatable, desired status To Be Reworked, Chaos 1 and no assigned cluster. The current workbook state is separate: its Event 108 row is Fury / Unavailable with type, chaos and cluster blank, while original row 113 is also Unavailable. This package records the intended mapping, not a workbook edit or a current catalog match. The parent owns the canonical workbook and shared-registry reconciliation.

The six phases are ordinary tournament progression.
The four evolutions remain separate, independently eligible changes to the competition.
Cheating, banned tonics, risky medicine, injuries, sponsors and eligibility disputes already exist in the baseline.

Every entrant retains all six attributes.
Readiness and Strain are the two numerical management meters.
Profiles explain the six attributes in comparative language, while seeds, records, dates and result facts remain readable.
Neither money nor a high seed guarantees victory.

The initial portrait target is at least 80 distinct usable identities, with production capacity increased to cover the actual supported candidate demand.
The register distinguishes researched historical sources from unreviewed leads and future production.
The package contains no claim that 80 finished portraits have been produced.

## How to interpret the specification

The immutable brief is the user-intended design baseline. The current import instruction expressly preserves the six phases, four independent evolutions, country careers and returns, all six attributes and two management meters, preparation and scandal actions, seeded knockout design, achievement suite, and full portrait scope. Its basis is that current instruction together with the brief.

The archived review receipts report that an earlier planning-session parent accepted additional detailed rules. That historical claim is preserved in the [imported completion review](../../plans/108_wrestling_tournament_plans/imported_review/Review%20-%20Completion.md), but this import task does not newly accept every archive instruction. Detailed thresholds, formulas, owner adapters, edge cases, exact implementation contracts, visual specifications and expanded acceptance fixtures remain imported proposals unless they are stated by the brief or have a current parent disposition. See the current [import handoff](../../plans/108_wrestling_tournament_plans/subagent_handoffs/108_import_review_2026-10-10.md) for per-document dispositions.

Numbers identified as anchors are planning targets, not measured live-game balance.

Working labels identify mechanics and assets for the implementer.
They are not final event descriptions, option strings, decision titles, achievement titles or GUI localisation.
The writing assignment must create those after the mechanics and actual consumers are wired.

The package is a planning deliverable. Its historical mathematics and source review do not establish native GUI behavior, installed-engine syntax, portrait clearance, multiplayer synchronization or save persistence. The implementation maps describe useful evidence routes, subject to current source review and available tools. The archived review records document their authors' earlier planning dispositions only; they do not establish current implementation, current tool availability or blanket user acceptance.

## Tooling as of 19 December 2026

- The 80 or more wrestler portraits go through the portrait route (grounded identities get an attributed source placeholder until the user supplies the HOI4-style final), and the report, news, decision, recognition-idea and achievement art uses the hoi4-imagegen MCP families for event pictures, news pictures, decision icons, idea icons and achievement icons.
- The bracket window is checked with HOI4 Agent Tools scripted GUI renders across its states and resolutions, and every changed script file with `hoi4.script_validate`.
- Scenario and mechanic tests replace manual playtests for the fixtures V01 onward in `11 - Requirements and Validation Matrix.md`, the Part 05 acceptance states and the named balance fixtures in `06 - AI and Probability Handoff.md`.
- The result reveal is a real frame sequence built with the frame-animation route, and the spec adds no units or 3D models, so no 3D pipeline work is needed.
- The renderless fallback at `09 - Implementation, Subagent and MCP Usage Maps.md` line 99 and the unavailable-frame note at `05 - Wrestling Tournament Bracket and Portrait Handoff.md` line 168 are superseded by this section.
