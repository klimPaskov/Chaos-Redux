# Event 139 Mysterious creature, part 3: decisions, AI and balance

Category `mysterious_creature_hunt`, visible to the host. Every decision has trigger tooltips and effect descriptions; follow `chaos-redux-decisions-missions`.

## Decisions

| Id | Cost | Effect | Cooldown |
| --- | --- | --- | --- |
| Organize a Hunt | `hunt_manpower_k` manpower, `hunt_equipment` small arms | Trail gain Hunters in the creature's last-fed region | `response_cooldown_days` (15) |
| Lay Traps | One civilian factory of construction time in the region, `trap_pp` | Delayed Trail gain Traps | 15 |
| Set Bait | `bait_pp`, `bait_consumer_goods_share` of civilian output for 10 days | Trail gain Bait | 15 |
| Aerial Search | `aerial_fuel` fuel, requires at least `aerial_aircraft` aircraft of any type in stockpile or wings | Trail gain Aerial | 15 |
| Night Watch | One division stationed in the state for `watch_days` | Protection of that state | None (stationing) |
| Compensate Farmers | `compensate_pp` | Fear gain reduced by 50 percent for 30 days | 45 |
| Call the Master Tracker | `tracker_pp`, once | Advisor, Knowledge bonus | Once |
| Study the Carcass | After a slain creature | Spoils | Once |

Mission: Corner the Beast, defined in part 2.

Decisions need no new window; a decision-category tooltip shows Fear, the creature's last-fed state, the last Sighting and the Knowledge hint text.

## AI

AI hosts use one scripted effect per cycle with `ai_will_do` weights per response:
- Base weights equal: Hunters `ai_hunters` 40, Traps 25, Bait 20, Aerial 20 (if aircraft), Night Watch 15.
- Knowledge multiplies the weakness response by `ai_knowledge_factor` 3 at the reveal threshold.
- Manpower reserve below `ai_manpower_floor_k` zeros Hunters.
- At war with a major, all weights halve; Hysteria restores them to full.
- Corner the Beast: AI commits the nearest `corner_divisions` reserve divisions when Trail is 100 and the state is not a front.
Use the shared MTTH approach (`chaos-redux-mtth`) if the weights clutter `ai_will_do`. Review with `chaosx_ai_probability_auditor`.

## Arithmetic

- Fear unmanaged: 3 cycles per month at 4 each = 12 per month, minus decay 6 when no feeding (none), so +12 per month; Panic at month 4, Hysteria at month 7, full Fear at month 9.
- Trail with one response on cooldown: 2 uses per month; Hunters 20 per month minus cool 4 gives +16, so about 6.3 months to 100. With two different responses +32 per month, about 3.2 months.
- Species effect: weakness doubles that response's gain (Hunters on Pack: 20 per use); correct play reaches 100 in about 3 months with one response and 1.6 months with two.
- Final roll: 0.60 base; with the weakness used last: 0.85; with two extra divisions: 0.89. The expected number of tries to slay with 0.85 is 1.18.
- Failed confrontation: Trail 100 down to 70, then 2 more uses to re-corner, about 2 weeks.
- Expected deaths: 200 ppm on a 1.5M state is 300 residents per feeding; a 9-month unmanaged hunt is 27 feedings, about 8100 deaths, far below the one-million-deaths-per-Chaos-point step, so the harm stays local and the Chaos effect comes from the fixed gains only.

## Representative scenarios

| Scenario | Setup | Expected |
| --- | --- | --- |
| A | AI USA, plenty of manpower, Mountain Stalker | AI slays in about 4 months; Fear peaks near 40 |
| B | AI USSR at war on three fronts, Wing | Weights halve; Trail at about 55 by month 6; creature spreads to a neighbor at month 8 with Trail below 60 |
| C | Player UK, island, Marsh Thing, uses Hunters only (its resistance) | Trail gain 5 per use; roughly 10 months; the player must find Traps through Knowledge |
| D | Player with no spare divisions | Night Watch impossible; Bait and Compensate Farmers keep Fear below Hysteria |
| E | Evolution I active, Burrower | Bait doubled, Night Watch resisted; learn penalty makes failing responses costly |
| F | Evolution II, Brood | Three Trails to clear; expected 2.5 times the total effort |

Use `hoi4.probability_analyze` (sweep on `corner_base`, simulate on species draw and spread) and `hoi4.mechanic_test` on Fear and Trail arithmetic. Preserve before and after weights if tuning changes them.
