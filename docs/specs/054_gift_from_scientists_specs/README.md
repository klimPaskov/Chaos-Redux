# Event 54: Gift from Scientists Specification Pack

## Authority and current workflow

The [source manifest](quality/054_gift_from_scientists_source_review_manifest.md) retains original planning evidence. It does not establish approval of every provider, cluster, or achievement elaboration.
Use current [planning](../../../.claude/skills/chaos-redux-event-planning/SKILL.md), [events](../../../.claude/skills/chaos-redux-events/SKILL.md), [assets](../../../.claude/skills/chaos-redux-event-assets/SKILL.md), and [routing](../../../.claude/skills/chaos-redux-subagents/SKILL.md) guidance.
Unattributed design remains `unresolved`; rediscover current tools and source state before a separately authorized implementation task.

This pack defines the source-design planning handoff for Event 54, Gift from Scientists.

The event is a Minor Repeatable global research incident at Chaos level 1. Every valid research participant receives an independently selected technology from its own safe missing-technology pool. The active grant target rises from one technology to three, five, and ten across the three evolutions. Registered Chaos Redux technologies enter only through an owner-approved contract from Evolution II onward.

## Shared cluster identifier

Scientific Research uses reserved `event_cluster_id = 21` under the [shared identifier registry](../shared_identifier_registry.md).
The reservation is shared with Event 089 and prevents the old provisional ID `9` from colliding with National Breakthroughs.
It approves only the identifier allocation; cluster design, membership and implementation retain their separate acceptance requirements.

## Design decisions

- Every country rolls independently from its own current technology state.
- Draws use equal candidate weight and occur without replacement.
- Technology power is intentionally uneven.
- Ahead-of-time technologies are allowed.
- Doctrines remain under Event 27.
- Mutually exclusive branches and unsafe hidden technologies are excluded or handled by a declared safety profile.
- Custom technologies remain excluded until their owner registers them explicitly.
- A registered grant does not fire, complete, or advance its owning event.
- One bounded world transaction resolves the firing and creates one global pacing event.
- Human recipients receive one consolidated report after grants are committed.
- The Scientific Research cluster supports mixed event types and Event 27's second membership in Military Preparation.
- Presentation uses the standard report event, Event Details, evolution history, and cluster surfaces.

## Package map

### Source specification

1. `specs/054_gift_from_scientists_spec_part_1_core.md`
2. `specs/054_gift_from_scientists_spec_part_2_technology_pool.md`
3. `specs/054_gift_from_scientists_spec_part_3_global_transaction.md`
4. `specs/054_gift_from_scientists_spec_part_4_evolutions_and_chaos.md`
5. `specs/054_gift_from_scientists_spec_part_5_connections_and_cluster.md`
6. `specs/054_gift_from_scientists_spec_part_6_ai_multiplayer_and_balance.md`
7. `specs/054_gift_from_scientists_spec_part_7_presentation_assets_and_achievements.md`

### Design matrices

- `matrices/054_gift_from_scientists_technology_eligibility_matrix.md`
- `matrices/054_gift_from_scientists_probability_scenarios.md`

### Implementation prompts

- `prompts/054_gift_from_scientists_coding_prompt.md`
- `prompts/054_gift_from_scientists_goal_prompt.md`
- `prompts/054_gift_from_scientists_technology_registry_prompt.md`
- `prompts/054_gift_from_scientists_asset_prompt.md`
- `prompts/054_gift_from_scientists_achievement_prompt.md`
- `prompts/054_gift_from_scientists_localisation_audit_prompt.md`
- `prompts/054_gift_from_scientists_probability_audit_prompt.md`
- `prompts/054_gift_from_scientists_catalog_prompt.md`
- `prompts/054_gift_from_scientists_completion_audit_prompt.md`

### Quality and handoffs

- `quality/054_gift_from_scientists_acceptance_criteria.md`
- `quality/054_gift_from_scientists_improvement_loop_closure.md`
- `quality/054_gift_from_scientists_source_review_manifest.md`
- `handoffs/054_gift_from_scientists_catalog_handoff.md`
- `handoffs/054_gift_from_scientists_subagent_routing_review.md`

## Repository location

The source package lives at `docs/specs/054_gift_from_scientists_specs/`.

## Status boundary

This is a planning package. It contains no gameplay implementation, generated assets, workbook edit, MCP validation result, or live-playtest claim.

## Open questions

- `unresolved`: Event 54 and Event 60 selection rule. Recommendation: keep Event 54's equal random draw over the full safe missing pool, as the design decisions above already state, and let Event 60 reconcile a loss only when the random draw happens to return it. A lost-technology priority would add a second selection rule to a no-choice event for a small benefit.
- `unresolved`: protection of gifted technologies from later Event 60 regression. Recommendation: no provenance protection. Gifted nodes become ordinary researched nodes and follow Event 60's normal safety policy, which avoids a permanent per-technology provenance record in every save.

