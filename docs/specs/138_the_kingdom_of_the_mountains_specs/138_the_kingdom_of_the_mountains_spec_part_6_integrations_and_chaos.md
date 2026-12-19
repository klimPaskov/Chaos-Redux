# Event 138 The Kingdom of the Mountains, part 6: integrations and Chaos

This part names the shared owners the event cooperates with and the Chaos Meter contract.
The event adds no parallel release path, ledger or peace path.

## Shared owners

| Owner | Relationship | Rule |
| --- | --- | --- |
| E138-S182 [derived] Liberation Release Coordinator | Owns host survival and reservations for releases | Compact and plebiscite transfers read the coordinator's reservations and never move a reserved state. They do not use the shared host reservation effect, which was written for releases, and use an event-owned host-survival check with the same protection order, as the README records under Technical decisions |
| E138-S183 [derived] Event 006 Independence Wave | Reserves states for country packages and formables | A state in a package or formable reservation cannot be transferred by a Compact or plebiscite until the reservation ends. The Republic's claim on it stays |
| E138-S184 [derived] Event 005 Soviet Collapse | Reserves republic footprints | Same rule as Event 006 |
| E138-S185 [derived] Formable state puzzles | Hold state lists for formable nations | A transferred state that sits in a puzzle manifest changes who can complete that formable and is accepted as ordinary play. The implementation lists the affected manifests in the handoff |
| E138-S186 [derived] Event 144 Freedom or Death | Mass subject crisis | A Highland subject is handled by Event 144 as any other subject. The Republic does not release subjects |
| E138-S187 [derived] Event 157 Change capital | Owns the shared capital relocation effect | The founding uses it when it exists and the Republic's capital is a matching state after every transfer |
| E138-S188 [derived] Universal cost modifier | Quotes costs | Compact, network, plebiscite and levy costs are quoted and paid through the shared quote |
| E138-S189 [derived] Chaos Meter | Chaos awards | Uses the shared direct-change effect with a named reason and the responsible country |

## Interaction with war and peace

- E138-S190 [derived] The Republic declares war through the native claim wargoal, so the native Chaos for war declarations and annexation applies and this event adds no award for it.
- E138-S191 [derived] Peace in a claim war follows the ordinary peace conference rules. A host that cedes states in peace is treated as any ceding party.
- E138-S192 [derived] A Suppressed plebiscite gives the Republic a wargoal limited to the plebiscite state, which makes the usual claim-war rules apply with no new peace logic.

## Chaos impact map

- E138-S193 [derived] The founding adds `highland_chaos.found` once. The Republic is a new power in the world and its claims shift many borders.
- E138-S194 [derived] A concluded Compact gives `highland_chaos.compact` relief per ceded state and an Allowed plebiscite gives `highland_chaos.allow` relief, capped by `highland_chaos.relief_cap` per month. Peaceful consolidation should not stack unlimited relief.
- E138-S195 [derived] A Suppressed plebiscite adds `highland_chaos.suppress` once per state. Contested plebiscites add nothing because the result is only a delay.
- E138-S196 [derived] The Crown adds `highland_chaos.crown`, the Federal Charter adds `highland_chaos.federal`, each accepted Union invitation adds `highland_chaos.union` and the Roof of the World spirit adds `highland_chaos.roof` once.
- E138-S197 [derived] Annexation, war, peace, faction creation and puppet awards belong to the shared sources and are not repeated here. A voluntary annexation under the Union is recorded by the annexation source and the award above is the only event award for it.
- E138-S198 [derived] Every award is stored with the state or country it concerned so a state that changes hands twice cannot earn it twice.

| Constant | Proposed value |
| --- | --- |
| `highland_chaos.found` | 3 |
| `highland_chaos.compact` | 1 |
| `highland_chaos.allow` | 1 |
| `highland_chaos.relief_cap` | 3 |
| `highland_chaos.suppress` | 1 |
| `highland_chaos.crown` | 2 |
| `highland_chaos.federal` | 1 |
| `highland_chaos.union` | 2 |
| `highland_chaos.roof` | 8 |

## Event system registration

- E138-S199 [derived] The History tab receives a founding row with the founder's old flag and the Republic's flag as actors, one row per evolution and one row for the Roof of the World spirit. Event Details lists the Republic's owned matching states, the Highland Share, the hosts and their most advanced mood, and the Compact and plebiscite history.
- E138-S200 [derived] The proposed cluster is Formables, High severity, because the event forms a country. Formables is a cluster in the shared list and its member slots are checked against the workbook at implementation. A burst counts as one development.
- E138-S201 [derived] The event and each evolution have an enable control in Event Details.
- E138-S202 [derived] A Highland map mode that colours matching states by owner and by mood follows the pattern in `docs/systems/state_map_modes.md`. It is proposed for the maintainer's acceptance.
