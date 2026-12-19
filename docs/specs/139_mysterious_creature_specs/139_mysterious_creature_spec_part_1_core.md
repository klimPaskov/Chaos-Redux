# Event 139 Mysterious creature, part 1: core flow and targeting

All design is `unresolved`. Constants named here are listed in part 2 in `common/script_constants/mysterious_creature_constants.txt`.

## Targeting

Candidates are every major power (existing `is_major` style helper, see the targeting helpers used by other events) and every human player country, deduplicated. Weight uses the shared individual crisis targeting curve (three-crisis cap, ticket multiplier, `docs/systems/event_system/individual_crisis_targeting.md`). Players receive `player_target_weight_factor` and the harder-player version: shorter cycle (`cycle_days_player`) and higher first-cycle Fear. A country already carrying its own Mysterious creature cannot be chosen again; the event can occur again in other countries (repeatable), with the shared repeatable weight recovery.

The starting state is a random owned state of the target, weighted by agricultural land (state resources and population, no farmland object exists so use non-industrial states with low infrastructure and building count as a proxy) so the creature begins among crops.

## The creature record

One record per creature, in a global array: species, current state, previous state, Trail, hops done, cycles done, born date, phase. Species is drawn at fire time from five profiles with equal weight, and is hidden. Players are told only that a creature exists and where it last fed.

## Phases

| Phase | Entry | Exit | What happens |
| --- | --- | --- | --- |
| 1 Feeding | Event fires | Trail reaches 100, or the creature leaves the country | Every `cycle_days` the creature feeds in its state and moves on. |
| 2 Cornered | Trail reaches 100 | Confrontation resolved | The mission "Corner the Beast" opens on the creature's current state. |
| 3 Elsewhere | The creature crosses a border | Hunt ends | The neighbor becomes the target for that creature with a fresh record carrying half of the Trail. |
| 4 Over | Slain, vanished, or lifetime ended | | Cleanup, spirits, log row. |

## Movement and feeding

Each cycle:
1. Feed in the current state (part 2: food shock, deaths, Fear, Sighting).
2. Pick the next state among owned adjacent states of the same country, weighted by the species' terrain preference (weight `terrain_match_weight` for a match, 1 otherwise), reduced by `recent_state_penalty` for the previous state, and zero for states holding a Night Watch garrison (the creature avoids them).
3. If no valid state remains, or `spread_days` have passed since it fed in a neighbor-bordering state with Trail below `spread_trail_ceiling`, it crosses the border to a bordering country chosen by terrain match; hops cap at `spread_hops_max`.

If the creature crosses to a country at the three-crisis cap it still arrives (world dangers affect capped countries), but it does not count as an additional individually selected package.

## Endings

| Ending | Condition | Result |
| --- | --- | --- |
| Slain | Final confrontation succeeds | Trophy spirit, Fear halved at once and decaying fast, small Chaos relief, log row |
| Vanished | Creature lifetime `creature_life_days` reached | The creature leaves for good; Legend spirit (small stability bonus for the "deadly folklore" and a small Fear memory) |
| Driven out | It crosses the border and the next country's hunt ends | Same as slain or vanished in that country |

There is no unlimited creature; the lifetime keeps the event from being a permanent drain.

## Evolutions

| Evolution | Entry | Effect |
| --- | --- | --- |
| I It Learns | Chaos at or above `evo1_chaos_floor` and `evo1_cycles` cycles done | Traps are half as effective, Bait twice, failed hunts lower Trail by `learn_trail_penalty`; the creature avoids states with recent hunts for `learn_avoid_days` |
| II The Brood | Chaos at or above `evo2_chaos_floor`, evolution I active, creature not yet cornered | `brood_count` smaller creatures appear in other states of the same country; each has half Fear and needs its own Trail, but shares the species weakness; the parent is cornered only after the brood is slain |

Evolution toggles in Event Details act independently.