## Changelog

### 2026-10-10 spec audit

- The player report lists only the granted technologies and one plain line when fewer than the stage amount arrived. Registry origin, pool exhaustion, and stage targets were removed from player text because none of them changes a decision and naming the registry explains away the mystery.
- Recipient receipts keep only the firing identity, granted technology identities, and registered provider identities, which are the fields later consumers read; rejection counts and pool data move to development logging.
- Acceptance criteria and the coding prompt match the shorter report.
- Subagent instructions use the Claude-first wording; the two Event 60 interaction choices are recorded above with a recommendation.

## Tooling as of 19 December 2026

- Pictures and icons come from the hoi4-imagegen MCP, which plans, generates, processes, validates, previews, reviews and installs each asset by family: event picture, news picture, decision icons, achievement icons.
- Events and the ordinary decision surface are checked with HOI4 Agent Tools event and GUI renders plus script validation on every changed script file.
- Scenario and mechanic tests replace manual playtests for the acceptance items in `quality/054_gift_from_scientists_acceptance_criteria.md`, and the weighted scenarios in `matrices/054_gift_from_scientists_probability_scenarios.md` are run through the HOI4 probability analyzer, covering firing and targeting, evolution transitions, AI choices, Chaos and cluster registration, and cleanup.
- The spec has no custom units, so the 3D pipeline and unit counters are not used.
- The line in `quality/054_gift_from_scientists_acceptance_criteria.md` that records a render, tool or test as unavailable, pending or placeholder is superseded by this section.

## Shared system implementation contract (release lead, 19 December 2026)

Status: accepted by release lead (technical, delegated by the coordinator on 19 Dec 2026).
Scope: the safe missing-technology pool and the provider/grant registry that lane A builds first.
The event body, report event, history, Chaos milestones, localisation and assets are separate work and are not specified here.
Every decision below cites the file and lines it rests on.
Paths under `GAME` are `C:/Program Files (x86)/Steam/steamapps/common/Hearts of Iron IV`.
Paths written `part_N:lines` are `specs/054_gift_from_scientists_spec_part_N_*.md` in this pack.

### Findings that shape the contract

- The installed documentation lists `global.technology` as the only runtime database array (`GAME/documentation/dynamic_variables_documentation.md:1055-1056`) and the country array `researched_techs` (same file, `774-775`).
- No iterator, trigger or effect reads a technology's folder, hidden state, `allow` block, category or XOR set at runtime. `can_research` is the only engine check (`GAME/documentation/triggers_documentation.md:1970-1976`), and `has_tech` takes a token (`4918-4925`).
- `has_tech = var:` and `set_technology = { var:x = 1 popup = no }` are proven in this repository (`common/scripted_effects/chaosx_dynamic_effects.txt:508-540`, `common/scripted_effects/chaosx_test_country_technology_effects.txt:12-34`). `set_technology` is documented with static ids and a `popup = no` field (`GAME/documentation/effects_documentation.md:7807-7821`).
- The test-country helper iterates `global.technology` from index 1 because index 0 is the invalid default object (`chaosx_test_country_technology_effects.txt:12-34`). Plain technologies need no CXT registration (`docs/testing/chaosx_test_country.md:342`).
- Hidden and project-gated technologies are written in the vanilla files as `allow = { always = no }` or `allow = { ROOT = { is_special_project_completed = sp:... } }`. Examples are `jet_fighter1`, `modern_small_airframe`, `cavity_magnatron` and `heavy_battleship2` (`GAME/common/technologies/air_techs.txt`, `bba_air_techs.txt`, `electronic_mechanical_engineering.txt`, `naval.txt`). DLC gating is `allow_branch = { has_dlc = ... }` (`GAME/common/technologies/MTG_naval.txt:41-43`).
- The vanilla technology files hold 553 definitions: 83 hidden, 48 folder-placed with an `allow` block, 59 non-hidden with no `folder` (sub-technology variants, project specialisations and legacy nodes such as `nukes`, `rocket_engines`, `revolutionary_mass_assault`), and 363 that are folder-placed and unconditional.
- Doctrines are not technology definitions in the installed game (`GAME/common/doctrines/`), so doctrine exclusion is structural.
- Mutual exclusion is written with `XOR` only on `flexible_line`/`streamlined_line` and `concentrated_industry`/`dispersed_industry` (`GAME/common/technologies/industry.txt:159,191,316,547`). The tier-2 to tier-5 nodes of both industry branches carry no `XOR`, so a script-side family check is mandatory.
- Three non-hidden, folder-placed nodes carry `dependencies`: `tech_field_hospital` and `tech_logistics_company` need `motorised_infantry`, and `tech_signal_company` needs `radio` and `motorised_infantry` (`GAME/common/technologies/support.txt`). `motorized_rocket_unit` also has dependencies but no folder, so it is outside the list.
- The mod file `common/technologies/electronic_mechanical_engineering.txt` replaces the vanilla file and adds Event 16 completion hooks on `radio_detection`, `centimetric_radar` and `phased_array` (lines 260, 438, 499). All three are project-gated and stay outside the pool.
- The legacy `events/054_random_tech.txt:20-299` is a hand-typed `random_list` of 251 `can_research` branches guarded by the country flag `rand_tech`. It has no receipt and no family check. The event task replaces it, and the shared system does not reuse it.
- Uniform array draws elsewhere use `set_variable_to_random` with `max = size - 1` (`common/scripted_effects/chaosx_settings_effects.txt:3927-3945`), while the documentation states a half-open range `[min, max)` (`GAME/documentation/effects_documentation.md:7844-7860, 7912-7926`). Do not copy `max = size - 1`, because it may never select the last entry. Probe 3 settles the exact range.

