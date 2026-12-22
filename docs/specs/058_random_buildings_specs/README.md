# Event 58 Random Buildings specification package

This package contains the source planning handoff for Event 58, Random Buildings.

The installed package is `docs/specs/058_random_buildings_specs/`.

## Design authority and current workflow

The package attributes its premise to the supplied user brief.
The original user message and claim-level acceptance record are not reproduced here, so approval of expanded mechanics remains unresolved until the implementation owner records the supporting user decision or parent acceptance.
Historical planning reviews, catalog snapshots, and package status labels do not establish approval or current implementation.
Use current [AGENTS.md](../../../AGENTS.md), [event guidance](../../../.claude/skills/chaos-redux-events/SKILL.md), [asset guidance](../../../.claude/skills/chaos-redux-event-assets/SKILL.md), and [subagent guidance](../../../.claude/skills/chaos-redux-subagents/SKILL.md) for execution.
The source design remains in the files listed below.

## Package map

- `PACKAGE_MANIFEST.md` records extraction, file sizes, line counts, hashes, and the goal-prompt length.
- `specs/058_random_buildings_spec_part_1_core.md` defines the event identity, global transaction, evolution stacking, player flow, cluster role, and Chaos treatment.
- `specs/058_random_buildings_spec_part_2_state_layers.md` defines the baseline and Evolution I state-building pools, weighting safeguards, provider ownership, and special-building initialization.
- `specs/058_random_buildings_spec_part_3_provincial_exceptional.md` defines Evolution II province packages and Evolution III exceptional construction.
- `specs/058_random_buildings_spec_part_4_integration_presentation_balance.md` defines reporting, event-log coverage, multiplayer behavior, system connections, future integration, tuning, and catalog alignment.
- `specs/058_random_buildings_spec_part_5_achievements.md` defines the achievement set and tracking intent.
- `quality/058_random_buildings_probability_scenarios.md` defines the weighted-selection scenarios that must be audited before and after implementation.
- `quality/058_random_buildings_acceptance_matrix.md` defines implementation and live-test acceptance cases.
- `quality/058_random_buildings_improvement_loop_closure.md` records the final depth and anti-bloat review.
- `research/058_random_buildings_source_audit.md` records the supplied sources, catalog discrepancy, and environment limitations.
- `prompts/` contains the asset, achievement, registry, probability, repository exploration, localisation, spreadsheet, completion-audit, improvement-loop, coding, and goal prompts.

## Source-of-truth decision

The user brief is the design authority for Event 58. The supplied event catalog export still assigns ID 58 to the older concept `The Industrial Complex`. That export is stale for this event and must not be blended with Random Buildings. Implementation must update the authoritative XLSX workbook and regenerate the CSV exports.

## Event scope

Random Buildings is a Minor Repeatable global event at Chaos level 1. It belongs to the Positive Economy cluster as a Medium-severity member. Every firing attempts a baseline state-level construction in every world state. Enabled evolutions add their own layers without replacing earlier layers.

The event owns selection, placement dispatch, transaction reporting, event-log coverage, achievement tracking, and its one report image. Every registered special building or facility keeps its original owner system, mechanics, assets, lifecycle, responsibility rules, and cleanup.

## Planning status

The specification is complete as a design package. It is not an implementation claim. Exact Clausewitz syntax, live registry identifiers, vanilla building database behavior, railway graph operations, supply-hub placement, facility APIs, and final weights remain implementation evidence gates because those references were unavailable in the original planning environment. Current routes and sources must be discovered again during implementation.

## Open questions

- `unresolved`: remove extermination camps from the Evolution I extreme band. Recommendation: remove them. Camp and genocide paths in Chaos Redux develop from a government's political decisions and camp construction, and a random worldwide construction result cannot respect those conditions even as an empty site. Concentration camps stay in the restricted band as dormant sites only.

## Changelog

### 2026-10-10 spec audit

- A randomly placed concentration camp always arrives as an empty, dormant site with no responsible actor; responsibility begins only if the controller puts it into use through the camp owner's decisions, and the controller can demolish it instead. This prevents the event from assigning atrocity responsibility to a government that never chose it and gives the result a real decision.
- Subagent instructions use the Claude-first wording.

