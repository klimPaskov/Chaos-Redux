# Event 166 The Custerdome, part 2: mechanics and values

Constants: `constant:custerdome.<key>`; fields that reject constants take a variable assigned from them. Values are proposals.

## Persistent values

| Value | Scope | Meaning |
| --- | --- | --- |
| Treasury | Global | The Dome's gate receipts, in political-power equivalents. Shown in the Accord window. |
| Accord membership | Per country flag | Member or not. |

No other meters. Dome Prosperity is a spirit, not a value.

## The Accord

Joining: any country not at war with a member and not under an Accord expulsion, for `join_pp` once. Members receive the national spirit Dome Prosperity (stability `prosperity_stability`, consumer goods `prosperity_consumer_goods`, factory output `prosperity_output`, research speed `prosperity_research`), scaled by a membership factor that grows from `prosperity_floor_factor` to 1 over `prosperity_ramp_months` after joining.

Breach: when a member declares war on another member (observed through the existing declaration hook, no new world iteration), the breaker is expelled, pays `breach_fine_pp`, gains Condemnation exposure, and each member of the Accord receives an opinion modifier toward the breaker and a sanction option through the diplomacy and sanctions systems. A member attacked by a non-member is protected by nothing but the Accord's opinion, so joining is not a military alliance.

## Treasury and dividends

Monthly inflow: `treasury_base` plus `receipt_per_duel` for each duel that month plus `receipt_per_member` times members. Monthly payout: `dividend_share` of the Treasury divided equally among members, per member capped at `dividend_cap_pp`. The host receives `host_dividend_factor` times a member share. Equilibrium: Treasury T satisfies inflow = payout, so T = inflow over `dividend_share`.

## Dome Duels

A member at war with another member (breach exempt because the war pre-dates joining, or arises with a non-member who joins) or with a non-member who agrees can submit the war to the Dome through the decision "Submit to the Dome", which asks the enemy. If both agree, the duel runs at once:
- Strength ratio r = own to enemy through the existing strength-ratio trigger.
- p_win = clamp(0.5 + `duel_slope` (0.2) times (r - 1), `duel_min` (0.2), `duel_max` (0.8)).
- Resolution: both sides sign white peace through the shared peace helper (no territory changes); the winner receives `duel_prize_pp` and a `duel_stability` bonus, the loser pays `duel_fee_pp` into the Treasury; receipts rise by `receipt_per_duel`.
- Allies of both sides are included in the white peace through the standard peace conference helper; no ally is left at war with a participant.
- Chaos: `chaos_per_duel` (-3).

A duel never moves a border. Territory wars remain possible outside the Dome and are the reason a duel is optional.

## Retirement

A country may retire to the Dome when it is a member, has been at peace for `retire_peace_days`, Chaos is below the ceiling, and its capital state is not occupied. The decision ends that country's campaign in the Dome victory ending. The country remains in the game for others as a member that keeps its spirit but whose AI no longer acts, unless the maintainer removes it from play (not proposed).

## Collapse

If Chaos is at or above `collapse_ceiling` for `collapse_months` consecutive monthly samples after the opening, the Dome closes: the Accord dissolves, each member receives a final payout of its share of the Treasury, Dome Prosperity ends, a news picture is shown, Chaos `chaos_collapse` (+10). The tag remains.

## Evolutions

- I Gate Receipts: members gain `market_trade_opinion` and consumer goods relief, Treasury inflow `+evo1_inflow`.
- II The Open Dome: members may move up to `settler_cap` civilians per month from a state with Food Security at famine or worse, or heavy air contamination, to the Dome, through the exact civilian transfer primitive with route proof; the Dome receives them as a reception state with its own food and capacity ledger; no cost beyond the primitive's.

## Constants table

| Key | Proposed |
| --- | --- |
| calm_ceiling | tier_0 maximum, 200 |
| allowed_breaches | 0 |
| site_retry_months | 6 |
| host_compensation_pp | 150 |
| host_dividend_factor | 2.0 |
| join_pp | 100 |
| prosperity_stability | 0.05 |
| prosperity_consumer_goods | -0.03 |
| prosperity_output | 0.02 |
| prosperity_research | 0.03 |
| prosperity_floor_factor | 0.25 |
| prosperity_ramp_months | 6 |
| breach_fine_pp | 150 |
| treasury_base | 200 |
| receipt_per_duel | 100 |
| receipt_per_member | 5 |
| dividend_share | 0.10 |
| dividend_cap_pp | 25 |
| duel_slope | 0.20 |
| duel_min / duel_max | 0.20 / 0.80 |
| duel_prize_pp / duel_fee_pp | 75 / 40 |
| duel_stability | 0.03 |
| retire_peace_days | 180 |
| pax_member_share | 0.75 |
| pax_peace_days | 360 |
| collapse_ceiling | 400 |
| collapse_months | 3 |
| evo1_months | 6 |
| evo1_inflow | 100 |
| evo2_months | 18 |
| evo2_ceiling | 150 |
| evo2_members | 8 |
| settler_cap | 5000 per month per member |
| market_trade_opinion | +10 between members |
| chaos_dome_opens | -15 |
| chaos_per_duel | -3 |
| chaos_collapse | +10 |
| chaos_member_month | -1 when at least half of the majors are members |