### Where the specs and the coordinator brief differ from the code

| Point | Source | Decision |
| --- | --- | --- |
| Event 56 may call the system | `docs/specs/056_the_navy_specs/specs/056_the_navy_spec_part_5_ai_clusters_and_connections.md:328-338` says Event 56 never calls Event 54 and reads technology state only | The spec wins. Event 56 reads with `has_tech`. It gets no grant call, and the registry is not a ship-delivery permission (same file, line 377). The read-only queries below stay available, so allowing a call later is additive. |
| Event 66 deduplicates providers against the registry | `docs/specs/066_abundance_specs/specs/066_abundance_spec_part_7_presentation_logs_connections.md:170` says Event 66 grants no technology unless a research resource provider defines it | The registry enforces token uniqueness across providers and exposes a provider lookup. Event 66 uses the lookup to drop a duplicate candidate. Event 66 cannot register a provider (see For the maintainer). |
| Event 60 reads the pool | `part_5:77-107` and `docs/specs/060_research_failure_specs/specs/060_research_failure_spec_part_4_evolutions_connections.md:296-304` | Event 60 reads the per-country receipt of the latest firing and the provider lookup. It never reads or edits the pool, never requests a draw and never retargets a draw. |
| Ordinary pool derived at runtime | `part_3:160-166` asks for reviewed candidate data and no runtime source scan | A reviewed static token list generated from the installed graph, because folder, hidden and `allow` state are unreadable at runtime. |

### Safe rule

A technology is safe to gift when all of these hold at draw time:

1. It is a member of the reviewed registry: the ordinary list (provider 54) or an owner-registered entry. Nothing else is ever drawn, so every unregistered Chaos Redux technology, doctrine, hidden node and future vanilla node is excluded by default (`part_2:42-68`).
2. The recipient does not have it (`has_tech`).
3. The engine allows research: `can_research` is true, which covers `allow`, `allow_branch` and DLC state (`part_2:204-210`).
4. The family check passes: no opposing branch of the four ordinary families is owned, and the three dependency-bearing ordinary nodes have their dependencies (`part_2:66-85`, branch safety matrix).
5. For an owner-registered entry, the owner trigger `gift_tech_provider_<id>_can_receive` is true (`part_2:105-107, 159-163`).

The ordinary list is every vanilla technology definition in the installed `common/technologies` files, after the mod replacement of a same-named file, that:

- has no `allow = { always = no }`,
- has no `allow` block of any kind (this removes every `sp_*` node, every project-gated node and every focus-gated node),
- has a `folder = { name = ... }` block that is not commented out (this removes sub-technology variants, `special_projects_tech.txt` nodes and legacy nodes without a folder).

For the installed game the list holds 363 tokens: `industry_folder` 43, `infantry_folder` 43, `mtgnavalsupportfolder` 39, `mtgnavalfolder` 34, `bba_air_techs_folder` 34, `support_folder` 33, `naval_folder` 29, `air_techs_folder` 25, `electronics_folder` 24, `artillery_folder` 23, `nsb_armour_folder` 22, `armour_folder` 14.
Lane A regenerates the list from the files with a scratch script under `.tmp/054/` (not a maintained tool) and must reproduce 363 before pasting it.
The list is data, reviewed once, and stamped by `constant:gift_tech_registry.version`.
A game update that changes the graph bumps the version, and the list is regenerated and reviewed again (`part_2:224-240`, eligibility matrix, Inventory maintenance).

Mod technologies (every file in `common/technologies/` except the replaced vanilla file) are all outside the ordinary list. This keeps the chemical and biological folders, the Event 12, 14, 16, 39 and 42 technologies, clone technologies and the CBRN hidden nodes out by default.
Current status of the 178 Chaos Redux definitions: all `pending-owner`. None is registered by this contract.

### Data model

All names are lower snake case with no `chaosx` prefix, because every key belongs to this event-owned system.