## Tooling as of 19 December 2026

- Pictures and icons come from the hoi4-imagegen MCP, which plans, generates, processes, validates, previews, reviews and installs each asset by family: event picture, news picture, achievement icons.
- Events and the ordinary decision surface are checked with HOI4 Agent Tools event and GUI renders plus script validation on every changed script file.
- Scenario and mechanic tests replace manual playtests for the acceptance items in `quality/058_random_buildings_acceptance_matrix.md`, and the weighted scenarios in `quality/058_random_buildings_probability_scenarios.md` are run through the HOI4 probability analyzer, covering firing and targeting, evolution transitions, AI choices, Chaos and cluster registration, and cleanup.
- The spec has no custom units, so the 3D pipeline and unit counters are not used.

## Shared system implementation contract (release lead, 19 December 2026)

Status: accepted by release lead (technical, delegated by the coordinator on 19 Dec 2026).
Scope: the global state-level building-grant ledger that Event 58 builds on 24 Dec (the batch 1 row of `docs/plans/release_plan_2027_01.md`) and that Events 55, 64 and 66 call.
This section settles technical points only.
Design and canon points are listed at the end under "For the maintainer".
Line citations are `path:line` against the working tree of 19 Dec 2026.
`GAME` is `C:/Program Files (x86)/Steam/steamapps/common/Hearts of Iron IV`.
The HOI4 Agent Tools MCP was unavailable, so every engine claim below rests on the installed documentation and vanilla files read directly.
Claims marked [test] are not provable from source and are the first acceptance checks.

### Findings: where spec and code disagree

1. The specs do not define a ledger.
   Event 58 keeps only a temporary transaction ledger (`specs/058_random_buildings_spec_part_4_integration_presentation_balance.md:5`) and forbids "a permanent per-state history of every ordinary infrastructure or air-base level" (same file, line 24).
   Event 55 reconciles by comparing the physical state at its next checkpoint (`055_the_great_infrastructure_project_specs/specs/055_the_great_infrastructure_project_spec_part_3_project_lifecycle.md:206-223`).
   Event 64 only reads levels and keeps its history to its own changes (`064_border_fortifications_specs/specs/064_border_fortifications_spec_part_4_chaos_clusters_and_connections.md:298-304`, `matrices/acceptance_criteria.md:523`).
   Event 66's "deduplication family" (`066_abundance_specs/specs/066_abundance_spec_part_2_dynamic_value_space.md:34`) spreads card diversity and says nothing about grants already made.
   Decision: build the ledger as bounded cumulative counters per state, building type and source, plus one last-grant marker per state and type.
   It holds no per-level history, so it stays inside the Event 58 line at `part_4:24`, and it gives 55, 64 and 66 the "grants since" fact their specs need without any of them reading another event's internals.
   A constant switch (`building_grant_limits.record_enabled`) turns recording off, which is the reversible route if the maintainer rejects it (see "For the maintainer", item 1).
2. The spec freezes the world state list per transaction (`part_1_core.md:25-27`).
   HOI4 has no effect that creates or splits a state (no `create_state` or `split_state` in `GAME/documentation/effects_documentation.md`), so every `every_state` pass sees the same membership.
   Decision: no frozen array.
   Each layer iterates `every_state`, and the transaction counts processed states for the report.
   This also removes the 1,000-iteration cap on `for_each_scope_loop` over an array of about 1,100 ids (`CLAUDE.md:165`, `.claude/skills/chaos-redux-map-states/SKILL.md` unverified points).
   Whether scope iterators have their own cap is undocumented (`.claude/skills/chaos-redux-map-states/references/state-triggers-and-iteration.md`, "Loop cap"), so acceptance check A9 counts processed states.
   If it counts 1,000, the fallback is `every_country` with `every_owned_state` inside, which covers every state in groups far below the cap.
3. The legacy stubs contradict the spec.
   `events/058_free_civs.txt:36-48` fans out `every_country`, calls `add_extra_state_shared_building_slots = 1` and adds `industrial_complex` to every owned state.
   The spec forbids inventing slots and replacing the result (`part_1_core.md:47`, `part_2_state_layers.md:42`).
   `events/055_great_infrastructure_project.txt:35-52` adds infrastructure level 5 to every owned state of a random country, and is replaced by the Event 55 implementation.
   Lane B replaces the Event 58 stub and never copies its slot grant.
