# Event 138: The Kingdom of the Mountains

This package specifies Event 138 for the maintainer.
All design below is a proposal and is recorded as `unresolved` until the maintainer accepts it, per `CLAUDE.md` Specs and Plans.
The only locked item is the catalog premise.
Nothing here has been implemented or run.

## Identity

| Field | Value |
| --- | --- |
| E138-S001 [locked] Event ID and name | 138, The Kingdom of the Mountains. Basis: catalog row 138 |
| E138-S002 [derived] Catalog idea | A mountain and hill country forms the Mountain Republic and claims every matching state |
| E138-S003 [open] Type | Proposed Minor Fire-Once. A country is founded once per campaign. Unresolved |
| E138-S004 [open] Chaos level | Proposed 2, Gathering Storm. Unresolved |
| E138-S005 [open] Cluster | Proposed Formables, High severity. Unresolved |
| E138-S006 [derived] Catalog status | Unavailable, with blank Type, Chaos and cluster fields in the current export |
| E138-S007 [derived] Evolutions | Three proposed at Chaos 400, 600 and 800 |
| E138-S008 [derived] Country tag | `MRP`. `MTR` collides with two installed mods, so the tag was settled by the collision audit in Technical decisions item 1 |

## Design in one paragraph

A country whose states are mostly mountain or hill terrain turns into the Mountain Republic and claims every such state in the world.
Terrain is classified offline from the vanilla province data because the engine cannot test it per state.
The Republic reaches its claims by war, by the Compact that willing hosts accept for equipment and guarantees, or by funded networks that raise the mood of a state until it can vote to join.
It cannot be pushed out of the mountains and it is weak outside them.
Evolutions seed the networks, offer a crown or a federal charter and finally invite whole mountain countries into a union, and a Republic that holds most of the world's peaks receives the Roof of the World, which is meant to be overpowered.

## Read the design

| File | What it defines |
| --- | --- |
| [Part 1](138_the_kingdom_of_the_mountains_spec_part_1_core_and_targeting.md) | Highland classification, founder selection, founding and claims |
| [Part 2](138_the_kingdom_of_the_mountains_spec_part_2_mechanics_and_values.md) | Peaks Doctrine, the three roads, Allegiance, Compact, plebiscite, Roof of the World and constants |
| [Part 3](138_the_kingdom_of_the_mountains_spec_part_3_country_package_and_focus_tree.md) | Country package and the five-lane Highland focus tree |
| [Part 4](138_the_kingdom_of_the_mountains_spec_part_4_evolutions_decisions_missions.md) | Three evolutions with both entry paths, decisions and missions |
| [Part 5](138_the_kingdom_of_the_mountains_spec_part_5_ai_and_balance.md) | Founder, host and invitee AI, scenarios and tempo checks |
| [Part 6](138_the_kingdom_of_the_mountains_spec_part_6_integrations_and_chaos.md) | Shared owners, Chaos map, log and cluster |
| [Part 7](138_the_kingdom_of_the_mountains_spec_part_7_presentation_and_achievements.md) | Text direction, asset inventory, portraits and four achievements |
| [Acceptance matrix](138_the_kingdom_of_the_mountains_acceptance_matrix.md) | Twenty-five planned cases with evidence class |

## Questions for the maintainer

- E138-S009 [settled] Country tag. Settled as `MRP`, see Technical decisions item 1.
- E138-S010 [settled] Narrow claim refresh hook. Settled as allowed, see Technical decisions item 3.
- E138-S011 [settled] Coordinator host reservation for Compact and plebiscite transfers. Settled as an event-owned check, see Technical decisions item 3.
- E138-S012 [settled] Terrain registry generator owner. Settled, see Technical decisions item 2.
- E138-S013 [open] Whether the coronation earns a super-event.
- E138-S014 [open] Type, Chaos level and cluster as listed under Identity.

## Technical decisions (release lead, 19 December 2026)

These entries settle only technical questions by reading the installed game and the repository source.
They do not change design, canon, tone, the oath, super-events or Chaos targets, which stay open above.

### 1. Country tag (E138-S008, E138-S009, E138-S038)