| Key | Scope | Shape | Writer | Meaning |
| --- | --- | --- | --- | --- |
| `global.gift_tech_registry_version` | global | variable | `gift_tech_registry_ensure` | Version of the loaded ordinary list. |
| `global.gift_tech_ordinary` | global | array of tokens | `gift_tech_ordinary_registry_load` | The 363 ordinary tokens: provider 54, profile direct jump. |
| `global.gift_tech_registered_token` | global | array of tokens | `gift_tech_register_candidate` | Owner-registered tokens. |
| `global.gift_tech_registered_provider` | global | array of integers, parallel by index | same | Owner provider id of each entry. |
| `global.gift_tech_registered_profile` | global | array of integers, parallel by index | same | `constant:gift_tech_profile.*` of each entry. |
| `global.gift_tech_sequence` | global | variable | `gift_tech_run_world_transaction` | Firing counter, the identity of one world transaction. |
| `global.gift_tech_recipients` | global | array of countries | `gift_tech_run_world_transaction` | Frozen recipient list, cleared at the end of the transaction. |
| `gift_tech_receipt_sequence` | country | variable | `gift_tech_run_country` | The firing the receipt belongs to. |
| `gift_tech_receipt_tokens` | country | array of tokens | `gift_tech_run_country`, `gift_tech_receipt_add_package_node` | Granted tokens of the latest firing, package nodes included. |
| `gift_tech_receipt_providers` | country | array of integers, parallel | same | Provider of each granted token, 54 for ordinary. |
| `gift_tech_registered_history` | country | array of tokens | `gift_tech_apply_candidate` | Permanent. Only owner-registered grants, for achievement tracking. Ordinary grants are not kept (`part_3:74-86`). |
| `gift_tech_excluded` | country flag | flag | any owner | Opt-out of the current firing. Owners set it only inside a protected creation transaction. |

Receipts are overwritten per country at the next firing in which the country is a recipient, so the save holds at most one receipt per country.
A consumer proves freshness by comparing `gift_tech_receipt_sequence` with `global.gift_tech_sequence`.

The pool is a temporary integer array of keys.
A key below `constant:gift_tech_registry.registered_key_offset` is an index into `global.gift_tech_ordinary`.
A key at or above the offset is an index into the three registered arrays, plus the offset.
The pool exists only inside one `gift_tech_run_country` call.

Dedup and identity rules:

- A token has exactly one provider. Registering a token already in the ordinary list returns `ordinary_conflict`. Registering a token held by another provider returns `duplicate_other_provider`. Registering it again for the same provider returns `duplicate_same_provider` and changes nothing, so registration is idempotent.
- Provider ids are the owning event number, from `constant:gift_tech_provider.first_owner` to `last_owner`. Provider 54 is reserved for the ordinary list.
- Registered entries carry no weight. Every candidate has equal weight (`part_2:181-187`).
- Registered candidates enter a pool only when the caller sets `gift_tech_include_registered` to 1, which is Evolution II and III (`part_2:113-117`).

### Entry points

All effects use tabs and `= yes` call syntax, with temporary variables for inputs and outputs. Temporary variables have no scope, so they stay visible after any scope change inside one call chain.

#### Files lane A creates

| File | Content |
| --- | --- |
| `common/script_constants/054_gift_from_scientists_constants.txt` | Constants (below). |
| `common/scripted_triggers/054_gift_from_scientists_triggers.txt` | Triggers. |
| `common/scripted_effects/054_gift_from_scientists_registry_effects.txt` | Registry effects. |
| `common/scripted_effects/054_gift_from_scientists_ordinary_pool_data_effects.txt` | `gift_tech_ordinary_registry_load`, one `add_to_array` per token, with an overview comment recording the generator rule, the installed game version, the count 363 and the registry version. |
| `common/scripted_effects/054_gift_from_scientists_grant_effects.txt` | Pool, draw, grant and world transaction effects. |
| `common/scripted_effects/054_gift_from_scientists_registry_effects.md` | This section in API form, the same arrangement as `common/scripted_effects/016_brilliant_scientist_custom_technology_api_effects.md`. |
| `common/scripted_effects/chaosx_dynamic_effects.md` | One index row `technology_gift_registry` in the `owner_owned_apis` table, pointing at the md above. |

Each script file opens with an overview comment (`CLAUDE.md` section 4 item 12).

#### Public effects

