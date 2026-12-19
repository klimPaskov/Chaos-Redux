# Event 144 Freedom or Death, part 2: settlement, the Front and tunable values

This part defines how each overlord answers, how simultaneous wars are kept safe, how the National Liberation Front behaves and every constant.
Constants are `script_constants` entries read as `constant:<category>.<key>`.
Outcome names follow Event 063 part 2 and are reused through its settlement primitive.

## Public values

- E144-S048 [derived] The mechanic shows two persistent values. Front Solidarity is a number from 0 to 100 on the faction. Free Count is the number of declarers that are currently independent over the number that declared. All other state stays internal.

## Posture and overlord stance

- E144-S049 [derived] A declarer's posture follows its pressure. It is Conciliatory below `fod_settle.guarded_min`, Guarded from there to below `fod_settle.defiant_min` and Defiant at and above `fod_settle.defiant_min`.
- E144-S050 [derived] An overlord answers each declarer with one of four stances. Accept recognises the independence. Reform offers a Dominion Charter that keeps the subject on better terms. Buy Out pays to make the subject withdraw its declaration. Fight refuses.
- E144-S051 [derived] A human overlord receives one summary event and a decision board named The Declarations that lists every pair for `fod_settle.answer_days` days. A pair left unanswered takes the AI stance. AI overlords answer every pair at once.
- E144-S052 [derived] The subject's final posture is shown to the overlord only as the three bands, so the number behind it stays hidden.

## Outcomes

- E144-S053 [derived] Negotiated separation. Accept with a Conciliatory or Guarded declarer. Ordinary terms follow through the Event 063 aftermath and the overlord's opinion of the subject rises by `fod_settle.negotiated_opinion`.
- E144-S054 [derived] Unilateral separation with recognition. Accept with a Defiant declarer. The subject is independent and the overlord's opinion of it falls by `fod_settle.unilateral_opinion`.
- E144-S055 [derived] Retained under a Dominion Charter. Reform is accepted by a declarer with probability falling as pressure rises, drawn by the weights in part 4. On acceptance the subject stays a subject at the Dominion level, leaves the Front and receives the Dominion Charter spirit. On refusal the pair becomes Contested.
- E144-S056 [derived] Withdrawn declaration. Buy Out succeeds only for a declarer with pressure below `fod_settle.buyout_max_pressure`. The subject leaves the Front, keeps its status and holds the Bought Loyalty spirit for `fod_settle.buyout_days` days with autonomy gain raised.
- E144-S057 [derived] Contested separation without war. Fight when the war gate is full or the overlord cannot afford a war creates the Contested state of Event 063 part 2. The pair enters the war queue below and also becomes a war automatically after `fod_settle.contested_days` days unless one side recognises the other first.
- E144-S058 [derived] Armed refusal. Fight with a free war gate creates a war of independence. The declarer has the liberation wargoal and the overlord has the subjugation wargoal. Forces and territory are the actual ones and no generic army appears.
- E144-S059 [derived] War outcomes follow Event 063: a Front victory sets the subject free permanently, a negotiated or mediated peace follows the White Peace owner, an overlord victory restores the subject status at the autonomy the peace sets and gives the overlord `fod_settle.victory_stability`, and a Front member that ceases to exist is removed from Free Count.

## The war gate

- E144-S060 [derived] An overlord can hold at most `fod_war_gate.max_wars` simultaneous independence wars started by this event. A further Fight becomes Contested and joins that overlord's queue.
- E144-S061 [derived] The queue promotes its oldest pair to a war every `fod_war_gate.stagger_days` days while the overlord holds fewer than the maximum, driven by the overlord's own delayed event.
- E144-S062 [derived] The world starts at most `fod_war_gate.daily_cap` independence wars of this event on any single day. Wars beyond that start on the following days in pressure order so a mass firing never produces one spike of war declarations.
- E144-S063 [derived] An overlord calls allies into at most `fod_war_gate.ally_calls` independence wars at once. A pair that exceeds this stays a war of the overlord alone.
- E144-S064 [derived] The gate keeps the world playable and still produces many simultaneous wars. Mass wars are the content and the gate controls their speed and breadth.