4. `need_detection` is a map crash on state-level buildings (`.claude/skills/chaos-redux-map-states/SKILL.md:77`, `common/buildings/chaosx_buildings.txt:128`).
   The ledger never defines or edits a building definition.
   Its allow-lists contain only buildings that already exist, so no new `need_detection` is introduced.

### Data shape

The ledger is state variables, sparse and created on first grant.
There is no global array, no per-grant row, no flag and no on action.
Variable names are written through `meta_effect` with the building token (`[?building_grant_type.GetTokenKey]`, precedent `common/scripted_effects/013_natural_disasters_effects.txt:5003`) and the source id formatted as `[?building_grant_source|0]`.

| State variable | Meaning | Written by |
| --- | --- | --- |
| `building_grant_levels_all_<type>` | Cumulative levels recorded for the type, every source | `record_state_building_grant` |
| `building_grant_levels_<source>_<type>` | Cumulative levels recorded for the type by one source id (`55`, `58`, `64`, `66`) | `record_state_building_grant` |
| `building_grant_last_source_<type>` | Source id of the most recent record for the type | `record_state_building_grant` |
| `building_grant_last_date_<type>` | `global.date` of the most recent record for the type | `record_state_building_grant` |

Example names: `building_grant_levels_58_infrastructure`, `building_grant_levels_all_air_base`, `building_grant_last_date_bunker`.
An absent variable reads as zero, so no initialization pass and no upgrade step exists.

What a record means:

- A record is the measured level change a source caused, never the requested amount. The measurement is `building_level@<type>` after minus before (`GAME/documentation/dynamic_variables_documentation.md:1108`).
- Counters only grow. Later damage, demolition or capture does not subtract, because the ledger answers "was this granted", and the physical question "is it there" belongs to `building_level` and `non_damaged_building_level` (`dynamic_variables_documentation.md:1146`).
- The date and source markers carry the most recent record per type only. Older records are not kept. This is the bound that keeps the ledger from becoming a per-state history.
- Size bound: at most `states x types x (sources + 3)` variables, and in practice one baseline type per state per firing. Event 58 reads no per-state counters for its report, which uses its own temporary transaction ledger.

Save and load: state variables are saved with the state, so the ledger needs no persistence code [test A4 confirms after save and reload].
Owner change: variables belong to the state scope and travel with the state through `transfer_state_to` and liberation, matching the spec that results follow the state (`part_1_core.md:49-56`).
The ledger stores no country, so a tag that disappears leaves no dangling reference.
Attribution of a result to a country is the caller's own transaction fact (Event 58 uses the controller at transaction start).
Cleanup owner: the lane B ledger files own every variable.
Callers never write them and never read them by name.
The only deletion is `clear_state_building_grant` for one state and type, used by tests and by a source's own reset.
There is no world sweep, because it would be a whole-world iteration that `CLAUDE.md:142` reserves for explicit permission.

### Grant rules

Placeable types (`building_grant_type_is_placeable`), granted natively by `grant_state_building`:
`infrastructure` (state_max 5), `air_base` (10), `anti_air_building` (5), `radar_station` (6), and the shared-slot `arms_factory`, `industrial_complex`, `dockyard`, `synthetic_refinery`, `fuel_silo` (`GAME/common/buildings/00_buildings.txt:34-52, 55-97, 226-300, 303-316`).
`dockyard` also requires `is_coastal` (`GAME/documentation/triggers_documentation.md:5421`); whether lake coasts count as coastal is [test A8], and the Event 58 spec's lake rule (`part_2_state_layers.md`, dockyard row) stays Event 58's candidate trigger on top.

