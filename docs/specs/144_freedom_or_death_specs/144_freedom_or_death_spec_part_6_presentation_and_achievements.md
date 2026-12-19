# Event 144 Freedom or Death, part 6: presentation, assets and achievements

Everything here is direction.
No final localisation, quotation, slogan or audio choice is fixed by this part.

## Text direction

- E144-S167 [derived] The firing is told from the many places at once. A harbour office that finds its flag lowered, a barracks where colonial troops hand back their rifles and a ministry telephone that rings with the same question from a dozen colonies.
- E144-S168 [derived] Overlord texts take the viewpoint of the metropole's offices and are plain about cost. Accept reads as practical resignation, Reform as an offer made too late, Buy Out as an uncomfortable transaction and Fight as duty. None reads as a villain's speech.
- E144-S169 [derived] Member texts speak for towns and districts, not for a nation's genius. Hope and fear are shown through concrete detail such as a flag sewn from a tablecloth or a depot that opens at night.
- E144-S170 [derived] Wars and suffering take grim irony and plain description and never jokes. The Front's name and the event's title are sincere.
- E144-S171 [derived] Blocked tooltips name the missing item in plain words such as too few infantry equipment, too little fuel, too few trains, too little army experience or too little manpower.
- E144-S172 [derived] No text uses staged contrast formulas, archive scenes or paperwork drama, no text sets a rumour against an official denial and no text labels itself a warning.

## Research gate

- E144-S173 [derived] Before final wording, the history of decolonisation, dominion independence, puppet state revolts and liberation fronts is researched for varied regional detail, and the findings are handed to the localisation work. The phrase Freedom or Death has several historical uses, so no final slogan, motto or quotation is chosen here. Sources are recorded in the implementation handoff and never as player-facing text.

## Super-event

- E144-S174 [derived] Two super-events are proposed. The first presents the declaration day with the map filling with flags. The second presents the Front Congress under Evolution III. Quote, remark and music research is routed to `chaos-redux-super-events` and the matching researcher agents and is not written here. Both are `open` until the maintainer accepts them.

## Asset inventory

| Asset | Count | hoi4-imagegen family | Notes |
| --- | --- | --- | --- |
| E144-S175 [derived] Faction emblem | 1 | interface, faction icon | The National Liberation Front emblem and its colour, with the family confirmed through `hoi4.image_families` |
| E144-S176 [derived] Event pictures | 8 | picture, report event | Harbour office with a lowered flag, barracks handing back rifles, a depot opened at night, an overlord's ministry, a dominion charter, a militia drill, a joint plan with new flags and the Congress hall |
| E144-S177 [derived] News pictures | 3 | picture, news event | The declaration day, the first independence war, the Congress |
| E144-S178 [derived] Idea icons | 10 | icon, idea 64x64 | Front membership, Loyal Subject, Dominion Charter, Bought Loyalty, Hard-Won Freedom, Order Restored, Colonial Fatigue, Death Clause, Broken Oath, World Charter |
| E144-S179 [derived] Decision and mission icons | 14 | icon, decision 32x32 | Eleven decisions and three missions |
| E144-S180 [derived] Decision category pictures | 3 | picture, decision category | The Declarations, the Front Council and the Loyal Subject |
| E144-S181 [derived] Super-event pictures | 2 | picture, super-event | Only if the super-events are accepted |
| E144-S182 [derived] Achievement icons | 4 triplets | picture, achievement | Completed, grey and not-eligible from one subject each |
| E144-S183 [derived] Map mode glyphs | 3 | interface | Only if the Independence Pressure map mode is accepted |

- E144-S184 [derived] No flag, portrait, unit counter or focus icon is needed because every declarer keeps its own flag and leader and Front Militia use the vanilla infantry counter. No real person is depicted.
- E144-S185 [derived] Sprites are registered in the interface `.gfx` files with stable names before art is requested.

## Achievements

All four register through the shared achievement registry in `docs/systems/custom_achievements.md` and each needs a 64 by 64 completed icon with grey and not-eligible variants from the same subject.

| Key and title direction | Eligible route and unlock | Disqualifiers | Tier | Tracking |
| --- | --- | --- | --- | --- |
| E144-S186 [derived] ACH144_EMPIRE, an empire that kept its word | The player is an overlord with at least `ach144.min_declarers` declarers, keeps at least `ach144.kept_share` of them as subjects through Reform or Buy Out and wins every war that follows | A capitulation, an Accept for any declarer | Very hard, visible | The pair outcomes and the war results are stored per declarer |
| E144-S187 [derived] ACH144_FRONT, one front, many flags | The player is the Front leader with at least `ach144.members` members and keeps Solidarity at or above the Solid threshold until every war of the firing has ended | Solidarity below the Fractured limit at any time, any member leaving | Very hard, visible | The Solidarity history is stored |
| E144-S188 [derived] ACH144_NOSURRENDER, no flag lowered twice | The player is a declarer that wins its independence war against an overlord with at least `ach144.army_ratio` times its army without a white peace and without receiving volunteers | A white peace, any volunteer division | Extreme, visible | The war result, the army ratio at the start and the volunteer record are stored |
| E144-S189 [derived] ACH144_GRACIOUS, the gracious empire | The player is an overlord that Accepts at least `ach144.gracious_count` declarers in the first `ach144.gracious_days` days and holds an opinion of at least `ach144.gracious_opinion` from each of them `ach144.years_later` years later | Any Fight, any war with a former declarer | Hard, secret until earned | The Accept dates and later opinions are stored |

| Constant | Proposed value |
| --- | --- |
| `ach144.min_declarers` | 6 |
| `ach144.kept_share` | 0.5 |
| `ach144.members` | 12 |
| `ach144.army_ratio` | 2 |
| `ach144.gracious_count` | 5 |
| `ach144.gracious_days` | 30 |
| `ach144.gracious_opinion` | 50 |
| `ach144.years_later` | 3 |

- E144-S190 [derived] Each achievement needs a large campaign state, a route that excludes the shortcut and a held result, so none is earned by clicking the obvious option.
- E144-S191 [derived] Icon direction. A key on a ring for the first. A bundle of flags bound together for the second. A flag standing on its own in a field for the third. An open door held by a hand for the fourth.
