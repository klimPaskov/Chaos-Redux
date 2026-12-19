# Event 155 Prophet, part 2: sayings, Hearing and tunable values

This part defines the twelve sayings, the three responses, the Hearing value, the oath rule and every tunable constant.
Constants are `script_constants` entries, read as `constant:<category>.<key>`.
Every value is a proposal for the maintainer and is tuned by the scenarios in part 4.
Modifier keys named below are working names and are confirmed against the installed modifiers documentation during implementation.

## Public values

- E155-S056 [derived] The mechanic shows two persistent values. Hearing is per country and measures how deeply the saying is kept. Reach is global and counts the countries the prophet has visited. All other state stays internal.
- E155-S057 [derived] Hearing runs from 0 to `prophet_hearing.max` and is shown on the country's saying spirit and in the country's Event Details row.
- E155-S058 [derived] Reach is shown in Event Details as visited countries over the visit budget and never as a Chaos value.

## Responses

- E155-S059 [derived] Heed adopts the saying in full with its benefit, burden and oath. Hearing starts at `prophet_hearing.start_heed`. It also pays the saying's one-time Heed cost.
- E155-S060 [derived] Keep Quietly adopts the saying at `prophet_response.quiet_share` of benefit and burden with no Heed cost and no oath. Hearing starts at `prophet_hearing.start_quiet`.
- E155-S061 [derived] Silence expels the stranger from the country and adopts no saying. The country receives the Silenced Road spirit for `prophet_silence.days` days with a stability loss of `prophet_silence.stability` and a war support loss of `prophet_silence.war_support`. Every country currently holding an active saying gains the opinion modifier Silenced the Prophet toward the silencer for `prophet_silence.opinion_days` days at `prophet_silence.opinion`.
- E155-S062 [derived] Silence is offered only while the country's Strife Score is above `prophet_response.silence_min_strife` or the country holds a faction leader or great power role. A calm minor country that hears him out has no plausible reason to expel him.
- E155-S063 [derived] The prophet cannot be harmed, delayed or detained. Silence only closes one country's road and he walks on at the end of the stay.

## Hearing

- E155-S064 [derived] Hearing rises by `prophet_hearing.monthly_gain` at each saying pulse when the country is not an aggressor in any war and the saying is Heeded. Keep Quietly gains half of that.
- E155-S065 [derived] Hearing falls by `prophet_hearing.war_loss` when the country declares a war it was not the target of, and by `prophet_hearing.occupation_loss` for each pulse in which the country holds an occupied state that is in open resistance.
- E155-S066 [derived] Hearing falls by `prophet_hearing.atrocity_loss` when the country starts an operation the Condemnation system records as an atrocity, or uses CBRN payloads.
- E155-S067 [derived] Each active saying schedules its own pulse event every `prophet_hearing.pulse_days` days. The pulse updates Hearing, checks the lapse and the oath state and reschedules itself. No all-country action drives it.
- E155-S068 [derived] At Hearing at or above `prophet_hearing.devout` the country is Devout. Devout unlocks the Pilgrim Road decision category and doubles the saying's benefit growth ceiling described in part 3.
- E155-S069 [derived] At Hearing at or below `prophet_hearing.lapse` the saying lapses. The spirit is removed and the country keeps only a one-time memory flag.

## The oath

- E155-S070 [derived] A Heeded saying carries one oath. Breaking the oath replaces the saying spirit with Broken Saying for `prophet_oath.broken_days` days, sets Hearing to 0 and applies a stability loss of `prophet_oath.stability` and a war support loss of `prophet_oath.war_support`.
- E155-S071 [derived] The oath is checked by a narrow hook on the native declaration of war that returns at once for any country without the oath flag. It is the only on-action the event adds.
- E155-S072 [derived] Every action that would break the oath shows the oath in its tooltip so the player is never surprised. AI strategies read the same flag.
- E155-S073 [derived] Keep Quietly carries no oath, so a country that wants the benefit without the promise chooses it and accepts the smaller effect.