- Decision: the Mountain Republic tag is `MRP`. `MTR` is rejected.
- Evidence of the `MTR` collision: `MTR` is declared in `C:/Program Files (x86)/Steam/steamapps/workshop/content/394360/2265420196/common/country_tags/00_countries.txt` (Old World Blues, an approved reference mod) and in `.../2076426030/common/country_tags/kx_countries.txt`. The 2026-10-03 inventory `docs/plans/021_random_civil_war_plans/subagent_handoffs/event021_tag_pool_collision_inventory_2026-10-03.json` lists both (line 347 and the `MTR` duplicate entry at line 11436). `MTR` is free in vanilla (`common/country_tags/00_countries.txt`, `zz_dynamic_countries.txt`), in Kaiserreich `1521695605`, and in this repository (`common/country_tags/`, `common/countries/`, `history/countries/`, localisation, events, `docs/specs/shared_identifier_registry.md`), but the two installed mods are enough to reject it.
- Evidence that `MRP` is free: no match as a whole word in vanilla `common/country_tags`, `common/countries/cosmetic.txt`, `history/countries`, in Kaiserreich `1521695605`, in any of the 43 installed workshop roots under `common/country_tags`, in `../*/common/country_tags` of the local mods, in this repository's tag files, and `MRP` is absent from the union of the 2026-10-03 inventory and this repository's current tag files (1295 distinct tag ids).
- Why reversible: the tag is not yet declared anywhere. The implementing lane declares `MRP = "countries/..."` in a new `common/country_tags/138_kingdom_of_the_mountains_countries.txt` and renames in one place if a later audit finds a clash.
- Rule for the lane: rerun the same whole-word search over `common/country_tags` of every installed workshop root immediately before the declaration is written.
- Status: accepted by release lead (technical, delegated by the coordinator on 19 Dec 2026).

### 2. Highland registry generator owner (E138-S012, E138-S026, E138-S027)

- Decision: a maintained generator `.tools/events/build_event138_highland_registry.py`, registered in `.tools/sync/generators.json` beside `event016_catalog`, with `--check` (compare, write nothing) and `--write`. It is not a one-off script in `.tmp`.
- Outputs: `common/script_constants/138_highland_registry_constants.txt` (per state id, its class and mountain share as fixed point, plus the two thresholds read from `highland_registry.mountain_share` and `highland_registry.highland_share`) and the state trigger file `common/scripted_triggers/138_highland_registry_triggers.txt`, each carrying a generated-file header that names the generator.
- Inputs: the installed game's `map/definition.csv` (columns id, red, green, blue, type, coastal, terrain, continent) and the province lists of `history/states/*.txt`, located through `.tools/lib/game.py` (`game_dir`). A mod override of either file takes precedence if one is ever added. This repository has none today (`git ls-files history/states` is empty and `map/` holds only `buildings.txt`).
- Rule enforced: a state counts only its `land` provinces. Mountain state when mountain land provinces are at least `mountain_share` of them. Hill state when not a Mountain state and mountain plus hills land provinces are at least `highland_share`. States with no land province are skipped.
- Measured preview on the installed vanilla files, read-only: 1081 states with land provinces, 182 Mountain states and 121 Hill states, 303 matching states. The lane's output must reproduce these counts, or explain any difference caused by a game version change.
- Why a maintained tool: the rule is explicit (E138-S026), the inputs are known files, the result is independently checkable by `--check`, and the registry must be regenerated whenever the game version changes map or state data, as the 1.20.3 update commits show. `.tools/README.md` rule 4a allows a maintained tool for exactly this recurring case, and `events/build_event016_transit_state_catalog.py` is the precedent for an event-scoped generator with `--check` and `--write`.
- Who runs it: the lane implementing Event 138 on 29 December 2026 writes it, runs `--write`, commits the generated files with the tool, documents it in `.tools/README.md` under Event-scoped validators and generators, and adds one valid and one invalid fixture under `.tools/tests/` as the 4a rules require. Later game updates run `python .tools/sync/generators.py --check`.
- Why reversible: the only runtime surface is the generated constants and trigger, so replacing the generator changes no gameplay file.
- Status: accepted by release lead (technical, delegated by the coordinator on 19 Dec 2026).