| Effect | Scope | Inputs (temp) | Outputs (temp) | Side effects |
| --- | --- | --- | --- | --- |
| `gift_tech_registry_ensure` | any | none | none | Loads the ordinary list when `global.gift_tech_registry_version` differs from `constant:gift_tech_registry.version`, replacing the ordinary array only. The registered arrays are never cleared. |
| `gift_tech_register_candidate` | any | `gift_tech_register_token` (token), `gift_tech_register_provider` (integer), `gift_tech_register_profile` (`constant:gift_tech_profile.direct_jump`, `prerequisites_required`, `grant_package` or `owner_callback`) | `gift_tech_register_result` (`constant:gift_tech_register_result.*`) | Appends one entry to the three registered arrays on `added`. Never mutates a country, an owner flag or the owner event. |
| `gift_tech_lookup_provider` | any | `gift_tech_query_token` (token) | `gift_tech_query_provider`: 0 unregistered, 54 ordinary, otherwise the owner id | None. |
| `gift_tech_run_country` | country | `gift_tech_grant_target` (integer), `gift_tech_include_registered` (0 or 1) | `gift_tech_granted_count` | Clears and rewrites the country receipt, builds the pool, draws without replacement, grants, and calls `mark_technology_tree_layout_dirty = yes` once when anything was granted. |
| `gift_tech_run_world_transaction` | any | `gift_tech_grant_target`, `gift_tech_include_registered` | `gift_tech_recipient_count`, `gift_tech_world_granted_total` | Ensures the registry, increments `global.gift_tech_sequence`, freezes the recipient array, runs `gift_tech_run_country` on each still-valid recipient, clears the array. The event task calls only this effect. |
| `gift_tech_clear_country_receipt` | country | none | none | Clears the three receipt keys of the country. |
| `gift_tech_receipt_add_package_node` | country | `gift_tech_package_token` (token) | none | Owner effects only. Appends one extra node granted by a package to the receipt without consuming a slot. Skips a token already in the receipt. |

Private effects, not for callers: `gift_tech_ordinary_registry_load`, `gift_tech_build_pool`, `gift_tech_draw_one`, `gift_tech_resolve_key`, `gift_tech_apply_candidate`, `gift_tech_dispatch_provider_grant`.

#### Public triggers

| Trigger | Scope | Inputs (temp) | Meaning |
| --- | --- | --- | --- |
| `gift_tech_country_is_recipient` | country | none | `exists = yes`, no `gift_tech_excluded` flag, and not the test fixture (`has_country_flag = chaosx_test_country_initialized`, as in `common/scripted_triggers/042_equipment_from_heavens_triggers.txt:19-26`). The shared special-country and nonhuman classifiers are deliberately not used (`part_1:53`). |
| `gift_tech_candidate_is_eligible` | country | `gift_tech_candidate_token`, `gift_tech_candidate_provider`, `gift_tech_candidate_profile` | Rules 2 to 5 of the safe rule. |
| `gift_tech_branch_is_compatible` | country | `gift_tech_candidate_token` | The four ordinary families, written as in `union_compatible_researched_technologies_from_donor` (`chaosx_dynamic_effects.txt:508-540`). |
| `gift_tech_ordinary_prerequisites_met` | country | `gift_tech_candidate_token` | `tech_field_hospital` and `tech_logistics_company` need `motorised_infantry`. `tech_signal_company` needs `radio` and `motorised_infantry`. Every other token is true. |
| `gift_tech_token_is_registered` | any | `gift_tech_query_token` | The token is in the ordinary or registered arrays. |
| `gift_tech_country_has_receipt_for_sequence` | country | `gift_tech_query_sequence` | The receipt belongs to that firing and holds at least one token. |
| `gift_tech_country_receipt_contains` | country | `gift_tech_query_token` | The token is in the latest receipt. |
| `gift_tech_country_registered_history_contains` | country | `gift_tech_query_token` | The token was ever granted through a registered entry. |

The existing union effect keeps its own copy of the four families. A later cleanup may point it at `gift_tech_branch_is_compatible`. That cleanup is not part of the 14:00 deliverable.

#### Owner side

Each owner publishes, in its own files:

- An idempotent registrar that calls `gift_tech_register_candidate` for each approved token, invoked from the owner's existing bounded initialisation (`part_2:165-177`, registry prompt lines 64-70). Event 54 does not iterate owners and adds no `on_startup`, `on_daily`, `on_weekly` or `on_monthly` hook (`CLAUDE.md` section 1 item 8).
- `gift_tech_provider_<id>_can_receive`, a country trigger that reads `gift_tech_candidate_token` and answers recipient safety, owner lifecycle and incompatibility families, including state created earlier in the same firing.
- `gift_tech_provider_<id>_grant`, a country effect required for `grant_package` and `owner_callback` entries. It performs the whole grant including the base `set_technology`, and calls `gift_tech_receipt_add_package_node` for each extra node. It must not fire or complete the owner event, advance a stage, create assets or grant the owner's normal reward (`part_3:136-158`).

Dispatch uses the established numeric `meta_effect` and `meta_trigger` pattern (`common/scripted_effects/006_independence_wave_formable_registry_effects.txt:3049-3063`, `GAME/documentation/effects_documentation.md:4834-4851`):