## The twelve sayings

- E155-S074 [derived] A country receives one saying from the pool below. The weight of each eligible saying is `prophet_saying.weight_base` plus `prophet_saying.weight_fit` when its offered condition is true. A saying is excluded when it was given to any of the previous `prophet_saying.repeat_window` visits. Reckoning family sayings are eligible only from the evolution or Chaos gate in part 3.
- E155-S075 [derived] Swords Into Plows, Plowshares family. Offered when the country owns military factories above `prophet_saying.s01_factories` and is not in a defensive war. Benefit: construction speed `prophet_saying.s01_construction` and consumer goods reduction `prophet_saying.s01_goods`. Burden: military factory output loss `prophet_saying.s01_output_loss`. Oath: starting a war. Heed cost: queued military construction is cancelled and its civilian equivalent is refunded as construction capacity.
- E155-S076 [derived] The Granary Is Open, Plowshares family. Offered when the country has food pressure from the Famine system or exports resources. Benefit: food recovery from the Famine relief owner scaled by `prophet_saying.s02_food_recovery`. Burden: consumer goods demand increase `prophet_saying.s02_goods`. Oath: refusing a Famine relief request from a neighbour. Heed cost: a one-time transfer of `prophet_saying.s02_stock_share` of stockpiled fuel to the poorest neighbour through the Civilian Transfer owner.
- E155-S077 [derived] Debts Forgiven, Plowshares family. Offered when the country is an overlord or lends equipment. Benefit: opinion `prophet_saying.s03_opinion` with every subject and partner and cooperation gain for subjects. Burden: each subject gains autonomy at `prophet_saying.s03_autonomy_gain` per month. Oath: raising a subject's tribute or autonomy cost. Heed cost: all active equipment lend agreements are cancelled and the equipment is returned to the borrower.
- E155-S078 [derived] No Hand on the Surrendered, Mercy family. Offered when the country holds occupied states or runs camp operations. Benefit: resistance growth `prophet_saying.s04_resistance` and compliance growth `prophet_saying.s04_compliance` in occupied states. Burden: Camp Administration operations close and forced labor is unavailable while the saying is active. Oath: opening a camp or forced labor operation. Heed cost: active camps are drawn down through the Camp Administration owner, never deleted.
- E155-S079 [derived] Weapons Laid Down at Dusk, Mercy family. Offered when the country is at war. Benefit: stability `prophet_saying.s05_stability` and the Ceasefire Petition decision. Burden: army attack loss `prophet_saying.s05_attack_loss`. Oath: declaring a new war. Heed cost: `prophet_saying.s05_xp` army experience is spent as the cost of standing the units down.
- E155-S080 [derived] Treat the Enemy's Wounded, Mercy family. Offered when the country has recent military losses in the Deaths ledger above `prophet_saying.s06_losses`. Benefit: reinforcement rate `prophet_saying.s06_reinforce`. Burden: organisation recovery loss `prophet_saying.s06_org_loss` as medical stocks are shared. Oath: refusing a prisoner exchange. Heed cost: a `prophet_saying.s06_supply` supply convoy share is assigned to the field hospitals for the first month.
- E155-S081 [derived] Open Hands at the Border, Concord family. Offered when the country has at least two land neighbours. Benefit: opinion `prophet_saying.s07_opinion` with every land neighbour and trade bonus `prophet_saying.s07_trade`. Burden: defence in border states reduced by `prophet_saying.s07_defence`. Oath: closing a border or building a border fortification. Heed cost: border fortification construction queued in border states is cancelled.
- E155-S082 [derived] One Table, Concord family. Offered when the country is at war and at least one enemy has Hearing of its own. Benefit: the Offer the One Table decision, which opens a mediation through the White Peace owner. Burden: stability loss `prophet_saying.s08_stability` while the table stands and no seat is filled. Oath: leaving a peace conference without a deal. Heed cost: political power and a diplomatic envoy cost scaled by `prophet_saying.s08_envoy`.
- E155-S083 [derived] Mediator's Mantle, Concord family. Offered when the country is at peace with relations above `prophet_saying.s09_relations` with two countries at war with each other. Benefit: one mediation per `prophet_saying.s09_cooldown` days. Burden: the country cannot join a faction. Oath: joining a faction. Heed cost: the country leaves any faction it belongs to, so Heed is offered only when the country is not a faction leader.
- E155-S084 [derived] Every Flag Is Folded, Reckoning family. Offered only to overlords. Benefit: Chaos relief through the liberation owner when subjects move toward freedom and opinion `prophet_saying.s10_opinion` with every released country. Burden: each subject moves one autonomy level toward freedom at Heed. Subjects already at the lowest level are released through the Liberation Release Coordinator. Oath: re-subjugating a released country. Heed cost: the resource income of the freed subjects.
- E155-S085 [derived] Ashes Remembered, Reckoning family. Offered when the country holds CBRN stockpiles or has air contamination above `prophet_saying.s11_air`. Benefit: decontamination of `prophet_saying.s11_decon` per month in the country's states and a Condemnation reduction of `prophet_saying.s11_condemnation`. Burden: `prophet_saying.s11_stock_share` of CBRN payload lots are destroyed and CBRN raids are unavailable. Oath: any CBRN use. Heed cost: the destruction cost is paid in industrial capacity for `prophet_saying.s11_days` days.
- E155-S086 [derived] The Last Weapon, Reckoning family. Offered when the country holds nuclear weapons or a nuclear project. Benefit: the Chaos relief in part 5, a Condemnation reduction `prophet_saying.s12_condemnation` and stability `prophet_saying.s12_stability`. Burden: the country's nuclear arsenal is dismantled and nuclear projects are cancelled. Oath: any nuclear use or test. Heed cost: the dismantlement takes `prophet_saying.s12_days` days of industrial capacity.
- E155-S087 [derived] Every Heed cost and burden uses a different resource from the others, so no two sayings can be paid by the same stockpile. Political power is used in one saying only.
- E155-S088 [derived] Benefits and burdens are set to be felt, not decorative. A benefit or burden below `prophet_saying.min_effect` is not allowed in tuning.

