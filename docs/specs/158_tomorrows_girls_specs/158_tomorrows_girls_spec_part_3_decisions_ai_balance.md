# Event 158 Tomorrow's Girls, part 3: decisions, AI and balance

## Decisions (category tomorrows_girls_dossier, one per host)

| Id | Cost | Effect |
| --- | --- | --- |
| Interview | `investigation_pp` plus Records price | Reveals one chosen slot (kind Records) |
| Night Watch | `investigation_pp` plus Rest price | Reveals the Rest slot |
| Listen Closely | `investigation_pp` plus Pitch price | Reveals the Pitch slot |
| Search Belongings | `investigation_pp` plus Trace price | Reveals the Trace slot |
| Welcome | Free | Verdict Welcome |
| Quarantine | `quarantine_pp` | Verdict Quarantine |
| Reconsider | `revoke_pp` or `release_pp` | Reverses the standing verdict once per `reconsider_cooldown_days` |
| Share Findings | `share_pp` | Gift one free reveal to an ally's Girl |
| Jam the Broadcast | Radio-industrial cost (civilian factory time through the real build queue) | Halves Euphoria for `jam_days` |

All investigation decisions have one cooldown (`investigation_cooldown_days`) shared by the host. The window shows state through tooltips with the standard trigger tooltips for each cost and requirement. Missions: none; the Arrival war uses ordinary wargoals.

## AI judgement

AI hosts do not use a separate script. They run one scripted effect that for each of their Girls runs `ai_investigations` investigations over random unrevealed slots at the cooldown cadence and renders a verdict when the window has `ai_decide_days` left (after `ai_investigations` slots are read):
- Count present tells among those read, k, over n read.
- Alien verdict if the likelihood ratio 2.8^k times 0.4^(n-k) times the prior odds exceeds `ai_quarantine_odds` (default 1.0), computed with fixed-point variables precomputed in a lookup constant table.
- Add noise: a random flip with probability `ai_noise` (0.05).
- Authoritarian ideologies use `ai_quarantine_odds` times 0.75 (quicker to quarantine) and democracies times 1.5 (slower, more cautious), which reproduces the shared Chaos Redux ideological flavor without a new system.

## Accuracy arithmetic

Per Girl, prior odds 1 (4 of 8 aliens).
- Perfect reading of all 4 slots: likelihood ratio by k present: 0.0256 (k=0), 0.179 (1), 1.254 (2), 8.78 (3), 61.5 (4). Rule: alien when k at least 2. Alien Girl classified correctly: P(k at least 2 | 0.70) = 1 - 0.0081 - 0.0756 = 0.916. Human Girl classified correctly: P(k at most 1 | 0.25) = 0.316 + 0.422 = 0.738. Overall 0.827, so about 1.4 of 8 Girls misjudged when every host reads everything.
- AI reading 3 slots: alien correct 0.441 + 0.343 = 0.784; human correct 0.422 + 0.422 = 0.844; overall 0.814 before noise, about 0.79 with `ai_noise` 0.05.
- Misjudged aliens welcomed per run, expected: alien_count 4 times (1 - 0.79 alien-side) ~ 0.9. Probability that at least one alien stays welcomed in an all-AI world: 1 - 0.784^4 = 0.62.
- Contact growth with one welcomed alien: 4 per month, reaching 100 in 25 months. With two: 12.5 months. With three: 8.3. A late discovery is rescuable: quarantining an alien lowers Contact by 25 immediately.
- Arrival probability in an all-AI world with default settings: roughly 55 to 60 percent over three years, less with Reconsider use. A player who reads all four slots lowers it, which is the intended skill reward.

## Representative scenarios

| Scenario | Setup | Expected |
| --- | --- | --- |
| A | Player host, reads all 4 slots, rules by k at least 2 | 83 percent correct; a wrong alien welcome can be reversed once Contact rises |
| B | Player host, skips investigation (Welcome all) | Signal Euphoria benefits; Arrival eventually if the Girl is alien (50 percent) |
| C | Player quarantines on any present tell | Over-quarantine: human Girl with at least one present tell is 0.68, so the player quarantines 68 percent of human Girls wrongly, Witch Hunt risk |
| D | Two players share findings | Each gets one free read; accuracy rises to about 0.88 over four slots |
| E | AI democracy host, `ai_quarantine_odds` 1.5 | More welcome mistakes, slower Arrival than for an authoritarian host |
| F | All aliens quarantined by month 6 | Signal Fades ending |

Probability reviews use `hoi4.probability_analyze` (sweep over `tell_present_alien` and `tell_present_human`), preserved baseline and after, and `chaosx_ai_probability_auditor` for the AI judgement effect.