```
meta_trigger = {
	text = { gift_tech_provider_[PROVIDER]_can_receive = yes }
	PROVIDER = "[?gift_tech_candidate_provider|.0]"
}
```

Provider ids are at least 10, so the unpadded numeric name needs no zero padding.

#### Constants

File `common/script_constants/054_gift_from_scientists_constants.txt`. Every block uses `schema = { any_key = yes data = int }`, as in `common/script_constants/016_brilliant_scientist_custom_technology_constants.txt:8-16`.

| Block | Keys |
| --- | --- |
| `gift_tech_profile` | `excluded` 0, `direct_jump` 1, `prerequisites_required` 2, `grant_package` 3, `owner_callback` 4 |
| `gift_tech_provider` | `core` 54, `first_owner` 10, `last_owner` 999 |
| `gift_tech_stage` | `baseline_target` 1, `evolution_1_target` 3, `evolution_2_target` 5, `evolution_3_target` 10, `first_registered_evolution` 2 |
| `gift_tech_registry` | `version` 1, `registered_key_offset` 1000, `max_ordinary` 400, `max_registered` 500, `first_index` 0 |
| `gift_tech_register_result` | `invalid` 0, `added` 1, `duplicate_same_provider` 2, `duplicate_other_provider` 3, `ordinary_conflict` 4, `registry_full` 5, `provider_out_of_range` 6, `profile_invalid` 7 |
| `gift_tech_value` | `zero` 0, `one` 1 |

`max_ordinary` plus `max_registered` is 900, below the 1,000-iteration cap of `while_loop_effect` and `for_loop_effect` (`CLAUDE.md` section 1 item 15). A draw loop runs at most one iteration per pool key, so the cap cannot be reached. `gift_tech_register_candidate` returns `registry_full` at `max_registered`.
Effects use `constant:gift_tech_profile.owner_callback` style everywhere and no bare numbers.

### Algorithm

`gift_tech_run_world_transaction`:

1. `gift_tech_registry_ensure = yes`.
2. Increment `global.gift_tech_sequence`.
3. `clear_array = global.gift_tech_recipients`, then `every_country` with `gift_tech_country_is_recipient = yes` appends `THIS`. The list is frozen here (`part_3:11-28`).
4. `for_each_scope_loop` over the array. Inside, an `if` repeats `gift_tech_country_is_recipient = yes` so a country that died or was flagged is skipped, then calls `gift_tech_run_country`.
5. Sum `gift_tech_granted_count` into `gift_tech_world_granted_total`, then `clear_array = global.gift_tech_recipients`.

`gift_tech_run_country`:

```
gift_tech_clear_country_receipt = yes
set_variable = { gift_tech_receipt_sequence = global.gift_tech_sequence }
gift_tech_build_pool = yes
set_temp_variable = { gift_tech_granted_count = constant:gift_tech_value.zero }
while_loop_effect = {
	limit = {
		check_variable = { gift_tech_granted_count < gift_tech_grant_target }
		check_variable = { gift_tech_pool^num > constant:gift_tech_value.zero }
	}
	gift_tech_draw_one = yes
}
if = {
	limit = { check_variable = { gift_tech_granted_count > constant:gift_tech_value.zero } }
	mark_technology_tree_layout_dirty = yes
}
```

`gift_tech_build_pool` clears the temp array `gift_tech_pool`, loops the ordinary array and, when `gift_tech_include_registered` is 1, the registered token array. It resolves each key and appends it when `gift_tech_candidate_is_eligible` is true.
This is one pass of at most 900 evaluations per recipient, so an Evolution III firing over 200 recipients stays near 180,000 trigger checks, once per firing.

`gift_tech_draw_one`:

1. Draw `gift_tech_draw_index` uniformly over the pool with `set_temp_variable_to_random`, `integer = yes`, then clamp it to the last pool index (probe 3).
2. Read the key, then `remove_from_temp_array` it by index. Selection is without replacement, and a rejection can never repeat.
3. `gift_tech_resolve_key` sets `gift_tech_candidate_token`, `gift_tech_candidate_provider` and `gift_tech_candidate_profile` from the key.
4. Revalidate with `gift_tech_candidate_is_eligible`. A false result ends the iteration with no slot consumed (`part_3:61-72`).
5. `gift_tech_apply_candidate`: for `direct_jump` and `prerequisites_required`, run `set_technology = { var:gift_tech_candidate_token = 1 popup = no }`. For `grant_package` and `owner_callback`, run `gift_tech_dispatch_provider_grant`. When `has_tech = var:gift_tech_candidate_token` is then true, append token and provider to the receipt, append a registered grant to `gift_tech_registered_history` behind an `is_in_array` guard, and add 1 to `gift_tech_granted_count`.