Owner-managed and provincial types are recordable only (`building_grant_type_is_recordable`).
The owner places them through its own adapter and the caller records the measured result:
- Shared-slot owner buildings: `stronghold_network`, `mega_gun_emplacement`, `rocket_site`, `nuclear_reactor`, `nuclear_reactor_heavy_water`, `commercial_nuclear_reactor`, `energy_infrastructure`, `industrial_infrastructure` (`00_buildings.txt:201-224, 318-356, 403-500, 713-753`).
- Province buildings, where the level lives on a province inside the state and the cap is `province_max`: `supply_node`, `naval_base`, `naval_facility`, `naval_supply_hub`, `naval_headquarters`, `bunker`, `coastal_bunker`, `nuclear_facility`, `air_facility`, `land_facility`, `dam`, `dam_mountain`, `cataract_dam_mountain`, `canal_kiel`, `canal_panama` (`00_buildings.txt:98-200, 357-400, 501-710`). `rail_way` is never recorded here, because it is built only with `build_railway` and its level is per link (`.claude/skills/chaos-redux-map-states/SKILL.md:79`).
- Chaos Redux buildings: `biowarfare_facility`, `cw_facility`, `concentration_camp`, `extermination_camp`, `concentration_camp_site`, `extermination_camp_site`, `gulag_labor_camp_network` (`common/buildings/chaosx_buildings.txt:46-254`). Camps are placed only by the camp owner's adapter, never by `grant_state_building` (`part_4_integration_presentation_balance.md:222`, `part_2_state_layers.md:126`).
- A building type added later joins both allow-lists in the same change as its definition.

Capacity and clamping, per level, inside `grant_state_building`:

1. Every level is a separate step in a bounded `for_loop_effect` (at most `building_grant_limits.max_levels_per_call` iterations, far below 1,000; `GAME/documentation/effects_documentation.md:4313`).
2. Each step runs only when `free_building_slots = { building = <type> size > 0 include_constructions = yes }` holds, with `include_locked = no` added for shared-slot types only (`triggers_documentation.md:2936-2950`, precedent `common/scripted_effects/034_industrial_boom_action_effects.txt:667`).
   `include_constructions = yes` counts queued construction as occupied, so an instant grant cannot overflow a slot another queue will fill.
3. The step then runs `add_building_construction = { type = <type> level = 1 instant_build = yes }` in state scope (`effects_documentation.md:840`; the effect does nothing in country scope, `.claude/skills/chaos-redux-map-states/references/runtime-state-effects.md`).
4. The recorded amount is the measured delta, never the request. The engine already refuses levels above the maximum (`runtime-state-effects.md`, scope and quirks), so the slot check and the measurement agree or the measurement wins.
5. The helper never calls `add_extra_state_shared_building_slots`, never removes or replaces a building, and never raises a maximum level. The shared-slot rule in `part_2_state_layers.md:42` is therefore enforced by omission.
6. Technology gates are bypassed by the native effect (`runtime-state-effects.md:39`). A provider that needs a technology checks it before calling.
7. A rejected call, a call with no room and a call with an unregistered source or type write no variable. The only partial case is a clamped grant, which records exactly the levels that were built.

Because the helper only records after the measured mutation, the atomic placement rule (`part_2_state_layers.md:50-58`) holds without rollback: either no level was added and no row exists, or the levels exist and the row matches them.

### Entry points

All names are snake_case with no event prefix, because three events share them. Their files carry the `058_` prefix because Event 58 owns the implementation.
Effects and triggers use caller-set temporary variables and are documented in one section of `common/scripted_effects/chaosx_dynamic_effects.md` (`CLAUDE.md:161`), with a row in its `owner_owned_apis` table pointing to the files below.
Temporary variables have no scope prefix.
Preinitialize every output the caller reads after the call (`.claude/skills/chaos-redux-map-states/references/state-ledgers.md`, "Scope and temporary-variable rules").

Files lane B creates:

| File | Content |
| --- | --- |
| `common/scripted_effects/058_building_grant_ledger_effects.txt` | The five effects, with an overview block at the top (`CLAUDE.md:211`) and private helpers prefixed `building_grant_step_` |
| `common/scripted_triggers/058_building_grant_ledger_triggers.txt` | The seven triggers |
| `common/script_constants/058_building_grant_ledger_constants.txt` | Constants below |
| `common/scripted_effects/chaosx_dynamic_effects.md` | New `## building_grant_ledger` section, table-of-contents line and `owner_owned_apis` row |
| `docs/systems/building_grant_ledger.md` | Mechanic document: what it does, step by step, interaction with 55, 58, 64 and 66, future extensions. It lists no icons, because the ledger has no sprite or localisation |
| `docs/events/058_random_buildings/` | Event 58 documentation (event, evolutions, special providers), outside this contract |

