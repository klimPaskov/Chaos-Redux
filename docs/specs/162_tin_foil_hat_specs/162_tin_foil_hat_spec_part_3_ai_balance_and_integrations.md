# Event 162 Tin foil hat, part 3: AI, balance and integrations

## Probability tooling instruction

- E162-S063 [derived] Start with `hoi4.probability_inspect` on the invitation answer and the incident probability, use `hoi4.probability_analyze` with `analysis = sweep` over Dread and opinion, and `analysis = compare` after implementation. `chaosx_ai_probability_auditor` reviews the finished weights and stays read-only.

## AI behaviour

- E162-S064 [derived] An AI invitee accepts when its score is above its threshold. The score rises with Dread, with opinion of the founder, with a shared border with a Coalition member and with an alien event in its own history and falls with a differing ideology only mildly, so the coalition reads as fearful and not ideological.
- E162-S065 [derived] AI never joins when its Dread is below `tfh_ai.dread_floor`, never leaves in the first `tfh_ai.leave_lock` days and never accepts invitations from two coalitions at once.
- E162-S066 [derived] The AI founder wears the hat, runs Sky Watch Radar Ring first, Debunking Commission when Dread reaches Panic, and takes Hat Off only if Resolve is below `tfh_ai.hat_off_resolve` for `tfh_ai.hat_off_days` days.
- E162-S067 [derived] AI members run Alert Drill when they have spare manpower and Debunking Commission under Panic.
- E162-S068 [derived] AI Welcome Committee members run State Banquet when the Coalition is Panicked.

| Constant | Proposed value |
| --- | --- |
| `tfh_ai.dread_floor` | 20 |
| `tfh_ai.leave_lock` | 365 |
| `tfh_ai.hat_off_resolve` | 20 |
| `tfh_ai.hat_off_days` | 180 |

## Scenarios

| Scenario | Setup | Expected ordering | Limit to prove |
| --- | --- | --- | --- |
| E162-S069 [derived] Border neighbour with an alien event | Dread 60, shares a border with the founder | Accept above Decline | Accept at least 80 percent |
| E162-S070 [derived] Rival great power | Dread 25, hostile to the founder | Decline above Accept | Accept no more than 15 percent |
| E162-S071 [derived] Neutral small country | Dread 45, neutral opinion | Accept about equal to Decline | Accept between 35 and 65 percent |
| E162-S072 [derived] Member under Panic | Dread 80, Resolve 55 | Debunking Commission above Alert Drill | Debunking taken before Drill in at least 70 percent |

## Balance checks

- E162-S073 [derived] A member needs about 12 months of consumer goods and aluminium surplus to afford Radar Ring and Foil Reserve together. The costs are proportionate to a medium economy and not trivial for a minor.
- E162-S074 [derived] At `tfh_evo.incident_chance` 0.05 per month and two per year, a Panic country produces on average 0.6 incidents a year, so incidents are a nuisance and not a war engine.
- E162-S075 [derived] The coalition detection bonus is shared and capped by `tfh_coalition.detection`, so a large Coalition does not stack unlimited detection.
- E162-S076 [derived] The founder receives the hat once per leader. A repeat firing is not possible because the event is Fire-Once.

## Integrations

- E162-S077 [derived] Events 016, 025 and 043 are read through their existing completion flags for Dread input and no change is made to them. Event 043 is planned and its flag is read only if present.
- E162-S078 [derived] Chaos source awards for faction creation and war declarations belong to the shared sources. The event adds `tfh_chaos.found` once at the Coalition's creation, `tfh_chaos.incident` per friendly-fire incident and `tfh_chaos.vindicated` relief when Vindication resolves. No award duplicates a native amount.
- E162-S079 [derived] The proposed cluster is Alien Invasions, cluster 17, at Low severity. Unresolved.
- E162-S080 [derived] The faction template system supplies the coalition faction. The coalition's identity is the same with or without the Deeper Factions content.
- E162-S081 [derived] Every decision cost is quoted and paid through the universal cost modifier quote.
- E162-S082 [derived] The History tab gets a firing row with the United States and the Coalition as actors, one row per evolution and a row for the Vindication or Paranoia resolution. Event Details lists members, their Dread and Resolve and the incident log.
- E162-S083 [derived] No map mode is proposed.

| Constant | Proposed value |
| --- | --- |
| `tfh_chaos.found` | 4 |
| `tfh_chaos.incident` | 2 |
| `tfh_chaos.vindicated` | -6 |
