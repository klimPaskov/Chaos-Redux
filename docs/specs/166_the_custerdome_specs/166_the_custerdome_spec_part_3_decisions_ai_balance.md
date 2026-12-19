# Event 166 The Custerdome, part 3: decisions, AI and balance

Category `custerdome_accord`, visible to every country once the Dome opens. Follow `chaos-redux-decisions-missions`; every decision has trigger tooltips and effect descriptions.

## Decisions

| Id | Availability | Cost | Effect |
| --- | --- | --- | --- |
| Join the Accord | Not a member, no war with a member, Dome open | `join_pp` | Membership and Dome Prosperity |
| Leave the Accord | Member | None | Leave, no fine, prosperity ends |
| Submit to the Dome | Member at war with a member or willing non-member | None | Asks the enemy; on yes, runs a duel |
| Retire to the Dome | Retirement test of part 2 | None | Victory ending for that country |
| Settler Charter | Evolution II, member | Primitive's costs | Moves civilians to the Dome |
| Charter the Dome | Host only, one time | None | Accepts the release (event option) |

The Accord window (part 4) is the main interface; decisions are its fallbacks and carry the tooltips.

## AI

- Host: accepts the Charter with weight `ai_charter_base` (70) minus 20 if at war and plus 10 if democratic, so most hosts accept.
- Joining: monthly MTTH-style weight (`chaos-redux-mtth`) per country, base `ai_join_base` 0.06 per month; times 2 when at peace, times 0.5 at war with a non-member, times 1.5 when Chaos is below 100, times 0.5 when the ideology is fascist or communist and times 0.8 for non-aligned; zero when at war with a member. A war-weary country (war exhaustion proxy: capital under threat) doubles the weight, because the Dome is an exit.
- Submit to the Dome: AI proposes when `strength_ratio` r is below `ai_duel_propose_r` (0.9) with weight 0.6, between 0.9 and 1.3 with weight 0.2, and never above 1.3. AI accepts when proposed to: r below 0.9 weight 0.8; 0.9 to 1.3 weight 0.5; above 1.3 weight 0.2 (the strong decline because they expect to win the war).
- Retire: AI major never retires (weight 0) before Pax, AI minors retire with weight `ai_retire_minor` 0.2 per month once eligible.
- Settler Charter: AI uses it for famine states with weight 0.5 per eligible state.
Review with `chaosx_ai_probability_auditor`; use `hoi4.probability_analyze` (compare) on duel acceptance and joining.

## Arithmetic

- Treasury equilibrium with N members and D duels per month: inflow = 200 + 5N + 100D; T = inflow over 0.10. For N = 20, D = 0: inflow 300, T = 3000, payout 300 per month, 15 PP per member. For N = 20, D = 2: inflow 500, T = 5000, payout 25 per member, which hits the cap; further inflow accumulates in the Treasury. For N = 5: inflow 225, payout 225, 45 per member capped to 25, so the Treasury grows until N grows.
- Time to equilibrium is roughly 1/dividend_share = 10 months (the Treasury relaxes by 10 percent of the gap per month), about 6.9 months to half the gap.
- Duel probability p_win = 0.5 + 0.2 (r - 1): r = 0.5 gives 0.40, r = 1 gives 0.50, r = 2 gives 0.70, r = 4 gives the maximum 0.80.
- Expected AI duel frequency with 3 wars between members per year: about 2 duels per year at default weights, so a Treasury surplus mostly accrues from the base inflow.
- Pax threshold: 6 of 8 majors (0.75), then 360 peaceful days: the earliest world ending is about 12 months after the Dome opens, so around January 1946 in the best case.
- Streak rarity: the Calm World tier (below 200) throughout 1944 is only reachable if wars end early or Chaos sources stay low; with default settings this is rare by design. Maintainers can estimate the rate by sweeping the starting 1944 Chaos and the monthly net change in `hoi4.mechanic_test`. The sampled rule accepts equality at 200 as a breach.

## Representative scenarios

| Scenario | Setup | Expected |
| --- | --- | --- |
| A | 12 calm samples, host USA at peace | Event fires on 1 January 1945, Montana released, USA receives compensation |
| B | Eleven calm samples and a breach in December | Path closed; no event |
| C | Host at war and occupied | Next site tried; with none valid the event retries then gives up |
| D | 6 majors join, peace holds 360 days | Pax Custeriana |
| E | Chaos returns to 420 for 3 samples | The Dome closes with the payout |
| F | AI at war with a member submits and loses | White peace, fee paid, Chaos -3 |
| G | Human Germany retires to the Dome | Victory ending for that player only |