### 3. Coordinator reservation and the claim refresh hook (E138-S010, E138-S011, E138-S047, E138-S048, E138-S073, E138-S182)

- Decision A: Compact and plebiscite transfers do not use the coordinator's host reservation effect. They use the event-owned host-survival check that the spec already states as the fallback, with the same protection order, and they read the coordinator only through its existing read-only triggers. The coordinator is not changed.
- Evidence: `liberation_release_reserve_host_state` and `liberation_release_select_and_reserve_host_state` (`common/scripted_effects/chaosx_liberation_release_effects.txt:254` and `:562`) require `is_liberation_release_plan_open` and write the plan's global host arrays (`global.liberation_plan_hosts`, `global.liberation_plan_host_protected_states`, `global.liberation_plan_host_original_capitals`), and they branch on Event 006 preselection and join context (`is_independence_wave_join_plan_context_active`, `independence_wave_host_preselection_reserving`). Using them for a transfer would need a new plan mode, owner and validators, which is a larger and less reversible change than a local check. `docs/systems/liberation_release_coordinator.md` (Future extensions) allows reuse only with a distinct owner and origin proven compatible.
- What the lane uses: `is_liberation_release_plan_active`, `is_liberation_release_current_reserved_state` and `is_liberation_release_current_protected_state` (`common/scripted_triggers/chaosx_liberation_release_triggers.txt:15`, `:128`, `:138`) so a transfer refuses any state in an open plan or any protected host state, which gives E138-S047 and E138-S073 their reservation behaviour.
- Decision B: the narrow claim refresh hook is allowed. It is an additive `on_state_control_changed` block in a new `common/on_actions/138_kingdom_of_the_mountains_on_actions.txt`. There is no engine hook for ownership alone, so the hook fires on the controller change that every ownership transfer also produces, and its first line returns unless the changed state is in the registry and the founding flag is set.
- Evidence: vanilla declares the hook at `C:/Program Files (x86)/Steam/steamapps/common/Hearts of Iron IV/common/on_actions/00_on_actions.txt:5206`. This repository already uses it narrowly in `common/on_actions/006_independence_wave_on_actions_registry.txt:24` (ROOT is the new controller, FROM the old controller, FROM.FROM the changed state, no world scan) and in `common/on_actions/010_death_on_actions.txt:16`. CLAUDE.md rule 8 restricts only the periodic all-country on actions, so this event hook does not need the explicit grant that rule requires for them.
- Rule for the lane: the hook must prove the owner changed (a controller change alone does not), must use the generated registry trigger from item 2 as its first test, and must call no iterator outside the changed state's two owners.
- Why reversible: removing the on action file and the helper effect restores the design that refreshes claims at the evolution entries, with no data to migrate.
- Status: accepted by release lead (technical, delegated by the coordinator on 19 Dec 2026).

## Tooling as of 19 December 2026

- E138-S015 [derived] The hoi4-imagegen MCP families apply as listed in part 7: flat flags in three sizes, two fictional portraits, focus icons at 94 by 86, idea icons at 64 by 64, decision icons at 32 by 32, decision category pictures, report and news event pictures, achievement triplets and the optional super-event picture and map mode glyphs.
- E138-S016 [derived] The two portraits are fictional leaders of a fictional polity and go to `chaosx_portrait_creator` through the generated route. No real person is portrayed.
- E138-S017 [derived] HOI4 Agent Tools renders apply to the focus tree through `hoi4.focus_render`, to the registry through `hoi4.map_inspect`, and to events and Event Details through `hoi4.event_render` and `hoi4.gui_render`.
- E138-S018 [derived] `hoi4.scenario_test` and `hoi4.mechanic_test` cover the founding, the three roads, the evolutions and the Chaos awards. `hoi4.probability_inspect` and `hoi4.probability_analyze` cover the founder pick and the host and invitee weights.
- E138-S019 [derived] No 3D unit, model or animation is needed because the vanilla mountaineers sub-unit and counter are used.
- E138-S020 [derived] The daily fire test covers the founding, a pulse and each evolution entry. No agent plays the game.
