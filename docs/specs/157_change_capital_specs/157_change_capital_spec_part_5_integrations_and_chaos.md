# Event 157 Change capital, part 5: integrations and Chaos

This part names the owners the event cooperates with, the audit of scripts that depend on the capital and the Chaos contract.

## Shared owners

| Owner | Relationship | Rule |
| --- | --- | --- |
| E157-S116 [derived] Event 046 The Great Shuffle | Plans a capital relocation family in evolution V | Calls the Event 157 relocation effect and keeps its own state selection. Event 157 defers a country while a Shuffle relocation is open for it |
| E157-S117 [derived] Event 028 Asteroid Incoming | Moves a capital that sits at an impact centre | Calls the relocation effect with its own surviving-capital selection. Event 157 defers a country with an open impact transaction |
| E157-S118 [derived] Liberation Release Coordinator | Keeps a host original-capital ledger inside an open plan | Event 157 defers every host and participant of an open plan and never runs inside the reversible interval, so the coordinator's capital restoration never fights a relocation |
| E157-S119 [derived] Events 005 and 006 | Set capitals for the countries they create | Newly created countries are not drawn in the firing that created them. Later firings include them |
| E157-S120 [derived] Universal cost modifier | Quotes costs | Every reroll and decision cost is quoted and paid through the shared quote |
| E157-S121 [derived] Chaos Meter | Chaos awards | Uses the shared direct-change effect with a named reason |

## Capital consumers audit

- E157-S122 [derived] Before implementation the capital-dependent scripts are listed with a search over `common/decisions`, `common/scripted_triggers`, `common/scripted_effects`, `events` and `docs/formables/state_puzzles` for `is_capital`, `capital_scope`, `has_capital`, `CAPITAL.` and capital-state requirements. At 19 December 2026 that search already matches more than forty decision files, among them every Event 006 package decision file, and the list is the implementation's checklist.
- E157-S123 [derived] Each consumer is classified as stable when it reads the capital at call time, as snapshot when it stored the old capital and needs the stored value to stay valid, or as pinned when it requires the capital to be a particular state. A snapshot consumer is updated to use the shared relocation effect's change notification. A pinned consumer is changed to a dynamic check or excluded from the roster for as long as the pin is needed.
- E157-S124 [derived] A formable or state puzzle whose capital condition becomes true or false because of the move is accepted behaviour for ordinary formables. A formable whose capital condition makes the formable impossible to complete after the move is repaired by changing its condition to follow the seat of government.
- E157-S125 [derived] The audit result is recorded in the implementation handoff with one line per consumer. A missing line blocks the closing of the event.

## Other systems

- E157-S126 [derived] Famine and migration. Food routes and evacuation destinations that name the capital read the capital at call time, so no data migration is needed.
- E157-S127 [derived] Occupation and surrender rules use the engine's capital rules unchanged.
- E157-S128 [derived] Supply and railway effects of a distant capital are the native engine effects and the event adds no supply modifier of its own.
- E157-S129 [derived] Seats of Government map mode. A scripted state map mode that marks current capitals, former capitals and ministry seats follows the pattern in `docs/systems/state_map_modes.md`. It is proposed for the maintainer's acceptance.

## Chaos impact map

- E157-S130 [derived] The firing adds `capital_chaos.manifest` once. Each later firing adds the same amount multiplied by `capital_chaos.repeat_factor` for every earlier firing.
- E157-S131 [derived] Each wander under Evolution II adds `capital_chaos.wander` with a world cap of `capital_chaos.monthly_cap` per month.
- E157-S132 [derived] An ignored Loyal state under Evolution III adds `capital_chaos.ignored` once per country.
- E157-S133 [derived] Completing Settle the Seat gives `capital_chaos.settle` relief and Reunite the Ministries gives `capital_chaos.ministries` relief, both capped by `capital_chaos.relief_cap` per month.
- E157-S134 [derived] Capitulation, exile and war declarations triggered by a bad seat are recorded by their shared sources and the event adds no award for them.
- E157-S135 [derived] The firing's award is placed between a faction creation at 2 and an annexation of a major power at 10, which fits a world-wide upheaval that destroys no territory.

| Constant | Proposed value |
| --- | --- |
| `capital_chaos.manifest` | 4 |
| `capital_chaos.repeat_factor` | 0.5 |
| `capital_chaos.wander` | 1 |
| `capital_chaos.monthly_cap` | 4 |
| `capital_chaos.ignored` | 1 |
| `capital_chaos.settle` | 1 |
| `capital_chaos.ministries` | 1 |
| `capital_chaos.relief_cap` | 4 |

## Event system registration

- E157-S136 [derived] The History tab receives one row at the firing, with the count of capitals moved shown in the second line, and one row per evolution. Event Details lists the ten largest relocations by distance and each country's own old and new capital, Seat Fit band and strain stage.
- E157-S137 [derived] The proposed cluster is Randomizations, cluster 14, at High severity, since Event 046 holds the Medium slot. A burst counts as one development.
- E157-S138 [derived] The event and each evolution have an enable control in Event Details.
- E157-S139 [derived] The event adds no land sub-unit, equipment type, special project or doctrine, so it needs no CXT registration.