Event 58 root files follow `chaosx.nr58` and replace `events/058_free_civs.txt`; they are outside this contract.

Effects (scope STATE, all wrapped by the caller in `hidden_effect` when called from an option):

| Effect | Inputs (temporary variables) | Outputs (preinitialized by the caller to 0) | Side effects |
| --- | --- | --- | --- |
| `grant_state_building` | `building_grant_source` (id), `building_grant_type` (`token:<building>`), `building_grant_levels` (1 to max) | `building_grant_applied`, `building_grant_result` | Builds up to the requested levels natively, then calls `record_state_building_grant` with the measured amount |
| `record_state_building_grant` | `building_grant_source`, `building_grant_type`, `building_grant_applied` (measured, above 0) | none | Writes the four variable families. Ignores a non-positive amount, an unregistered source, an unrecordable type and `record_enabled` of 0 |
| `read_state_building_level` | `building_grant_type` | `building_grant_level_now` | Reads `building_level@<type>` and mutates nothing |
| `read_state_building_grant` | `building_grant_type`, `building_grant_source` (0 reads the all-source total) | `building_grant_levels_read`, `building_grant_last_source_read`, `building_grant_last_date_read` | Reads only |
| `clear_state_building_grant` | `building_grant_type` | none | Clears the all-source total, each registered source counter and both last markers for the type in this state |

`building_grant_result` takes `constant:building_grant_result.*`: `invalid_input` (0, nothing changed), `granted` (1, all requested levels built), `clamped` (2, fewer built), `no_room` (3, valid request, zero built), `rejected_type` (4, type not placeable).
Callers branch on `building_grant_applied` and `building_grant_result`, never on the request.

Triggers (scope STATE unless noted; inputs are temporary variables; no outputs):

| Trigger | True when |
| --- | --- |
| `building_grant_source_is_registered` (any scope) | `building_grant_source` equals one of the four source constants |
| `building_grant_type_is_placeable` (any scope) | `building_grant_type` is on the placeable list |
| `building_grant_type_is_shared_slot` (any scope) | the type is a shared-slot building, which selects `include_locked = no` |
| `building_grant_type_is_recordable` (any scope) | the type is placeable or on the owner-managed, provincial or Chaos Redux list |
| `state_can_receive_building_grant` | the type is placeable, `building_grant_levels` is at least 1, the dockyard coast rule holds and at least one free slot exists. Event 58 uses it as its capacity and validity check, and `grant_state_building` uses the same trigger per level, so the two never disagree |
| `state_has_building_grant` | the all-source counter for the type is above 0, or the named source's counter when `building_grant_source` is above 0 |
| `state_building_granted_since` | the last-record date for the type is on or after `building_grant_since_date`. It uses `compare = greater_than_or_equals`, which is necessary here because grants and the window start can share one `global.date` value (`CLAUDE.md:135-136`) |

Variable-name composition uses `meta_effect` and `meta_trigger` with `text = { ... }` (`effects_documentation.md:4834`, `triggers_documentation.md:6482`; `CLAUDE.md:158`).
One shared-slot trigger decides which of two meta texts runs, so `include_locked` is never passed for a non-shared building.

### Constants

File `common/script_constants/058_building_grant_ledger_constants.txt`, every category with `schema = { any_key = yes data = int }` as in `common/script_constants/civilian_transfer_constants.txt`:

| Constant | Value | Use |
| --- | --- | --- |
| `constant:building_grant_source.event_55` | 55 | Event 55 projects |
| `constant:building_grant_source.event_58` | 58 | Event 58 construction waves |
| `constant:building_grant_source.event_64` | 64 | Event 64 fortifications |
| `constant:building_grant_source.event_66` | 66 | Event 66 abundance applications |
| `constant:building_grant_result.invalid_input` | 0 | see Entry points |
| `constant:building_grant_result.granted` | 1 | |
| `constant:building_grant_result.clamped` | 2 | |
| `constant:building_grant_result.no_room` | 3 | |
| `constant:building_grant_result.rejected_type` | 4 | |
| `constant:building_grant_limits.max_levels_per_call` | 20 | Largest vanilla `state_max` of a placeable type (factories, `00_buildings.txt:64`); also bounds the per-call loop |
| `constant:building_grant_limits.min_levels_per_call` | 1 | Lower request bound |
| `constant:building_grant_limits.record_enabled` | 1 | 0 stops all writes; reads then return 0 and false |

