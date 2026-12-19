# Event 162 Tin foil hat, part 4: presentation, assets and achievements

Everything here is direction and not final localisation.

## Text direction

- E162-S084 [derived] Dry satire at the institution, never at the harmed. A press secretary explains the hat as a measure and the hat appears in the photographs of every following summit.
- E162-S085 [derived] Texts use a small number of concrete voices such as a radio operator, a ministry clerk and a baffled ambassador.
- E162-S086 [derived] Blocked tooltips name the missing item in plain words such as too little aluminium, too few radar sets or too little consumer goods.
- E162-S087 [derived] No text uses staged contrast formulas, archive or paperwork drama or labels itself a warning.

## Research gate

- E162-S088 [derived] Before final wording, Cold War civil defence, radar scare episodes, the history of the foil hat joke and real wartime sky-watching volunteers are researched for varied detail and the findings are handed to the localisation work. Sources go into the handoff and never into player-facing text.

## Portraits

- E162-S089 [derived] If the sitting United States leader at the time of implementation is a real person, the Tin Foil Hat portrait variant is a sourced portrait routed to `chaosx_portrait_creator`. It stays a pending source placeholder until the user supplies the HOI4-style final. This is marked `open` because the leader is decided at implementation.
- E162-S090 [derived] A fictional Welcome Committee chair, if the evolution is accepted, uses the generated portrait route.

## Assets

| Asset | Count | hoi4-imagegen family | Notes |
| --- | --- | --- | --- |
| E162-S091 [derived] Faction emblem | 2 | interface, faction icon | The Coalition and the Welcome Committee |
| E162-S092 [derived] Event pictures | 6 | picture, report event | Press conference with the hat, radar ring, sirens at night, a banquet table, vindication, paranoia |
| E162-S093 [derived] News pictures | 2 | picture, news event | The hat photograph and the first night of sirens |
| E162-S094 [derived] Idea icons | 7 | icon, idea 64x64 | Coalition charter, Alert Fatigue, Foil Hat Fashion, Told You So, Watchful Nation, Level Head, Open Arms |
| E162-S095 [derived] Leader trait icon | 1 | icon, trait | Tin Foil Hat |
| E162-S096 [derived] Decision and mission icons | 12 | icon, decision 32x32 | Nine decisions and three missions |
| E162-S097 [derived] Decision category pictures | 2 | picture, decision category | Sky Watch and the Welcome Committee |
| E162-S098 [derived] Super-event picture | 1 | picture, super-event | Only if accepted |
| E162-S099 [derived] Achievement icons | 3 triplets | picture, achievement | Completed, grey and not-eligible from one subject each |
| E162-S100 [derived] Not needed | 0 | flag, unit, focus | No flag, 3D unit or focus asset is required |

## Achievements

All three register through `docs/systems/custom_achievements.md` with a 64 by 64 completed icon plus grey and not-eligible variants.

| Key and title direction | Route and unlock | Disqualifiers | Tracking |
| --- | --- | --- | --- |
| E162-S101 [derived] ACH162_VINDICATED, told you so | The player is the founder and Evolution II resolves to Vindication with at least `ach162.members` members | A friendly-fire incident, a Take the Hat Off decision | Resolution flag and incident count stored |
| E162-S102 [derived] ACH162_LEVELHEAD, keep calm and carry on | The player is a member in Panic who completes A Quiet Night | A false alarm in the period | False alarm record stored |
| E162-S103 [derived] ACH162_BANQUET, set another place | The player is a Welcome Committee member and holds State Banquets for `ach162.banquet_years` years while the Coalition is Panicked | Joining the Coalition | Banquet record stored |

| Constant | Proposed value |
| --- | --- |
| `ach162.members` | 10 |
| `ach162.banquet_years` | 2 |
