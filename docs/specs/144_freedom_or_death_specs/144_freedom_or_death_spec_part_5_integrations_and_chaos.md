# Event 144 Freedom or Death, part 5: integrations and Chaos

This part names the owners the event goes through and the Chaos Meter contract.
The event owns the declaration, the Front and the settlement stances.
It owns no release primitive, no country package and no peace logic.

## Shared owners

| Owner | Relationship | Rule |
| --- | --- | --- |
| E144-S138 [derived] Event 063 Subjects Break Free | Owns the in-place subject release primitive, the settlement outcomes and the shared liberation origin contract | Event 144 calls the release primitive and reuses the outcome definitions. It never edits Event 063's ledger and defers while an Event 063 transaction is open |
| E144-S139 [derived] Liberation Release Coordinator | Owns plans, reservations and the collision authority | Event 144 needs a distinct owner and origin value and a proof of compatibility, as the coordinator document requires for a future liberation event |
| E144-S140 [derived] Event 006 Independence Wave | Owns new-country releases | Evolution II asks its allocator through a joint plan and never builds a country |
| E144-S141 [derived] Event 005 Soviet Collapse | Reserves republic footprints | Reserved countries are excluded from the pool and a joint plan follows the existing joint dispatcher |
| E144-S142 [derived] Liberation Pact of Event 063 | Faction of liberated countries | See the rule below |
| E144-S143 [derived] Event 009 White Peace | Owns peace resolution | Independence wars end through the ordinary peace rules and the White Peace owner |
| E144-S144 [derived] Event 117 Autonomy and Event 155 Prophet | Raise pressure | They are read through their flags and neither is changed |
| E144-S145 [derived] Universal cost modifier | Quotes costs | Every decision cost is quoted and paid through the shared quote |
| E144-S146 [derived] Chaos Meter | Chaos awards | Uses the shared direct-change effect with a named reason |

## Coordinator extension

- E144-S147 [derived] The coordinator receives a new owner value and a new origin value for Event 144 and a mode for in-place mass release. The change is made inside the coordinator's own constants and effects, never in Event 144's files.
- E144-S148 [derived] An in-place plan writes country rows for each declarer and its overlord and writes no state, host-survival or capital rows, because no territory or capital moves.
- E144-S149 [derived] The compatibility proof is that the in-place mode shares the plan lifecycle, lock, validation and cleanup of the existing modes and that a joint plan with Event 006 keeps its own host-survival rows. The cases are in the acceptance matrix.
- E144-S150 [derived] The existing joint dispatcher serves two participants. Whether it becomes a three-participant dispatcher or Event 144 requests Event 006 through a second plan is `open`. The default is a second plan opened after the first is committed, which avoids changing the dispatcher.

## Liberation Pact

- E144-S151 [derived] When Event 063's Liberation Pact is active, the Front is still created as a separate faction. A declarer that is already a Pact member cannot join a second faction, so it becomes an Associate of the Front. An Associate receives the Front's recognition opinions and no joint faction rules, and it stays in the Pact under the Pact owner's rules. Event 144 never asks the Pact owner to remove a member.
- E144-S152 [derived] Every released country records origin Event 144 in the shared liberation origin. The first origin stays permanent history and the latest origin becomes Event 144, as the shared contract states.
- E144-S153 [derived] A country that is both an Associate and later leaves the Pact may join the Front by invitation.

## Other systems

- E144-S154 [derived] Event 122 Gandhi concerns occupied non-core territory and stays separate. A country that is not a subject is never in the pool.
- E144-S155 [derived] The Front's faction rules use the faction template system when the Deeper Factions content is active, and use the standard faction otherwise. The Front's identity, name and Solidarity are the same either way.
- E144-S156 [derived] Event 144 is a Major event and uses the Major event weights owned by the event system. It defers while Event 005 or Event 006 holds an open plan.

## Chaos impact map

- E144-S157 [derived] The shared Chaos sources already award independence, war declarations and faction creation. Independence gives relief and wars give increases, so a mass firing would reduce Chaos if left alone.
- E144-S158 [derived] The firing measures the Chaos value before the first release and again when the day's settlement is done. The event award is `fod_chaos.net_target` minus the measured change, held between `fod_chaos.min_award` and `fod_chaos.max_award`. A mass liberation therefore reads as a destabilising shock overall and wars that start on later days add their own native amounts.
- E144-S159 [derived] Each independence war that the Front wins gives `fod_chaos.front_win` relief, capped by `fod_chaos.relief_cap` per month, because a settled independence is a lasting peace.
- E144-S160 [derived] The Death Clause adds `fod_chaos.death` once per member that takes it and the Front Congress gives `fod_chaos.congress` relief once.
- E144-S161 [derived] Annexation, puppet creation, faction creation and war declaration awards belong to the shared sources and are never repeated here. A new country created by Event 006 is accounted by Event 006.
- E144-S162 [derived] Every award is stored with the country or war it concerned so it cannot be earned twice.

| Constant | Proposed value |
| --- | --- |
| `fod_chaos.net_target` | 12 |
| `fod_chaos.min_award` | 2 |
| `fod_chaos.max_award` | 40 |
| `fod_chaos.front_win` | 1 |
| `fod_chaos.relief_cap` | 4 |
| `fod_chaos.death` | 3 |
| `fod_chaos.congress` | 8 |

## Event system registration

- E144-S163 [derived] The History tab receives a firing row with the Front's flag and the flag of the overlord with the most declarers as actors, one row per evolution and a row for the Front Congress. Event Details lists each declarer with its pressure band, posture and outcome, the Front's Solidarity history and the Free Count.
- E144-S164 [derived] The proposed cluster is Liberations, cluster 2, at High severity. Event 005 holds the Severe slot. A burst counts as one development.
- E144-S165 [derived] The event and each evolution have an enable control in Event Details.
- E144-S166 [derived] An Independence Pressure state map mode that shades each subject's states by its band follows the pattern in `docs/systems/state_map_modes.md`. It is proposed for the maintainer's acceptance.
