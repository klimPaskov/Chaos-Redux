# Event 155 Prophet, part 1: core flow and targeting

This part defines how the pilgrimage starts, how the route is built, how a single country visit runs and how the event ends.
Part 2 owns the numbers, the sayings and the Hearing value.
All values named here live in the constants listed in part 2.

## Premise

- E155-S019 [locked] A prophet travels the world preaching peace and leaves sayings in every country he visits. Basis: catalog row 155.
- E155-S020 [derived] There is exactly one prophet per campaign and he is never on the map as a unit. He exists as a global route record, a current location and a stream of country events.
- E155-S021 [derived] The prophet is not a character, so he has no portrait, no advisor slot and no stats. Every picture of him shows a figure seen from a distance or from behind.
- E155-S022 [derived] The sayings reward restraint and charity and they carry a real burden. A country that heeds a saying gives up something it uses, so the choice is never free.

## Difference from neighbouring events

- E155-S023 [derived] Event 084 Peace Movement is a domestic cultural movement with its own Influence and Reaction values. The prophet adds no movement, no formations and no government transfer. His sayings are individual national spirits.
- E155-S024 [derived] Event 122 Gandhi is a country-scale noncooperation campaign. The prophet is a visitor and the country is never the protagonist.
- E155-S025 [derived] Event 009 White Peace owns ceasefire resolution. The prophet only opens mediation offers and routes the result through the White Peace owner.
- E155-S026 [derived] Event 053 Mysterious Man is a demand with no counterplay. The prophet is hearable, answerable and can be refused.

## Entry and origin

- E155-S027 [derived] A hidden entry event fires once per campaign and builds the route record. The record holds the visit list, the current index, the origin tag, the start date and the evolution snapshot.
- E155-S028 [derived] The origin pool is every independent country that owns at least `prophet_route.origin_min_states` states and is not at war when the event fires.
- E155-S029 [derived] The origin is a uniform pick from the pool. The prophet rises in a country at peace and walks toward wars, so Strife is deliberately excluded from this pick.
- E155-S030 [derived] When the pool is empty the entry event is not selectable. Entry never relaxes the war condition to find a country.
- E155-S031 [derived] The origin is visit number one. Its saying follows the same rules as every other visit.

## Route building

- E155-S032 [derived] The route is built one stop at a time at each departure. A pre-computed full route would be stale after the first war, annexation or capitulation.
- E155-S033 [derived] The next stop is chosen from the countries that share a land border with the current country, then from countries across a coast within the sea-hop reach, then from the nearest unvisited country when both sets are empty.
- E155-S034 [derived] A sea hop doubles the travel time of that leg. The sea-hop reach is `prophet_route.sea_hop_regions` strategic regions from the current country's nearest coast.
- E155-S035 [derived] Each candidate has a Strife Score built from its current wars, its recent military and civilian losses from the Deaths ledger, its stability, its famine pressure from the Famine system and whether it holds an unrelieved occupation. The score is the weight of the candidate.
- E155-S036 [derived] Every candidate has a weight floor of `prophet_route.weight_floor` so a calm country can still be visited and the route does not become a list of the worst wars.
- E155-S037 [derived] Every human-controlled country is scheduled for a visit. When a human country is not yet on the route and the remaining visit budget equals the count of unvisited human countries, the candidate set narrows to human countries until each has a stop.
- E155-S038 [derived] A country is visited at most once per pilgrimage. A country that is annexed after its visit keeps no memory on the annexer, but the saying spirit follows the state-owning country through the normal spirit rules.
- E155-S039 [derived] The visit budget is the larger of `prophet_route.min_visits` and the rounded share `prophet_route.world_share` of the countries that exist at entry, capped at `prophet_route.max_visits`.
- E155-S040 [derived] Countries with no owned state, exiled governments and countries inside an open Liberation Release Coordinator plan are skipped for that departure and reconsidered at the next one.

## Visit sequence

- E155-S041 [derived] A rumour event reaches the neighbouring countries of the next stop `prophet_stay.rumour_days` days before arrival. It names no country and describes only that a stranger is walking the road.
- E155-S042 [derived] On arrival the country receives one event with the road, the people and the stranger. No response is offered at this point. The country flag `prophet_present` is set.
- E155-S043 [derived] The stay lasts `prophet_stay.base_days` days plus `prophet_stay.war_days` per active war of the country, capped at `prophet_stay.max_days`. He lingers where wars burn.
- E155-S044 [derived] At the midpoint of the stay the country receives the saying event. The saying is chosen by the weighted pool in part 2 and shown with its benefit and burden.
- E155-S045 [derived] The saying event offers three responses for human countries. They are Heed, Keep Quietly and Silence. Part 2 defines each.
- E155-S046 [derived] AI countries choose the same responses through the weights in part 4 at the same moment.
- E155-S047 [derived] At the end of the stay the prophet leaves. The country flag is cleared, the route index advances and the next departure builds the next stop.
- E155-S048 [derived] A human country that leaves the saying event unanswered for `prophet_stay.answer_days` days receives Keep Quietly.

## Ending

- E155-S049 [derived] The pilgrimage ends when the visit budget is spent or when no candidate exists at a departure.
- E155-S050 [derived] The baseline ending is quiet. The last country receives a final event in which the prophet walks on and is not seen again. The route record is archived for the Event Details view and the saying spirits remain.
- E155-S051 [derived] Evolved endings are owned by part 3.
- E155-S052 [derived] The event never starts a second pilgrimage. Replay value comes from the origin, the route and the sayings.

## Multiplayer and timing

- E155-S053 [derived] The route record is global and every human country receives its own events in the same visit. A human country that is visited while another human country is mid-saying has no ordering dependency.
- E155-S054 [derived] No daily, weekly or monthly all-country action is used. Each departure fires the next arrival through a delayed country event, and each country schedules its own saying and departure events.
- E155-S055 [derived] Delayed events survive a save natively. The departure effect is idempotent per route index, so a duplicated or late event cannot advance the route twice.