A package node that is drawn later fails step 4 through `has_tech`, so it leaves the pool without costing a slot (`part_2:189-202`).
Every rejectable condition is read before any mutation (`part_3:72`). A grant that leaves `has_tech` false records nothing and consumes no slot.
Results depend on no tooltip, GUI state or local setting, because only synchronised script randomness is used (`part_3:108-116`).

### How other events call it

Event 54 itself, in its `immediate`, after choosing the stage:

```
set_temp_variable = { gift_tech_grant_target = constant:gift_tech_stage.evolution_2_target }
set_temp_variable = { gift_tech_include_registered = constant:gift_tech_value.one }
gift_tech_run_world_transaction = yes
```

Event 60, reconciling a recovered loss once, in country scope after the transaction:

```
if = {
	limit = {
		check_variable = { research_failure_last_gift_sequence < gift_tech_receipt_sequence }
		gift_tech_country_has_receipt_for_sequence = yes
	}
	for_each_loop = {
		array = gift_tech_receipt_tokens
		value = research_failure_gift_token
		research_failure_mark_loss_recovered_for_token = yes
	}
	set_variable = { research_failure_last_gift_sequence = gift_tech_receipt_sequence }
}
```

`research_failure_last_gift_sequence` and `research_failure_mark_loss_recovered_for_token` are placeholder names for Event 60's own ledger, which Event 60 defines.
To tell whether a lost token is ordinary or owner-provided before a rollback decision, Event 60 calls `gift_tech_lookup_provider` and reads `gift_tech_query_provider`.
Event 60 keeps its own regression registry and protection policy (`docs/specs/060_research_failure_specs/matrices/060_research_failure_technology_registry.md`, row `TECH-15`). It never grants, redraws or retargets through this system.

Event 66, deduplicating a technology candidate it wants to publish:

```
set_temp_variable = { gift_tech_query_token = token:fuel_refining2 }
gift_tech_lookup_provider = yes
if = {
	limit = { check_variable = { gift_tech_query_provider > constant:gift_tech_value.zero } }
	# another provider already publishes this technology: drop the Event 66 candidate
}
```

Event 56, reading technology state only, with no registry call:

```
limit = { has_tech = advanced_ship_hull_carrier }
```

A later accepted Event 56 call would use the same read-only triggers.

An owner registering one candidate (this shows the shape and does not approve the technology):

```
set_temp_variable = { gift_tech_register_token = token:brilliant_scientist_robot_formations_tech }
set_temp_variable = { gift_tech_register_provider = 16 }
set_temp_variable = { gift_tech_register_profile = constant:gift_tech_profile.owner_callback }
gift_tech_register_candidate = yes
```

Its `gift_tech_provider_16_grant` sets `chaosx_custom_technology_family`, sets `chaosx_custom_technology_source = 54` and calls `chaosx_grant_custom_operational_technology = yes` (usage examples in `common/scripted_effects/016_brilliant_scientist_custom_technology_api_effects.md`).

### CXT test-country registration

No CXT package is added.
The system defines no special project, concrete equipment type, land sub-unit, special facility or doctrine, and no technology, so `CLAUDE.md` section 4 item 11 does not apply (`docs/testing/chaosx_test_country.md:342`).
The test country already completes every `global.technology` entry, so its pool is empty, and `gift_tech_country_is_recipient` excludes it anyway.
A provider that adds its own technology still owes its own CXT coverage under its owner package.
If a later change turns this into persistent per-country setup, add the carrier and `_apply` registration then.

### Probes lane A runs first

Status on 19 December 2026, checked with HOI4 Agent Tools 4.23.0 (`hoi4.reference_search`) and the installed documentation:

- Probe 2 is settled by documentation: technologies are a tokenizable datatype, so a `token:` value can be held in a variable and an array and compared for equality (`hoi4_wiki/data_structures.md:1076-1086`). Keep the fallback only if the load run shows otherwise.
- Probe 1 has no documentation or vanilla precedent for `can_research = var:`. Build `gift_tech_candidate_is_eligible` on the documented route from the start: a `meta_trigger` that pastes `[?gift_tech_candidate.GetTokenKey]` into `can_research = [TECH]`, the same `GetTokenKey` pattern `common/scripted_effects/038_malta_crusaders_governance_effects.txt:243-258` already uses. The `var:` form stays a later optimisation only.
- Probe 3: both documentation and wiki state a half-open range `[min, max)` for `set_temp_variable_to_random` (`GAME/documentation/effects_documentation.md:7844-7860`, `hoi4_wiki/triggers.md:659`). Use `max = pool size` with the clamp to the last index.
- `hoi4.mechanic_test` simulates declared state and leaves engine-only behaviour unresolved, so it cannot settle probes 1 and 3 as engine facts. The engine answer for probes 1 to 3 comes from the morning load run of 20 December: the test-only fire overlay logs `CRFIRETEST probe` lines for the integer random range over 1,998 draws, the token array read-back, and `can_research` with a variable against the literal form. L0 copies those lines here before lane A builds the draw.


