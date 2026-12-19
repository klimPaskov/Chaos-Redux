# Event 138 The Kingdom of the Mountains, part 5: AI behaviour and balance

This part defines how AI founders, hosts and invitees behave and tests the tempo of the three roads against named scenarios.
Orderings and limits are targets for the implementation to prove and no exact probability is claimed where the candidate pool depends on the campaign.

## Probability tooling instruction

- E138-S161 [derived] The implementation begins with `hoi4.probability_inspect` on the founder pick, the host response weights and the invitee weights, uses it for the scenario matrix, uses `hoi4.probability_analyze` with `analysis = sweep` for the acceptance thresholds and rank reversals and uses `analysis = compare` after implementation. `chaosx_ai_probability_auditor` reviews the finished weights and stays read-only.

## Founder AI

- E138-S162 [derived] The AI Republic chooses the road per target host. It prefers war when the host is weaker than `highland_ai.war_ratio` of the Republic's strength and the claimed states are Near. It prefers the Compact for a host that is already at war or in the Stirring mood. It prefers a Network for Near states of a host that is stronger than the Republic.
- E138-S163 [derived] The AI Republic never declares war on a major power before the Hold the Passes mission has succeeded, never funds more networks than its concurrent limit and never calls a plebiscite in a state with a network that ended without payment.
- E138-S164 [derived] The focus order is in part 3. The fork follows the ideology rule there and a founder whose leader is neutral or fascist takes the Crown.
- E138-S165 [derived] When its preferred road becomes impossible the AI takes the next road and never idles.

## Host AI

- E138-S166 [derived] A host accepts a Compact when the score is above `highland_ai.accept_threshold`. The score rises with its weakness against the Republic, with each active war, with a Stirring or higher mood and with the equipment value offered. It falls with the host being a great power, with the victory point value of the offered states, with the share of the host's states offered and with a faction leader role.
- E138-S167 [derived] A host answers a plebiscite by ideology and strength. A democratic or neutral host with low stability or at war chooses Allow. A strong authoritarian host chooses Suppress. Every other host Contests.
- E138-S168 [derived] A host in the Stirring mood or above garrisons the state with up to `highland_ai.garrison_divisions` divisions when it has spare divisions that are not on a front.

## Invitee AI

- E138-S169 [derived] An invitee accepts the Union when it owns fewer than `highland_ai.union_max_states` states, is threatened by a stronger neighbour or is at war and losing. A great power never accepts and an invitee with a faction leader role never accepts.

| Constant | Proposed value |
| --- | --- |
| `highland_ai.war_ratio` | 0.7 |
| `highland_ai.accept_threshold` | 60 |
| `highland_ai.garrison_divisions` | 4 |
| `highland_ai.union_max_states` | 12 |

## Scenario matrix

| Scenario | Setup | Expected ordering | Limit to prove |
| --- | --- | --- | --- |
| E138-S170 [derived] Neutral highland founder | Peace, strong Alpine neighbours, a weak valley neighbour | Network on the strong neighbour's Near states above Compact with the weak neighbour above war | No war with a major power before Hold the Passes succeeds |
| E138-S171 [derived] Host at war on two fronts | Six matching states, one with a victory point | Compact accepted for a non-victory-point state above refused for the victory point state | Acceptance of the plain state at least 40 percent, of the victory point state at most 10 percent |
| E138-S172 [derived] Great power host | Distant Peaks only | Refuse in every case | Acceptance at most 1 percent and the AI Republic never offers |
| E138-S173 [derived] Weak democratic host | Low stability, Near state Ready | Allow above Contest above Suppress | Allow at least 60 percent |
| E138-S174 [derived] Strong authoritarian host | Strong army, Near state Ready | Suppress above Contest above Allow | Suppress at least 60 percent |
| E138-S175 [derived] Threatened mountain minor | Small country beside a stronger neighbour | Accept above refuse | Acceptance at least 70 percent, and at most 2 percent for a great power |

## Balance checks

- E138-S176 [derived] Allegiance runs from 10 to the Ready value of 80. With the base gain of 1 and a Network gain of 4 the tempo is 14 months. With the base gain alone it is 70 months. With a Network and a host at war it is about 9 months. The tests confirm each of those numbers from the constants.
- E138-S177 [derived] Each garrison division removes 2 Allegiance per pulse up to 8. Two divisions leave a net gain of 1 with a Network and four divisions leave a net loss, so a host that is willing to pay four divisions per state can stop the road.
- E138-S178 [derived] The monthly plebiscite cap of 2, the Compact share cap and the host-survival rule bound how fast a host can lose states. No host may lose more than the share set by `highland_ai.host_loss_cap` of its starting states in one year through the three roads together, and the counter is checked in the tests.
- E138-S179 [derived] War is not capped by this event. A war the Republic wins is a normal war and its states leave the host through the usual peace rules.
- E138-S180 [derived] The Republic is not balanced against ordinary countries, so its tests concern exploits and not parity. The checks are that Roof of the World cannot be reached through repeated transfers of the same state, that a state taken and lost does not keep a spent claim and that the Peaks Doctrine penalty outside matching states is real.
- E138-S181 [derived] An ordinary country that holds matching states receives no benefit from the event except the Highland Question mood, so a host is never rewarded for being a host.

| Constant | Proposed value |
| --- | --- |
| `highland_ai.host_loss_cap` | 0.30 |
