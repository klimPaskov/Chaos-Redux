# Event 155 Prophet, part 5: integrations and Chaos

This part names the shared owners the event calls and the Chaos Meter contract.
The event reuses existing systems and adds no parallel ledger, release path or peace path.

## Shared owners

| Owner | What Event 155 uses it for | Rule |
| --- | --- | --- |
| E155-S151 [derived] Famine system | Strife input, saying S02 relief | Reads food pressure and requests relief through the owner, never edits famine state directly |
| E155-S152 [derived] Camp Administration | Saying S04 closure and drawdown | Closes operations through the owner's drawdown contract and never deletes a camp |
| E155-S153 [derived] CBRN, Condemnation and Air Cleanliness | Sayings S11 and S12 | Destroys payload lots through the equipment owner, reduces Condemnation only by the documented owner effect, decontaminates through the Air Cleanliness owner |
| E155-S154 [derived] Deaths ledger | Strife input, saying S06 | Read only |
| E155-S155 [derived] Event 009 White Peace owner | Ceasefire Petition, One Table, Mediate, Truce on the Field | The prophet requests a mediation and the White Peace owner decides and records the peace |
| E155-S156 [derived] Liberation Release Coordinator and Event 006 | Saying S10 release of subjects at the lowest autonomy | A subject release goes through a coordinator plan with its own owner and origin. Event 155 never changes ownership itself |
| E155-S157 [derived] Civilian Transfer system | Saying S02 stock transfer | Uses the owner's exact debit and credit primitive |
| E155-S158 [derived] Universal cost modifier | Every Heed cost and decision cost | Costs are quoted and paid through the shared quote so cost modifiers apply once |
| E155-S159 [derived] Chaos Meter | Chaos awards | Uses the shared direct-change effect with a named reason and the responsible country |

## Cross-event links

- E155-S160 [derived] Event 084 Peace Movement. A visited country whose government or formation belongs to the Peace Movement starts Hearing higher by `prophet_link.start_084`. The link is one way and the prophet never changes Influence or Reaction.
- E155-S161 [derived] Event 122 Gandhi. A visited country in active noncooperation starts Hearing higher by `prophet_link.start_122` and is offered S05 and S07 with the larger weight fit.
- E155-S162 [derived] Event 144 Freedom or Death. S03 and S10 raise the subject's independence pressure that Event 144 reads. Event 144 reads the saying flag and applies no special case.
- E155-S163 [derived] Event 063 Subjects Break Free. A subject freed by S10 is a liberation record owned by the coordinator with origin Event 155, so Event 063 does not select it again within its own cooldown.

| Constant | Proposed value |
| --- | --- |
| `prophet_link.start_084` | 10 |
| `prophet_link.start_122` | 10 |

## Chaos impact map

- E155-S164 [derived] Manifestation of the prophet and each arrival add no Chaos. His presence alone does not destabilise the world.
- E155-S165 [derived] The first pulse after a Heed, with the saying still unbroken, gives `prophet_chaos.heed` relief. Keep Quietly gives half of it. The award is delayed to the first pulse so a Heed followed at once by Disavow cannot harvest relief.
- E155-S166 [derived] S11 gives an additional `prophet_chaos.s11` relief at its first pulse and S12 gives an additional `prophet_chaos.s12` relief at its first pulse. S10 gives no extra award because the liberation owner already records each release.
- E155-S167 [derived] Relief from sayings is limited to `prophet_chaos.monthly_cap` per month across the world.
- E155-S168 [derived] Silence adds `prophet_chaos.silence`, a broken oath adds `prophet_chaos.broken`, and the Echo sayings add `prophet_chaos.x1` and `prophet_chaos.x2` at adoption.
- E155-S169 [derived] A white peace made in the Truce on the Field adds no Chaos from this event because the White Peace owner already records the peace. Completing the Last Pilgrimage with at least `prophet_chaos.truce_min` wars ended gives one relief of `prophet_chaos.last`.
- E155-S170 [derived] Shared-source overlap. Peace, liberation, faction exit and nuclear ladder awards are owned by the shared Chaos sources and are not repeated here.
- E155-S171 [derived] The values follow the shared source table. A single peace gives 1, a major peace gives 3 and a major liberation gives 5, so a saying sits at the small end and the Last Pilgrimage at the large end.

| Constant | Proposed value |
| --- | --- |
| `prophet_chaos.heed` | 1 |
| `prophet_chaos.s11` | 2 |
| `prophet_chaos.s12` | 5 |
| `prophet_chaos.monthly_cap` | 6 |
| `prophet_chaos.silence` | 1 |
| `prophet_chaos.broken` | 2 |
| `prophet_chaos.x1` | 1 |
| `prophet_chaos.x2` | 3 |
| `prophet_chaos.truce_min` | 3 |
| `prophet_chaos.last` | 5 |

## Event system registration

- E155-S172 [derived] Event Logs. The History tab receives a row at entry with the origin country flag, a row for each evolution and a row at the ending with the final country flag. Country visits do not add rows. The Event Details view lists the route with the saying of each visited country and the current Reach.
- E155-S173 [derived] Cluster. The proposed cluster is Peace, ID 4, at Medium severity. A burst counts as one development.
- E155-S174 [derived] The event, each evolution and the cluster membership each have an enable control in Event Details.
- E155-S175 [derived] The event adds no land sub-unit, equipment type, special project or doctrine, so it needs no CXT registration.
