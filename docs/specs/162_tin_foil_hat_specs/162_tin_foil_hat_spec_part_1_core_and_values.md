# Event 162 Tin foil hat, part 1: core flow, targeting and values

This part defines who takes part, the two public values, the coalition and every tunable constant for the base event.
Part 2 owns evolutions, decisions and missions.
Constants are `script_constants` entries read as `constant:<category>.<key>`.

## Premise and targeting

- E162-S018 [locked] Alien fears lead the United States to form an anti-alien coalition, with its leader adopting a tin foil hat. Basis: catalog row 162.
- E162-S019 [derived] The event is selectable only when the United States exists, is independent, is not capitulated and is not the target of an open liberation or capital relocation plan. The country is the founder and always the coalition's first leader.
- E162-S020 [derived] The leader is the sitting United States country leader at the firing day. The leader receives the Tin Foil Hat trait. A later change of leader moves the trait to the successor through the on-leader-change hook of the founder only, so no all-country scan is used.
- E162-S021 [derived] When the United States already leads a faction, the Anti-Alien Coalition is created as a second faction membership only if the engine allows it. Otherwise the founder's existing faction gains the Coalition charter spirit and every member receives the same Dread and Resolve values. Which of the two applies is `open` and defaults to the charter route.
- E162-S022 [derived] Invitations go to countries ranked by Alien Dread, opinion of the founder and shared borders, not by ideology. The count is `tfh_coalition.invites` and each recipient answers by the weights in part 3.
- E162-S023 [derived] A human United States receives an event that names the hat, offers Wear It or Decline and gives the coalition's decisions. A Decline fires no coalition and the event ends with a small Chaos note. A human invitee decides by popup.
- E162-S024 [derived] If the United States is human and declines, or does not exist, no substitute founder is chosen and the event is unselectable. The event never picks another country.

## Public values

- E162-S025 [derived] Two values are shown on the founder and every member. Alien Dread is a number from 0 to 100 and measures how afraid the country is. Coalition Resolve is a number from 0 to 100 and measures how committed the member is.
- E162-S026 [derived] Dread starts from `tfh_dread.base`. It rises by `tfh_dread.alien_event` for each completed alien-themed Chaos Redux event the country has seen, with Events 016, 025 and 043 recorded by their existing flags, by `tfh_dread.neighbour` for each neighbour in the Coalition and by `tfh_dread.news` for each Tin Foil Hat news item received. It falls by `tfh_dread.calm` for each year without an alien event and by `tfh_dread.debunk` when the Debunking Commission reports.
- E162-S027 [derived] Resolve starts at `tfh_resolve.start` and rises by `tfh_resolve.drill` for each completed Sky Watch drill and by `tfh_resolve.leader` while the leader wears the hat. It falls by `tfh_resolve.false_alarm` for each false alarm and by `tfh_resolve.cost` when a member pays a coalition levy.
- E162-S028 [derived] Dread bands are Uneasy below `tfh_dread.alarmed_min`, Alarmed from there to below `tfh_dread.panic_min` and Panic from there. Panic gives stability `tfh_dread.panic_stability` and the extra radar production listed in part 2.
- E162-S029 [derived] Every change is applied by the event or decision that caused it. There is no daily, weekly or monthly all-country action.

## The hat

- E162-S030 [derived] Tin Foil Hat is a country leader trait. It gives Resolve to the country, small research speed in radar and electronics `tfh_hat.radar_research` and a diplomatic penalty `tfh_hat.opinion` with countries whose Dread is below `tfh_hat.sceptic_below`.
- E162-S031 [derived] The leader's portrait receives an added hat layer only where the portrait route allows it. A real leader's portrait is a sourced portrait through `chaosx_portrait_creator` and the user supplies the HOI4-style final. Which leader needs it is determined at implementation and is `open`. No placeholder is wired as final.
- E162-S032 [derived] The humour is dry satire at the leader and the institution. No text makes light of anyone harmed by an alien event.

## Coalition

- E162-S033 [derived] The Anti-Alien Coalition is a faction created from a faction template named for it. Its leader is the United States. Members share Dread and Resolve rules and, while Resolve is above `tfh_coalition.solid_min`, a shared radar network bonus to detection `tfh_coalition.detection`.
- E162-S034 [derived] A Coalition member that has paid levies without an alien event for `tfh_coalition.fatigue_days` days takes the Alert Fatigue spirit, which reduces its Resolve gain until the next alien event.
- E162-S035 [derived] A member may leave by decision. Leaving costs `tfh_coalition.leave_stability` stability.

## Constants

| Constant | Proposed value | Constant | Proposed value |
| --- | --- | --- | --- |
| `tfh_coalition.invites` | 8 | `tfh_coalition.solid_min` | 60 |
| `tfh_coalition.detection` | 0.15 | `tfh_coalition.fatigue_days` | 365 |
| `tfh_coalition.leave_stability` | -0.05 | `tfh_dread.base` | 15 |
| `tfh_dread.alien_event` | 20 | `tfh_dread.neighbour` | 3 |
| `tfh_dread.news` | 2 | `tfh_dread.calm` | 5 |
| `tfh_dread.debunk` | 10 | `tfh_dread.alarmed_min` | 35 |
| `tfh_dread.panic_min` | 70 | `tfh_dread.panic_stability` | -0.05 |
| `tfh_resolve.start` | 40 | `tfh_resolve.drill` | 3 |
| `tfh_resolve.leader` | 1 | `tfh_resolve.false_alarm` | -8 |
| `tfh_resolve.cost` | -2 | `tfh_hat.radar_research` | 0.10 |
| `tfh_hat.opinion` | -10 | `tfh_hat.sceptic_below` | 30 |