## Pilgrim Road

- E155-S089 [derived] A Devout country can use the Pilgrim Road decision category. Its decisions are in part 3.
- E155-S090 [derived] Devout doubles the ceiling of the saying's benefit growth. Each pulse above the Devout threshold adds `prophet_hearing.devout_growth` of the benefit up to the doubled ceiling, and falling below the threshold removes the growth at once.

## Tunable constants

- E155-S091 [derived] Route and stay constants.

| Constant | Proposed value | Meaning |
| --- | --- | --- |
| `prophet_route.origin_min_states` | 3 | Smallest country that can host the origin |
| `prophet_route.min_visits` | 12 | Floor on the visit budget |
| `prophet_route.world_share` | 0.5 | Share of existing countries visited |
| `prophet_route.max_visits` | 45 | Cap on the visit budget |
| `prophet_route.sea_hop_regions` | 2 | Reach of a sea crossing |
| `prophet_route.weight_floor` | 15 | Floor weight of a calm candidate |
| `prophet_stay.rumour_days` | 14 | Lead time of the rumour event |
| `prophet_stay.base_days` | 20 | Base stay |
| `prophet_stay.war_days` | 10 | Extra stay per active war |
| `prophet_stay.max_days` | 60 | Cap on one stay |
| `prophet_stay.answer_days` | 10 | Time a human has to answer |

- E155-S092 [derived] Hearing, oath and silence constants.

