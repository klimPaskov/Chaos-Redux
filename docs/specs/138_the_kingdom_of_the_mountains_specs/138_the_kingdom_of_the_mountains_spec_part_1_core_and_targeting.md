# Event 138 The Kingdom of the Mountains, part 1: core flow and targeting

This part defines what counts as a mountain or hill state, which country founds the Mountain Republic, what founding changes and which claims are added.
Part 2 owns the mechanics and every constant.

## Premise

- E138-S021 [locked] A mountain and hill country forms the Mountain Republic and claims every matching state. Basis: catalog row 138.
- E138-S022 [derived] The catalog names the event The Kingdom of the Mountains and the formed country the Mountain Republic. The design keeps both. The country is born a republic and Evolution II lets it become the Kingdom of the Mountains, so the event name is where the long route can end.
- E138-S023 [derived] The founder is an existing country that changes its identity in place. Its states, army, research, laws, leader and diplomacy stay. Only its name, flag, tag, focus tree, ideas and claims change.
- E138-S024 [derived] The Mountain Republic is a special Chaos country. It is not balanced against ordinary countries and a completed route is allowed to be absurdly strong, with the absurdity tied to mountains.

## Highland classification

- E138-S025 [derived] The engine has no state-scope terrain trigger. The country-scope terrain check only says whether any province of a country has a terrain type, so the classification of a state is built offline and stored as data.
- E138-S026 [derived] A state is a Mountain state when at least `highland_registry.mountain_share` of its provinces are mountain terrain. It is a Hill state when it is not a Mountain state and at least `highland_registry.highland_share` of its provinces are mountain or hills terrain. A matching state is a Mountain state or a Hill state.
- E138-S027 [derived] The inputs are the installed vanilla province definition and the state history province lists, read at build time. The output is a state list in `common/script_constants` and a state trigger that reads it, with each state carrying its class and its mountain share.
- E138-S028 [derived] The generator is a deterministic script with a `--check` mode that compares the stored list with a fresh render, in the same style as the other maintained generators under `.tools/`. Which tool folder owns it is `open`. The `.tools/README.md` entry follows the repository rule for maintained tools.
- E138-S029 [derived] `hoi4.map_inspect` renders the classified states as a check, and the list is accepted only when the render matches the generator output.
- E138-S030 [derived] The size of the matching set is an output of the generator and not a design number. The implementation records it, the per-continent split and the largest ten host countries by matching states in the handoff.
- E138-S031 [derived] A state outside the installed map, or a map changed by another mod, is treated as non-matching and the generator reports it.

## Founder selection

- E138-S032 [derived] A founder candidate is an independent existing country that owns at least `highland_founder.min_states` matching states and whose matching states are at least `highland_founder.min_ratio` of all its owned states.
- E138-S033 [derived] A country that is a faction leader of a faction with more than `highland_founder.max_faction` members, a country currently in a capitulation, a country with an open Liberation Release Coordinator plan and a country that already took part in a country-forming event are excluded.
- E138-S034 [derived] The founder score is the matching-state ratio multiplied by the number of matching states owned, plus `highland_founder.capital_bonus` when the capital is a matching state.
- E138-S035 [derived] The shortlist is the `highland_founder.shortlist` highest scores. The founder is a weighted pick from the shortlist by score. The pick stays random between close candidates and does not always take the highest score.
- E138-S036 [derived] A human-controlled founder receives an offer event with Found the Republic and Decline. Decline removes that country from the pool for this firing and the pick runs again on the remaining shortlist and then the remaining pool.
- E138-S037 [derived] With no candidate the event is not selectable and does not relax the ratio or the state minimum to find one.

## Founding

- E138-S038 [derived] The founder changes to the Mountain Republic tag. The tag is proposed as `MTR` and is `open` until the tag collision audit across vanilla tags, the mod's country tag files and the reservations in the shared identifier registry has run.
- E138-S039 [derived] The country name follows ideology. Democratic and neutral governments are the Mountain Republic. Communist governments are the Mountain People's Republic. Fascist governments are the Highland State. The names change again with the evolutions in part 4.
- E138-S040 [derived] The flag is a flat design for the Republic, with separate flat designs for the Kingdom and the Union in part 4. Each has the normal, medium and small sizes.
- E138-S041 [derived] The capital stays when it is a matching state. Otherwise it moves to the owned matching state with the highest victory point value. The move uses the shared relocation effect of Event 157 when that event exists, and the native capital effect otherwise.
- E138-S042 [derived] The founding applies the country package in part 3, the opening forces in part 2 and the claim set below, then fires the founding report to every human country.
- E138-S043 [derived] The event fires once per campaign. A destroyed Mountain Republic is never refounded.

## Claims

- E138-S044 [derived] The Mountain Republic receives a claim on every matching state it does not own. Claims are not cores. They give the standard claim wargoal and nothing else.
- E138-S045 [derived] Claims are split into Near Highlands, the matching states within `highland_claims.near_distance` of an owned matching state by the neighbour graph, and Distant Peaks, every other matching state. The split changes the AI view and the plebiscite rules and has no other effect.
- E138-S046 [derived] A host is a country that owns at least one claimed state. Hosts receive the Highland Question spirit described in part 2.
- E138-S047 [derived] A claimed state that belongs to an Event 006 package reservation or an open coordinator plan keeps its claim but cannot be transferred by a Compact or a plebiscite until the reservation ends.
- E138-S048 [derived] Claims are refreshed by a narrow hook on the native state ownership change that returns at once for any state outside the registry and never by a periodic scan. A state the Republic acquires clears the claim and a matching state that changes hands to any other country after the founding receives the claim at once.
- E138-S049 [derived] Cores are added only through the Core the Highlands decision after a held state has remained under the Republic's control for `highland_claims.core_days` days.

## Multiplayer and timing

- E138-S050 [derived] Every human country receives the founding report in the same firing. A human host receives the Highland Question event and a human founder owns the full decision set.
- E138-S051 [derived] No daily, weekly or monthly all-country action is used. The founding applies once, hosts receive their spirit through the claims effect and later steps use the Republic's own delayed events.