Adding a source later means one new `event_<id>` key and one line in `building_grant_source_is_registered`.
Fields that reject constants (the `days =` family) take a variable first, as `CLAUDE.md:145` prescribes.

### Calls from Events 55, 58, 64 and 66

Event 58, inside its per-state roll (state scope in `every_state`), after its own candidate selection and `state_can_receive_building_grant`:

```txt
set_temp_variable = { building_grant_source = constant:building_grant_source.event_58 }
set_temp_variable = { building_grant_type = token:infrastructure }
set_temp_variable = { building_grant_levels = 1 }
set_temp_variable = { building_grant_applied = 0 }
set_temp_variable = { building_grant_result = constant:building_grant_result.invalid_input }
grant_state_building = yes
```

Owner adapters (reactor, rocket site, camp) place through their own effect and then call `record_state_building_grant` with the measured amount, exactly as Event 64 does below.
Provider callbacks, uniqueness and responsibility stay with the owner (`part_2_state_layers.md:6-30`).

Event 55, for each state of a stored route.
At authorization it snapshots the outside total, and at each checkpoint it subtracts the snapshot to learn what other sources built, so replaying a grant notice credits nothing twice (`part_3_project_lifecycle.md:223`):

```txt
# authorization, state scope
set_temp_variable = { building_grant_type = token:infrastructure }
set_temp_variable = { building_grant_source = 0 }
set_temp_variable = { building_grant_levels_read = 0 }
read_state_building_grant = yes
set_variable = { project_grant_snapshot = building_grant_levels_read }
# checkpoint: outside levels = all sources minus Event 55's own counter, minus the snapshot
read_state_building_grant = yes
set_temp_variable = { project_outside_levels = building_grant_levels_read }
subtract_from_temp_variable = { project_outside_levels = project_grant_snapshot }
# Event 55's own placement, source id event_55
grant_state_building = yes
```

The physical test in the spec (same state, same item, required level, usable condition) stays Event 55's; the ledger only tells it that something other than itself was recorded.
Event 55's own grants use `building_grant_source.event_55`, and it subtracts its own counter from the all-source total before comparing, so its own grants never read as outside work.

Event 64 records fortifications it builds by its own province-level routine:

```txt
set_temp_variable = { building_grant_type = token:bunker }
set_temp_variable = { building_grant_level_now = 0 }
read_state_building_level = yes
set_temp_variable = { building_grant_level_before = building_grant_level_now }
# ... Event 64 placement ...
read_state_building_level = yes
set_temp_variable = { building_grant_applied = building_grant_level_now }
subtract_from_temp_variable = { building_grant_applied = building_grant_level_before }
set_temp_variable = { building_grant_source = constant:building_grant_source.event_64 }
record_state_building_grant = yes
```

This meets `part_4:300-304`: the same level is never tagged to two events, because each event's counter holds only what it measured itself, and Event 64's history reads its own counter.
Whether `building_level@bunker` sums province levels in state scope is [test A6]. If it does not, Event 64 sums its own province placements and passes that as `building_grant_applied`.

Event 66, asking "already provided".
A building-family candidate for state S and type T is dropped when any source recorded T in S since the card was opened, and its application receipt stores the measured amount:

```txt
# enumeration (read-only, state scope)
set_temp_variable = { building_grant_type = token:air_base }
set_temp_variable = { building_grant_since_date = var:card_opened_date }
if = {
	limit = { state_building_granted_since = yes }
	# candidate invalid: already provided
}
# application
set_temp_variable = { building_grant_source = constant:building_grant_source.event_66 }
set_temp_variable = { building_grant_levels = 1 }
set_temp_variable = { building_grant_applied = 0 }
set_temp_variable = { building_grant_result = constant:building_grant_result.invalid_input }
grant_state_building = yes
```

