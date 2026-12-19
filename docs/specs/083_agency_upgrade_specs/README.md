# Event 83: Agency Upgrade

Full planning handoff, authored 22 September 2026.

## Repository placement

This package is installed at `docs/specs/083_agency_upgrade_specs/`; its [companion planning records](../../plans/083_agency_upgrade_plans/) are already present.

Event ID: 83. Slug: `agency_upgrade`. Catalog status remains To Be Reworked. Intended cluster: Intelligence, ID `20`, Low severity, under the central ledger linked in Part 1.
The [readiness report](../../plans/083_agency_upgrade_plans/083_agency_upgrade_readiness_report.md) preserves the original ID conflict as historical evidence; that conflict no longer defers the current identity mapping.
Low severity, required/optional member policy, and absent-agency feature compatibility remain distinct questions; this identity alignment changes no membership or behavior.

## Read the design

| Part | Contents |
| --- | --- |
| [Part 1: Core](083_agency_upgrade_spec_part_1_core.md) | Worldwide agency development, creation, complete upgrade pool, operative capacity and immediate recruitment |
| [Part 2: Progression](083_agency_upgrade_spec_part_2_progression.md) | Evolution selection, exact specialties, exhausted-roll slots, independent lifetimes, percentage meanings, and Chaos impact |
| [Part 3: Campaign](083_agency_upgrade_spec_part_3_campaign.md) | Player allocation, AI use, Intel Leaked, Parliament of Fear, country continuity, and multiplayer |
| [Part 4: Presentation](083_agency_upgrade_spec_part_4_presentation.md) | Native interface use, consolidated modifier, receipts, history, writing directions, and visual direction |
| [Part 5: Achievements](083_agency_upgrade_spec_part_5_achievements.md) | Two difficult native-espionage pursuits with exact conditions, disqualifiers, tracking, and icon motifs |

## Implementation prompts and references

[Goal prompt](083_agency_upgrade_goal_prompt.md) is the short entry point. [Coding prompt](083_agency_upgrade_coding_prompt.md) carries the full implementation handoff. [Asset prompt](083_agency_upgrade_asset_prompt.md) and [achievement prompt](083_agency_upgrade_achievement_prompt.md) cover their respective production work.

The [research notes](083_agency_upgrade_research_notes.md) separate user requirements, repository findings, secondary technical references, and primary historical references. The [acceptance matrix](083_agency_upgrade_acceptance_matrix.md) specifies the observations required from the implementation.

## Companion plans

The companion folder contains a readiness and engine-adapter report, a complete supplied-file read ledger with SHA-256 hashes, a machine-readable input manifest, subagent briefs and actual execution record, a probability scenario plan, the main-authored improvement review, the requirements map, and an executable abstract model with its results.

## Design authority and additions

The user's four package sizes, thresholds, worldwide agency creation, permanent expansion, fixed Evolution III suite, full-pool direction, and Intelligence/Low membership are preserved. Details not fixed in the original brief are authored here as expansion decisions: Evolution II specialty values, one permanent slot per exhausted upgrade roll, additive independent temporary lifetimes, a once-per-firing +5 Chaos contribution, and two achievement pursuits.

These additions are part of the delivered source draft, not claims about an earlier user approval or a pre-existing game implementation. The companion improvement review records their disposition. The technical readiness report does not authorize replacing a fixed reward with a weaker substitute.

## Original planning-session evidence

The 22 September 2026 delivery read its 42 supplied files but ran no subagents, MCP tools or game tests; its thirty abstract Python checks exercise authored rules on synthetic data only.
The companion plans keep that evidence; nothing in this package claims an implementation.

## Revision log

### 2026-10-10 spec audit

- Exhausted upgrade rolls now convert to one permanent operative slot each, replacing five probability-weighted conversion families with 90-day clocks; the temporary-lifetime rules now cover only the Evolution II specialty and the Evolution III suite (Part 2, Parts 3 and 4, acceptance matrix, coding prompt). Basis: 10 Oct 2026 spec audit under the user's planning-package brief.
- Removed Codex-specific `fork_turns` and goal-field wording from the prompts and condensed the planning-session evidence narrative.

## Tooling as of 19 December 2026

- The report picture and the consolidated modifier icon are produced with the hoi4-imagegen MCP (`hoi4.image_picture` for the 210 x 176 event picture, `hoi4.image_icon` for the idea icon), and the two achievement subjects use the achievement-icon family.
- The country award report, the national modifier and the native agency screen are checked with HOI4 Agent Tools event renders and `hoi4.script_validate` on every changed script file; the spec has no scripted GUI, so no GUI renders apply.
- Scenario and mechanic tests replace manual playtests for the acceptance matrix `083_agency_upgrade_acceptance_matrix.md` (U01 to U15, R01 to R06, B01 to B03 and the C-series cluster cases), including the package-boundary cases at 199/200, 399/400 and 599/600 Chaos.
- The spec has no units or models, so no 3D pipeline work is needed.
