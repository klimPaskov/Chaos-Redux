# Event 157 Change capital, part 6: presentation, assets and achievements

Everything here is direction.
No final localisation, quotation or slogan is fixed by this part.

## Text direction

- E157-S140 [derived] The viewpoint is a clerk, a driver or a household in the new seat and in the old one, never the government's own explanation. Nobody knows why every country moved on the same morning.
- E157-S141 [derived] The text describes the physical move through concrete detail such as trunks on a station platform, a ministry sign carried to a schoolhouse and a telephone exchange that rings in an empty hall. It gives no cause and names no culprit.
- E157-S142 [derived] The tone is dry and slightly absurd for a country at peace and plain for a country at war. A country that draws a seat beside the front is written with grim practicality.
- E157-S143 [derived] The three answers read as three temperaments. The first is brisk, the second is careful and the third is a bureaucracy asking the draw to be repeated. The reroll text never suggests the world will change its mind.
- E157-S144 [derived] Blocked tooltips name the missing item in plain words such as too few trains, too few divisions available for the garrison, too little construction capacity or too little army experience.
- E157-S145 [derived] No text uses staged contrast formulas, archive scenes or paperwork drama, and no text labels itself a warning.

## Asset inventory

| Asset | Count | hoi4-imagegen family | Notes |
| --- | --- | --- | --- |
| E157-S146 [derived] Event pictures | 5 | picture, report event | Convoy on a country road, ministry sign carried into a school, empty old capital square, a new capital rail platform, the Loyal old district |
| E157-S147 [derived] News pictures | 2 | picture, news event | The morning of the move, the wandering convoy |
| E157-S148 [derived] Idea icons | 14 | icon, idea 64x64 | Strain stages one to three, Packing Ministries, Seat Denied, four Seat Fit bands, Emptied Offices, Divided Loyalty, three ministry markers |
| E157-S149 [derived] Decision and mission icons | 8 | icon, decision 32x32 | Six decisions and two missions |
| E157-S150 [derived] Decision category picture | 1 | picture, decision category | The Seat of Government |
| E157-S151 [derived] Achievement icons | 4 triplets | picture, achievement | Completed, grey and not-eligible from one subject each |
| E157-S152 [derived] State map mode legend glyphs | 3 | interface | Only if the map mode is accepted |

- E157-S153 [derived] No flag, portrait, unit counter or focus icon is needed, and no real person is depicted.
- E157-S154 [derived] Sprites are registered in the interface `.gfx` files with stable names before art is requested.

## Achievements

All four register through the shared achievement registry in `docs/systems/custom_achievements.md` and each needs a 64 by 64 completed icon with grey and not-eligible variants from the same subject.

| Key and title direction | Eligible route and unlock | Disqualifiers | Tier | Tracking |
| --- | --- | --- | --- | --- |
| E157-S155 [derived] ACH157_FRONT, a seat beside the guns | A player country draws a Poor seat with an enemy-held neighbour state at the commit, keeps its capital uncaptured for `ach157.front_days` days and finishes Settle the Seat | A reroll, staging, or losing the capital state at any point | Hard, visible | The commit band, the neighbour fact and the control record are stored |
| E157-S156 [derived] ACH157_WANDER, home at last | Under Evolution II a player country wanders at least `ach157.wanders` times and completes Settle the Seat afterwards | A wander ended by a capitulation | Very hard, visible | Wander count and mission result are stored |
| E157-S157 [derived] ACH157_MINISTRIES, every office in order | Under Evolution I a player country reaches three Linked ministries across `ach157.moves` capital changes and holds them for `ach157.ministries_days` days while at war | Losing a ministry state to the enemy | Hard, visible | Ministry history and war state are stored |
| E157-S158 [derived] ACH157_RETURN, the lamps relit | Under Evolution III a player country returns to its old capital within `ach157.return_days` days of Loyalty and holds it through the first peace | Let It Go | Very hard, secret until earned | Loyalty date, return date and control are stored |

| Constant | Proposed value |
| --- | --- |
| `ach157.front_days` | 540 |
| `ach157.wanders` | 3 |
| `ach157.moves` | 2 |
| `ach157.ministries_days` | 365 |
| `ach157.return_days` | 90 |

- E157-S159 [derived] Each achievement combines a bad draw, a hard campaign state and a costly choice that cannot be repeated by clicking the obvious answer.
- E157-S160 [derived] Icon direction. A pin on a map beside a front line for the first. A suitcase with many labels for the second. Three linked office windows for the third. A lit lamp in an empty square for the fourth.