Event 66 treats `building_grant_result` other than `granted` as a partial application, matching its spec that a partial application fails the attempt (`066_abundance_specs/prompts/066_abundance_achievement_prompt.md:69`).
Enumeration never mutates, which keeps it read-only per `066_abundance_spec_part_2_dynamic_value_space.md` (Enumeration).

### CXT registration

No test-country registration is added for the ledger.
`CLAUDE.md:207` requires a package-owned setup effect and hidden-idea carrier for a land sub-unit, concrete equipment, special project, special facility, doctrine or general system, and `docs/testing/chaosx_test_country.md:311, 342` defines "general system" as a package that applies direct effects such as `set_building_level`, doctrine completion or system bootstrap for the test country.
The ledger has no player-facing content, grants nothing, defines no building and bootstraps no state.
The special facilities Event 58 can place keep their own CXT packages with their owners.
If the maintainer reads the rule more widely, the carrier is `building_grant_ledger_cxt` with setup effect `building_grant_ledger_cxt_apply`, which would only record a flag, and no gameplay file needs to change.

### Acceptance test

`hoi4.mechanic_test` is unavailable.
Lane B runs these as a source check first and as a live check by the user afterwards.
No check below expects a visible game text, since the ledger has none.

| ID | Case | Expected |
| --- | --- | --- |
| A1 | Request 4 levels of `infrastructure` in a state at level 3 | applied 2, result `clamped`, `building_grant_levels_58_infrastructure` and the `all` counter equal 2 |
| A2 | `industrial_complex` in a state with zero free shared slots | applied 0, result `no_room`, no variable written, `add_extra_state_shared_building_slots` is absent from the source |
| A3 | Two grants of 1 level in one state | counters reach 2, `last_date` is the second grant, `last_source` is the second caller |
| A4 | `transfer_state_to` another country, then save and reload | counters and markers unchanged |
| A5 | `grant_state_building` with `token:nuclear_reactor` | result `rejected_type`, nothing written; `record_state_building_grant` with the same token accepts it |
| A6 | `bunker` snapshot, native placement, snapshot | measured delta equals the placed levels, or Event 64 falls back to its own count as above |
| A7 | `state_building_granted_since` with a date before and after a grant | true then false |
| A8 | `dockyard` in an inland state and in a lake-coast state | rejected in the inland state; the lake-coast result is recorded |
| A9 | Event 58 baseline iterates `every_state` | processed-state count equals the world's state count, which is above 1,000 in vanilla, or the `every_country` fallback is applied |
| A10 | `record_enabled` set to 0 | no write, reads return 0 and false |

Static check: run `python -B .tools/check.py quick` on every changed script file and verify that no `<=`, `>=` or `@`-scoped constant crosses a file.
Source review of the engine behaviours marked [test] is not engine validation.

### Risks lane B tests first

1. `free_building_slots` with `include_constructions = yes` on a non-shared type such as `infrastructure`, and its `size > 0` meaning (the documentation shows both options, `triggers_documentation.md:2936-2950`).
   If it misbehaves, the measured-delta rule still keeps the ledger correct, and only the pre-check is lost.
2. State-scope `building_level@<province building>` summing province levels (A6).
3. Single-tick cost of one `every_state` pass over about 1,100 states that run a candidate roll and a `meta_effect` each, and the 1,000 cap on scope iterators (A9).
4. Variable-name composition through `meta_effect` with a numeric source id, which is the one construct with no direct precedent in this repository. If `[?building_grant_source|0]` does not format as an integer, key the per-source counter by a fixed word per source (`event_58`) selected from the constant name.

### For the maintainer

1. Persistent per-state counters against the Event 58 line that bans a permanent per-state history (`part_4:24`).
   Recommendation: accept the bounded counters.
   They hold cumulative levels per type and source and one last-record marker, not per-level history, and Events 55, 64 and 66 cannot meet their reconciliation, own-history and "already provided" requirements from the physical state alone.
   If the answer is no, set `record_enabled` to 0: Event 55 then uses only its physical comparison, Event 64 keeps its own counters, and Event 66 loses the cross-event dedupe but keeps its own receipts.
2. The existing open question on extermination camps in the Evolution I extreme band (README "Open questions") is unchanged by this contract.
