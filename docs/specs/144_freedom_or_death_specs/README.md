# Event 144: Freedom or Death

This package specifies Event 144 for the maintainer.
All design below is a proposal and is recorded as `unresolved` until the maintainer accepts it, per `CLAUDE.md` Specs and Plans.
The only locked item is the catalog premise.
Nothing here has been implemented or run.

## Identity

| Field | Value |
| --- | --- |
| E144-S001 [locked] Event ID and name | 144, Freedom or Death. Basis: catalog row 144 |
| E144-S002 [derived] Catalog idea | Subjects across the world declare independence and form the National Liberation Front. Their former masters can accept the separation or fight the simultaneous wars |
| E144-S003 [open] Type | Proposed Major, because it is a world-scale shock that fires once. Unresolved |
| E144-S004 [open] Chaos level | Proposed 3, Rising Chaos. Unresolved |
| E144-S005 [open] Cluster | Proposed Liberations, cluster 2, High severity. Unresolved |
| E144-S006 [derived] Catalog status | Unavailable, with blank Type, Chaos and cluster fields in the current export |
| E144-S007 [derived] Evolutions | Three proposed at Chaos 600, 800 and 1000 |

## Design in one paragraph

On one day nearly every subject in the world is scored for Independence Pressure, and at least seventy percent of them declare and join the National Liberation Front.
Each overlord answers every declarer with Accept, Reform, Buy Out or Fight, and a war gate keeps the resulting wars simultaneous and still playable.
The event releases nothing by itself.
It goes through the Event 063 in-place release primitive under a Liberation Release Coordinator plan, and asks Event 006 for new-country releases in the second evolution.
The Front has one visible value, Solidarity, that rises with victories and falls with betrayals, and the last evolution adds the Death Clause and a Congress that makes the Front permanent.

## Read the design

| File | What it defines |
| --- | --- |
| [Part 1](144_freedom_or_death_spec_part_1_core_and_targeting.md) | Pool, Independence Pressure, who declares, the Front and its leader and the firing order |
| [Part 2](144_freedom_or_death_spec_part_2_settlement_front_and_values.md) | Posture, stances, outcomes, the war gate, the Front and every constant |
| [Part 3](144_freedom_or_death_spec_part_3_evolutions_decisions_missions.md) | Three evolutions with both entry paths, three decision categories and missions |
| [Part 4](144_freedom_or_death_spec_part_4_ai_and_balance.md) | Worked pressure examples, AI stances, scenarios and balance checks |
| [Part 5](144_freedom_or_death_spec_part_5_integrations_and_chaos.md) | Event 063, coordinator, Event 006, Pact rule, Chaos map and registration |
| [Part 6](144_freedom_or_death_spec_part_6_presentation_and_achievements.md) | Text direction, super-events, asset inventory and four achievements |
| [Acceptance matrix](144_freedom_or_death_acceptance_matrix.md) | Twenty-five planned cases with evidence class |

## Questions for the maintainer

- E144-S008 [open] Whether Pact members that declare should be Associates of the Front as proposed, or leave the Pact through the Pact owner and join the Front.
- E144-S009 [settled] Joint dispatcher third participant. Settled as a separate second plan, see Technical decisions item 1.
- E144-S010 [open] Whether the net-target Chaos compensation is wanted, since native independence awards would otherwise make a mass liberation reduce Chaos.
- E144-S011 [open] Whether human subjects may choose to Remain Loyal at a stability cost.
- E144-S012 [settled] Declaration floor. Settled at `constant:fod_pressure.floor_share = 0.7`, see Technical decisions item 2.
- E144-S013 [open] Type, Chaos level and cluster as listed under Identity.

## Technical decisions (release lead, 19 December 2026)

These entries settle only technical questions by reading the repository source.
They do not change design or canon, so the Pact members, Chaos compensation and human subject questions stay open above.

### 1. Joint dispatcher and the coordinator extension (E144-S009, E144-S147, E144-S148, E144-S149, E144-S150)

- Decision: the joint dispatcher does not take a third participant and is not changed. Event 144 opens its own coordinator plan, and the second evolution's Event 006 request is a separate standalone Event 006 plan opened after the Event 144 plan has committed.
- Evidence: the dispatcher `liberations_joint_prepare_and_execute_incident` (`common/scripted_effects/005_006_liberations_collision_effects.txt:1246`) and its helpers are written for exactly Event 005 and Event 006, and the owner contract in `liberation_release_validate_plan_contract` (`common/scripted_effects/chaosx_liberation_release_effects.txt:1035`) accepts the joint owner only when both `liberation_release_plan_includes_event5` and `liberation_release_plan_includes_event6` are set. A third participant would touch every owner test in the coordinator. A new plan can open once the previous one is committed, because `can_liberation_release_reset_plan` (`common/scripted_triggers/chaosx_liberation_release_triggers.txt:50`) accepts the idle, committed and aborted phases. E144-S150 already names this as the default.
- Finding the lane must act on: the existing validators cannot accept the country-rows-only plan that E144-S148 describes, because `liberation_release_validate_country_rows` (`chaosx_liberation_release_effects.txt:1264`) requires an anchor state, a primary host with the host-survival marks and a dormant or absent target tag for every row, and `liberation_release_country_arrays_are_aligned` (`chaosx_liberation_release_triggers.txt:192`) requires every country array to match in length.
- The additive change, made by the implementing lane inside the coordinator files only and never in Event 144's files, with every existing path left as it is:
  - `common/script_constants/chaosx_liberation_release_constants.txt`: add `liberation_plan_mode.in_place_release = 4`, `liberation_plan_owner.freedom_or_death = 144` and `liberation_origin.freedom_or_death = 144`.
  - `has_valid_liberation_release_call` (triggers `:60`): accept owner 144 only together with mode 4, and raise the upper mode bound to `in_place_release`.
  - `liberation_release_begin_plan` (effects `:127`): set a new global flag `liberation_release_plan_includes_event144` for owner 144, beside the existing Event 005 and Event 006 flags.
  - `liberation_release_validate_plan_contract` (effects `:1035`): add one owner branch for 144 with mode 4 and the new flag, excluding the Event 005 and Event 006 flags.
  - `liberation_release_country_arrays_are_aligned` (triggers `:192`): in mode 4 require only the owner, country and package arrays to match, since no anchor, host, group, territory or force row exists.
  - `liberation_release_validate_plan` (effects `:1558`): in mode 4 skip `liberation_release_validate_set_invariants`, `_validate_country_rows`, `_validate_state_rows` and `_validate_host_rows`, and call one new `liberation_release_validate_in_place_country_rows` that proves each row's country exists, is a subject, carries this plan's reservation marks and is not reserved by another plan.
  - New `liberation_release_add_in_place_country_reservation`, which writes the three country arrays and the reservation marks. `liberation_release_add_country_reservation` (`:664`) stays unchanged because it requires a dormant country, an anchor and a host.
  - `is_liberation_release_candidate_owner_allowed` (triggers `:80`) and `liberation_release_commit_plan` (effects `:2158`): add the owner 144 case and its terminal validation flag.