About 30 minutes with `hoi4.mechanic_test` or the live tools. Each probe has a fallback that keeps the design intact.

1. `can_research = var:x` parses and returns the expected value for a token held in a temporary variable. Check an unresearched ordinary token, a project-gated token (`jet_fighter1`) and a researched token. Fallback: an `if/else_if` scripted trigger `gift_tech_engine_allows_candidate` with one static `can_research = <token>` branch per ordinary and registered token, generated from the same list.
2. `add_to_array = { array = global.gift_tech_ordinary value = token:fuel_refining2 }` stores a value that reads back as `global.gift_tech_ordinary^0` and works in `has_tech = var:` and `is_in_array`. Fallback: store the integer index of the token in `global.technology`, found by one scan with `check_variable = { entry = token:x }`.
3. `set_temp_variable_to_random` with `min = 0`, `max = 5`, `integer = yes`: tally at least 2,000 draws. If the values are 0 to 4, use `max = pool size`. If they are 0 to 5, use `max = pool size - 1`. Keep the clamp either way.
4. `meta_trigger` and `meta_effect` dispatch to `gift_tech_provider_999_can_receive` and `gift_tech_provider_999_grant` defined in a scratch file outside the repository. Fallback: one dispatcher with an `if/else_if` per provider id.
5. `registry_full` at `max_registered`, and a draw loop with 363 plus 500 entries finishes with no iteration-cap line in the game logs.

### Acceptance test

Run with `hoi4.mechanic_test` where available. Otherwise use the source checks and a console run on a live country.

1. Generator check: the ordinary data effect holds 363 tokens that equal the rule output over the installed files, with no duplicates, no `sp_*`, no token from a mod file, and none of `nukes`, `rocket_engines`, `jet_fighter1`, `radio_detection`, `isotope_separation_centrifugal`.
2. Source check: every owner provider id used in a registrar has a `gift_tech_provider_<id>_can_receive` trigger and, for package and callback profiles, a `gift_tech_provider_<id>_grant` effect. No `<=`, `>=` or unary minus appears. Every `constant:gift_tech_*` key used exists.
3. Fresh 1936 country, target 10, repeated over many seeds: every granted token is in the ordinary list, none was already researched, no token repeats in one run, no popup appears, and the receipt count equals `gift_tech_granted_count`.
4. Branch safety: a country with `dispersed_industry` never receives a `concentrated_industry*` node, and the reverse. A country with neither never ends a run holding nodes from both branches. The same holds for `flexible_line` and `streamlined_line`. `tech_signal_company` is never granted without `radio` and `motorised_infantry`.
5. Pool exhaustion: a country that owns all but two ordinary nodes receives at most two at target 10, with no error and a correct receipt. The test country receives none and the transaction still ends.
6. Registered path with scratch provider 999: excluded when `gift_tech_include_registered` is 0, drawn when 1. A false `can_receive` means no grant and no slot cost. A package extra appears in the receipt and later leaves the pool without a slot. A repeated registration returns `duplicate_same_provider`, and a second provider registering the same token returns `duplicate_other_provider`.
7. Independence and persistence: two countries in one firing can receive the same token. Receipts, `global.gift_tech_sequence` and `gift_tech_registered_history` survive save and reload. A second `gift_tech_run_world_transaction` rewrites receipts only in current recipients.
8. Performance: the Evolution III call over every country finishes in one tick and adds no daily, weekly or monthly hook.

### For the maintainer

These are design or canon questions. None blocks the shared system, which works with an empty registered pool.

1. Which Event 16 technologies are registered as provider 16. Recommended answer: register only the seven operational families (`family.portal` through `family.temporal`) through `owner_callback` and `chaosx_grant_custom_operational_technology`, because that API is idempotent, grants no project history and never marks Event 16 fired (`common/scripted_effects/016_brilliant_scientist_custom_technology_api_effects.md`). Leave the eleven upgrades and the four exclusive controls unregistered, because their route exclusivity is a lifecycle choice. Leave Event 25 unregistered until its owner decides, which keeps Borrowed Future blocked under the existing two-provider rule (`quality/054_gift_from_scientists_acceptance_criteria.md:122`).
2. The two open Event 54 and Event 60 questions under Open questions above. The contract implements the recommended answers by default: equal random draws from the full safe pool, and no provenance protection for gifted nodes beyond the latest receipt. The data model supports either answer without a change.
3. The Scientific Research cluster member order between Event 60 rollback and Event 54 grants (`part_5:98-107`). Recommended answer: keep the framework order and evaluate Event 54 state at its own transaction start, so the observer never reorders a firing.
4. Whether Event 66 may ever register technology providers. Recommended answer: no. Event 66 stays a reader of `gift_tech_lookup_provider`, because its own spec states that it grants no technology.
