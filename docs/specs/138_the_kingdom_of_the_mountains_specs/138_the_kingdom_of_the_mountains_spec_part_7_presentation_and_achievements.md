# Event 138 The Kingdom of the Mountains, part 7: presentation, assets and achievements

Everything here is direction.
No final localisation, quotation, slogan or audio choice is fixed by this part.

## Text direction

- E138-S203 [derived] The founding is told from a high valley that has just agreed on a flag, and the host events are told from border towns, pass guards and village councils. The founder's former capital is never the narrator.
- E138-S204 [derived] The Republic speaks with confidence and mountain practicality. The event name promises a kingdom under a republic, and the tone allows one dry joke about a republic that is already planning its crown. Plebiscites are treated seriously, since people vote on whether they belong somewhere.
- E138-S205 [derived] Matching states hold real communities with their own histories. Text never claims that a whole mountain people wants the Republic, never names a real minority as a political bloc and never uses a real ethnic claim as a justification. Mood is shown through local detail such as a toll gate, a pasture dispute or a bell that rings in the wrong order.
- E138-S206 [derived] Host options read as three temperaments. Allow is the council that decides to let the valley decide. Contest is the garrison that counts the ballots twice. Suppress is the ministry that remembers its borders in detail.
- E138-S207 [derived] Blocked tooltips name the missing item in plain words such as too few trucks, too few artillery pieces, too little army experience, too little construction capacity or no divisions available to garrison.
- E138-S208 [derived] No text uses staged contrast formulas, archive scenes or paperwork drama and no text labels itself a warning.

## Research gate

- E138-S209 [derived] Before final wording, highland customs, assembly traditions and mountain place vocabulary of the Alps, the Caucasus, the Pyrenees, the Carpathians and the Himalaya are researched and sourced, and the findings are handed to the localisation work. Sources are recorded in the implementation handoff and never as player-facing text.

## Super-event

- E138-S210 [derived] A single super-event is proposed for the coronation of the Kingdom of the Mountains under Evolution II. Quote, remark and music research is routed to `chaos-redux-super-events` and the matching researcher agents and is not written here. It is `open` until the maintainer accepts it.

## Asset inventory

| Asset | Count | hoi4-imagegen family | Notes |
| --- | --- | --- | --- |
| E138-S211 [derived] Flags | 3 designs in 3 sizes | flag | Republic, Kingdom and Federation, each as a flat design with normal, medium and small sizes. All are fictional designs and need no historical reference |
| E138-S212 [derived] Portraits | 2 | portrait | A fictional monarch and a fictional chancellor, produced and processed by `chaosx_portrait_creator` through the fictional generated route. Marked as the only portraits in the package |
| E138-S213 [derived] Focus icons | 20 | icon, focus 94x86 | One per focus in part 3 |
| E138-S214 [derived] Idea icons | 9 | icon, idea 64x64 | Peaks Doctrine, Roof of the World, four Highland Question moods, Highland Network, Seat of the Crown, Federal Charter |
| E138-S215 [derived] Decision and mission icons | 13 | icon, decision 32x32 | Ten decisions and three missions |
| E138-S216 [derived] Decision category pictures | 2 | picture, decision category | The Highland Banner and the Highland Question |
| E138-S217 [derived] Event pictures | 7 | picture, report event | Founding banner on a summit, host border town, plebiscite hall, suppressed vote, coronation, union of ranges, the Roof of the World |
| E138-S218 [derived] News pictures | 3 | picture, news event | The banner raised, the valley that voted, the crown carried up |
| E138-S219 [derived] Super-event picture | 1 | picture, super-event | Only if the super-event is accepted |
| E138-S220 [derived] Achievement icons | 4 triplets | picture, achievement | Completed, grey and not-eligible from one subject each |
| E138-S221 [derived] Map mode glyphs | 3 | interface | Only if the map mode is accepted |

- E138-S222 [derived] No unit counter and no 3D model is needed because the vanilla mountaineers and their counter are used.
- E138-S223 [derived] Sprites are registered in the interface `.gfx` files with stable names before art is requested.
- E138-S224 [derived] The flags and portraits use the canonical reference root and role contact sheets in `.claude/skills/chaos-redux-event-assets/assets/gfx_references`, and no sourced material is needed because no flag or portrait is grounded in a real person or a real polity.

## Achievements

All four register through the shared achievement registry in `docs/systems/custom_achievements.md` and each needs a 64 by 64 completed icon with grey and not-eligible variants from the same subject.

| Key and title direction | Eligible route and unlock | Disqualifiers | Tier | Tracking |
| --- | --- | --- | --- | --- |
| E138-S225 [derived] ACH138_NOSHOT, a republic that never fought | The player is the Republic and reaches Highland Share `ach138.share_peaceful` with every state gained through a Compact or an Allowed plebiscite | Declaring any war, winning any state by war, a Suppressed plebiscite | Extreme, visible | Every state acquisition stores its road |
| E138-S226 [derived] ACH138_CROWN, a kingdom before the war ends | The player is the Republic, takes the Crown and reaches Highland Share `ach138.share_crown` before the date set by `ach138.crown_date` | Taking the Federal Charter | Hard, visible | Fork, Share and date are stored |
| E138-S227 [derived] ACH138_HOLD, the valleys that did not leave | The player owns at least `ach138.host_states` matching states when the Republic is founded and still owns all of them `ach138.host_days` days later while the Republic's Share is at least `ach138.host_share` | Any Compact or Allowed plebiscite | Hard, visible | The host record stores starting states and answers |
| E138-S228 [derived] ACH138_ROOF, above the weather | The player is the Republic and holds the Roof of the World spirit for `ach138.roof_days` days | Losing the spirit in the interval | Extreme, secret until earned | The spirit's start date is stored |

| Constant | Proposed value |
| --- | --- |
| `ach138.share_peaceful` | 0.25 |
| `ach138.share_crown` | 0.35 |
| `ach138.crown_date` | 1946.1.1 |
| `ach138.host_states` | 5 |
| `ach138.host_days` | 1460 |
| `ach138.host_share` | 0.10 |
| `ach138.roof_days` | 365 |

- E138-S229 [derived] Each achievement requires holding a route to the end and each route excludes the shortcuts, so none can be earned by clicking the obvious option.
- E138-S230 [derived] Icon direction. A banner on an unmarked summit for the first. A crown cut from rock for the second. A shut mountain gate for the third. A summit above a ring of cloud for the fourth.