- Proof required of the lane: with empty state and host arrays, `liberation_release_recovery_snapshots_are_complete`, `liberation_release_locked_plan_is_valid` and `liberation_release_execution_matches_frozen_ownership` must evaluate true, which the lane shows with `hoi4.mechanic_test` and, if one is not vacuously true, adds a mode 4 branch to it. The existing Event 005, Event 006 and joint scenarios must keep passing unchanged, which is the compatibility proof of E144-S149.
- Why reversible: every change is a new enum value, a new branch guarded by mode 4 or owner 144, or a new effect. Removing mode 4 restores the coordinator exactly.
- Status: accepted by release lead (technical, delegated by the coordinator on 19 Dec 2026).

### 2. Declaration floor (E144-S012, E144-S031, E144-S117)

- Decision: keep the value 0.7 and name it `constant:fod_pressure.floor_share = 0.7` in `common/script_constants/144_freedom_or_death_constants.txt`, category `fod_pressure` with `schema = { any_key = yes data = fixed_point }`, the form used by `communism_spread_drift` in `common/script_constants/001_communism_spread_constants.txt:49`.
- Rounding rule: the required declaring count is the pool size multiplied by the floor share and rounded up, with the pool size at least `fod_pool.min_subjects`. A pool of five requires four, a pool of thirty requires twenty-one.
- Why 0.7: it equals the Solid band `fod_front.solid_min` of 70 and the charter mission's `fod_mission.charter_solidarity` of 70, so the world's declaring share and the Front's Solid threshold agree. The floor is only a minimum guarantee, because every member at or above `fod_pressure.declare_threshold` (50) declares first and the war gate (`fod_war_gate.max_wars` 4, `fod_war_gate.daily_cap` 6) already controls the speed and breadth of the resulting wars, so a floor above 0.7 would add playability risk without adding content.
- Test with a fixed fixture of thirty subjects, hard floor 20, threshold 50, floor share 0.7, so twenty-one are required. Fifteen members score 50 or more and declare by the threshold. The remaining fifteen score 49, 47, 44, 41, 38, 35, 33, 30, 28, 26, 24, 22, 21, 19 and 12.
  - Fires above the floor: 21 minus 15 gives six extensions, which are 49, 47, 44, 41, 38 and 35. The declaring set is exactly 21, which is 70 percent. The member at 33 and every lower member become Loyal Subjects. Nobody added is below 20.
  - Does not fire below the floor: change the fixture so the pool holds only fourteen members at 50 or more and the next seven are 29, 27, 25, 23, 21, 20 and 19. The seventh extension would be the member at 19, which is below the hard floor, so it is not added. The declaring set is 20, which is 66.7 percent, the member at 19 stays a Loyal Subject and the floor is deliberately not met. The member at 20 declares, because the rule excludes only pressure below 20.
  - Determinism: swapping the order of two members with the same pressure does not change the set, because the lower stable country identifier wins the tie (E144-S035).
- Why reversible: the value is one constant and the rounding is one local effect, so a later tuning pass changes one file. `hoi4.probability_analyze` with `analysis = sweep` (E144-S113) may retune it without changing any script.
- Status: accepted by release lead (technical, delegated by the coordinator on 19 Dec 2026).

## Tooling as of 19 December 2026

- E144-S014 [derived] The hoi4-imagegen MCP families apply as listed in part 6: one faction emblem, report and news event pictures, idea icons at 64 by 64, decision icons at 32 by 32, decision category pictures, achievement triplets and the optional super-event pictures and map mode glyphs. No flag, portrait, unit or focus family is needed.
- E144-S015 [derived] HOI4 Agent Tools renders apply to the overlord board event, the Event Details declarer list and the optional pressure map mode through `hoi4.event_render`, `hoi4.gui_render` and `hoi4.map_inspect`.
- E144-S016 [derived] `hoi4.scenario_test` and `hoi4.mechanic_test` cover the pool, the pressure arithmetic, the settlement outcomes, the war gate, the Front, the evolutions and the Chaos awards. `hoi4.probability_inspect` and `hoi4.probability_analyze` cover the stance weights and the Reform acceptance.
- E144-S017 [derived] No 3D unit, model or animation is needed because Front Militia use vanilla infantry.
- E144-S018 [derived] The daily fire test covers the declaration, one settlement pair and each evolution entry. No agent plays the game.
