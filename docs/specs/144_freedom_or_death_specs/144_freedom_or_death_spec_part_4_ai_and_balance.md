# Event 144 Freedom or Death, part 4: AI behaviour and balance

This part defines how AI overlords, subjects and the Front leader behave and tests the pressure arithmetic and the war gate against named scenarios.
Orderings and limits are targets for the implementation to prove and no exact probability is claimed where the candidate pool depends on the campaign.

## Probability tooling instruction

- E144-S113 [derived] The implementation begins with `hoi4.probability_inspect` on the overlord stance weights, the Reform acceptance and the invitee weights, uses it for the scenario matrix, uses `hoi4.probability_analyze` with `analysis = sweep` for the declaration threshold and the stance rank reversals and uses `analysis = compare` after implementation. `chaosx_ai_probability_auditor` reviews the finished weights and stays read-only.

## Pressure worked examples

- E144-S114 [derived] A dominion of a democratic empire at war, with autonomy ratio one, a strength share of 0.12 and a Rising Chaos world scores 20 plus 40 plus 3.6 plus 10 plus 10 which is 83.6. It declares and is Defiant.
- E144-S115 [derived] A puppet of an authoritarian power with autonomy ratio 0.5, a strength share of 0.03, an overlord at war on two fronts and eight overlord divisions stationed scores 20 plus 20 plus 0.9 plus 20 plus 10 minus 20, which is about 51. It declares and is Guarded.
- E144-S116 [derived] A tightly held subject with autonomy ratio 0.1, no war pressure and the maximum garrison scores 20 plus 4 plus 10 minus 20, which is 14. It is below the hard floor and stays Loyal.
- E144-S117 [derived] Of a pool of thirty subjects, the declaring set is every member at or above 50 and then the next highest members until twenty-one are in, so at least seventy percent of the pool declares.

## Overlord stance

- E144-S118 [derived] AI scores the four stances. Accept rises when the overlord is at war with a stronger enemy, when it is democratic, when the declarer is Conciliatory and when the war gate is full. Fight rises with the overlord's strength relative to the declarer, an authoritarian government, a strategic state or victory point in the declarer and stationed garrisons. Reform rises at moderate pressure and for democratic overlords with a dominion tradition. Buy Out rises only when the overlord holds the equipment and fuel and the pressure is below the buy-out limit.
- E144-S119 [derived] A declarer accepts Reform with probability `fod_ai.reform_max` at the hard floor, falling in a straight line to zero at the Defiant limit. A refused Reform makes the pair Contested.
- E144-S120 [derived] AI never Buys Out a declarer above the buy-out limit, never Fights more declarers than the war gate admits unless it queues them, and never offers Reform to the same member more than once per `fod_ai.reform_cooldown` days.
- E144-S121 [derived] When the preferred stance is blocked, AI takes the next ranked stance and never leaves a pair unanswered.

| Constant | Proposed value |
| --- | --- |
| `fod_ai.reform_max` | 0.8 |
| `fod_ai.reform_cooldown` | 180 |
| `fod_ai.invitee_hostility` | 0.5 |

## Front and subject AI

- E144-S122 [derived] The AI Front leader sends Pooled Arms first to a member at war whose equipment is lowest, uses Volunteer Brigades only when its own front is quiet, calls a Recognition Drive when at least two members are Contested and never leaves the Front.
- E144-S123 [derived] An AI member seizes the Garrison Depots at the start of its war, holds the Declaration mission, leaves the Front only when it is Fractured and a Reform offer is on the table and takes Joint Offensive when at least two members fight the same overlord.
- E144-S124 [derived] An invitee created by Event 006 accepts the Front when it is hostile to its former host by at least `fod_ai.invitee_hostility` on a unit scale and refuses otherwise.
- E144-S125 [derived] A Loyal Subject accepts the Dominion Terms at once and joins the Front only if invited and Fractured.

## Scenario matrix

| Scenario | Setup | Expected ordering | Limit to prove |
| --- | --- | --- | --- |
| E144-S126 [derived] Democratic empire | Four Defiant dominions and six Guarded colonial puppets | Accept for dominions above Reform for Guarded puppets above Fight | Dominions Accepted at least 60 percent, Guarded puppets Fought no more than 40 percent |
| E144-S127 [derived] Authoritarian power at war | Three Guarded puppets, two active fronts | Fight above Reform above Accept | Fight at least 70 percent, bounded by the war gate |
| E144-S128 [derived] Communist overlord | Eight puppets | Fight for the first four and queue the rest | The war gate maximum of four holds and the others become Contested |
| E144-S129 [derived] Overlord losing three wars | Five puppets | Accept above Fight | Accept at least 50 percent |
| E144-S130 [derived] Small overlord with one puppet | Peace | Accept above Reform above Fight | Accept at least 50 percent |
| E144-S131 [derived] Human subject | Pressure above the threshold | Declare and Remain Loyal both offered | A lapsed window applies Declare |

## Balance checks

- E144-S132 [derived] For an illustrative pool of thirty subjects the set is twenty-one declarers. About eight of them meet a Fight stance. The war gate allows at most four wars per overlord and six per day worldwide, so the first week sees six to eight wars and the queue clears over the following months.
- E144-S133 [derived] A great power with ten declarers faces at most four simultaneous independence wars, so it keeps the means to fight its other wars. The tests confirm that the gate never leaves an overlord with more simultaneous independence wars than its limit.
- E144-S134 [derived] Seized depots move equipment that the overlord actually holds and never create it, so the transfer is conservative.
- E144-S135 [derived] Each country declares at most once per firing. The event is Major and fires once, so no country cycles through the choice repeatedly.
- E144-S136 [derived] A human subject that Remains Loyal pays stability and holds Loyal Subject, so loyalty is a real choice and not a free exit from a hard war.
- E144-S137 [derived] Solidarity cannot be farmed. Gains come only from wars won, time held and aid delivered, and each has a per-member limit through its own record.