## The Front

- E144-S065 [derived] Solidarity starts at `fod_front.start`. It rises by `fod_front.win_gain` when a member wins its independence war, by `fod_front.hold_gain` for each member that stays independent for `fod_front.hold_days` days and by `fod_front.aid_gain` for each Front aid decision that reaches a member in a war. It falls by `fod_front.capitulate_loss` when a member capitulates, by `fod_front.separate_loss` when a member leaves through a Reform or a Buy Out and by `fod_front.infight_loss` when two members go to war with each other.
- E144-S066 [derived] Every Solidarity change is applied by the event that caused it and never by a periodic scan. Each member schedules its own hold event.
- E144-S067 [derived] At or above `fod_front.solid_min` the Front is Solid. Members share supply as allies do, receive research sharing worth `fod_front.research_share` and gain war support `fod_front.solid_ws`.
- E144-S068 [derived] Between `fod_front.fractured_max` and `fod_front.solid_min` the Front is Strained and gives no bonus.
- E144-S069 [derived] Below `fod_front.fractured_max` the Front is Fractured and each member loses war support `fod_front.fractured_ws`. Each overlord receives one Dominion Charter offer to a Front member in the first month of a Fractured Front, to use or ignore.
- E144-S070 [derived] A member may leave the Front through the decision in part 3. Leaving costs stability `fod_front.leave_stability` and ends the Front's bonuses for that member.
- E144-S071 [derived] When fewer than `fod_front.min_members` members remain, the Front dissolves, its bonuses end and its history is kept in Event Details.

## Tunable constants

- E144-S072 [derived] Pool, pressure and declaration constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `fod_pool.min_subjects` | 5 | `fod_pressure.base` | 20 |
| `fod_pressure.autonomy_weight` | 40 | `fod_pressure.strength_weight` | 30 |
| `fod_pressure.war_weight` | 10 | `fod_pressure.war_cap` | 30 |
| `fod_pressure.unstable_weight` | 15 | `fod_pressure.unstable_below` | 0.5 |
| `fod_pressure.ideology_weight` | 15 | `fod_pressure.opinion_weight` | 5 |
| `fod_pressure.chaos_weight` | 5 | `fod_pressure.garrison_weight` | 5 |
| `fod_pressure.garrison_cap` | 20 | `fod_pressure.recent_release` | 30 |
| `fod_pressure.recent_days` | 365 | `fod_pressure.link_weight` | 10 |
| `fod_pressure.declare_threshold` | 50 | `fod_pressure.floor_share` | 0.7 |
| `fod_pressure.hard_floor` | 20 | `fod_pressure.loyal_stability` | -0.10 |
| `fod_front.autonomy_bonus` | 0.2 | | |

- E144-S073 [derived] Settlement and war gate constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `fod_settle.answer_days` | 10 | `fod_settle.guarded_min` | 45 |
| `fod_settle.defiant_min` | 75 | `fod_settle.negotiated_opinion` | 20 |
| `fod_settle.unilateral_opinion` | -30 | `fod_settle.buyout_max_pressure` | 60 |
| `fod_settle.buyout_days` | 730 | `fod_settle.contested_days` | 120 |
| `fod_settle.victory_stability` | 0.10 | `fod_war_gate.max_wars` | 4 |
| `fod_war_gate.stagger_days` | 21 | `fod_war_gate.daily_cap` | 6 |
| `fod_war_gate.ally_calls` | 3 | | |

- E144-S074 [derived] Front constants.

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `fod_front.start` | 60 | `fod_front.win_gain` | 8 |
| `fod_front.hold_gain` | 2 | `fod_front.hold_days` | 90 |
| `fod_front.aid_gain` | 1 | `fod_front.capitulate_loss` | 10 |
| `fod_front.separate_loss` | 6 | `fod_front.infight_loss` | 15 |
| `fod_front.solid_min` | 70 | `fod_front.fractured_max` | 40 |
| `fod_front.research_share` | 0.20 | `fod_front.solid_ws` | 0.10 |
| `fod_front.fractured_ws` | -0.10 | `fod_front.leave_stability` | -0.05 |
| `fod_front.min_members` | 3 | | |