| Constant | Proposed value | Meaning |
| --- | --- | --- |
| `prophet_hearing.max` | 100 | Top of Hearing |
| `prophet_hearing.start_heed` | 60 | Starting Hearing after Heed |
| `prophet_hearing.start_quiet` | 30 | Starting Hearing after Keep Quietly |
| `prophet_hearing.monthly_gain` | 4 | Gain per pulse |
| `prophet_hearing.pulse_days` | 30 | Pulse interval |
| `prophet_hearing.war_loss` | 40 | Loss when aggression starts |
| `prophet_hearing.occupation_loss` | 5 | Loss per pulse with open resistance |
| `prophet_hearing.atrocity_loss` | 60 | Loss for an atrocity or CBRN use |
| `prophet_hearing.devout` | 70 | Devout threshold |
| `prophet_hearing.devout_growth` | 0.05 | Benefit growth per pulse while Devout |
| `prophet_hearing.lapse` | 15 | Lapse threshold |
| `prophet_oath.broken_days` | 365 | Broken Saying duration |
| `prophet_oath.stability` | -0.15 | Stability factor of Broken Saying |
| `prophet_oath.war_support` | -0.10 | War support factor of Broken Saying |
| `prophet_silence.days` | 180 | Silenced Road duration |
| `prophet_silence.stability` | -0.10 | Silenced Road stability factor |
| `prophet_silence.war_support` | -0.05 | Silenced Road war support factor |
| `prophet_silence.opinion` | -25 | Opinion toward the silencer |
| `prophet_silence.opinion_days` | 365 | Opinion duration |
| `prophet_response.quiet_share` | 0.5 | Share of effect under Keep Quietly |
| `prophet_response.silence_min_strife` | 40 | Strife needed to offer Silence |

- E155-S093 [derived] Saying constants. Negative signs mark a loss that is applied as a negative modifier.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `prophet_saying.weight_base` | 100 | `prophet_saying.weight_fit` | 300 |
| `prophet_saying.repeat_window` | 4 | `prophet_saying.min_effect` | 0.10 |
| `prophet_saying.s01_construction` | 0.25 | `prophet_saying.s01_goods` | -0.05 |
| `prophet_saying.s01_output_loss` | -0.15 | `prophet_saying.s01_factories` | 12 |
| `prophet_saying.s02_food_recovery` | 0.30 | `prophet_saying.s02_goods` | 0.08 |
| `prophet_saying.s02_stock_share` | 0.20 | `prophet_saying.s03_opinion` | 30 |
| `prophet_saying.s03_autonomy_gain` | 0.30 | `prophet_saying.s04_resistance` | -0.35 |
| `prophet_saying.s04_compliance` | 0.35 | `prophet_saying.s05_stability` | 0.10 |
| `prophet_saying.s05_attack_loss` | -0.10 | `prophet_saying.s05_xp` | 25 |
| `prophet_saying.s06_reinforce` | 0.25 | `prophet_saying.s06_org_loss` | -0.10 |
| `prophet_saying.s06_losses` | 200 | `prophet_saying.s06_supply` | 0.10 |
| `prophet_saying.s07_opinion` | 25 | `prophet_saying.s07_trade` | 0.15 |
| `prophet_saying.s07_defence` | -0.10 | `prophet_saying.s08_stability` | -0.05 |
| `prophet_saying.s08_envoy` | 1 | `prophet_saying.s09_relations` | 25 |
| `prophet_saying.s09_cooldown` | 180 | `prophet_saying.s10_opinion` | 40 |
| `prophet_saying.s11_air` | 10 | `prophet_saying.s11_decon` | 1.0 |
| `prophet_saying.s11_condemnation` | -0.30 | `prophet_saying.s11_stock_share` | 0.50 |
| `prophet_saying.s11_days` | 120 | `prophet_saying.s12_condemnation` | -0.50 |
| `prophet_saying.s12_stability` | 0.15 | `prophet_saying.s12_days` | 180 |
