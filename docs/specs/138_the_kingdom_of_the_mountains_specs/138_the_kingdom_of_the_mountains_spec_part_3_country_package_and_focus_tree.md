# Event 138 The Kingdom of the Mountains, part 3: country package and focus tree

This part defines what the founder receives in place of its old identity and the architecture of the Highland focus tree.
Focus names are working labels.
The final layout is set by the implementation and only the lane structure, exclusions and rewards are binding.

## Country package

- E138-S091 [derived] The founder keeps its current country leader, advisors, commanders and operatives. No real person is created or portrayed.
- E138-S092 [derived] Laws, research, production, stockpiles, wars, factions, subjects and diplomacy stay as they are, and only the identity listed in part 1 changes.
- E138-S093 [derived] The package adds Peaks Doctrine at once. The founder's old national spirits stay, except any spirit that names the former country, which is replaced by a neutral equivalent.
- E138-S094 [derived] The founder swaps to the Highland focus tree. Its completed focuses carry over where the old tree and the new tree share a key, and the old tree's unfinished focus is cancelled with its progress refunded as political power at the standard rate.
- E138-S095 [derived] The founder receives an AI strategy set for the Republic, described in part 5.
- E138-S096 [derived] Navy and air setup apply only when the founder already has them. The founding creates no fleet and no wing.
- E138-S097 [derived] Features that need a DLC are applied only when that DLC is active and are skipped silently otherwise.
- E138-S098 [derived] The Republic holds no new sub-unit, equipment or doctrine, so no CXT registration is needed.

## Tree architecture

- E138-S099 [derived] The tree has five lanes that run in parallel from a shared first focus and converge on the Assembly of the Peaks. A single political fork then splits the route into the Crown and the Federation, and both reach the capstone.

```
                        Close the Passes
      ┌────────────┬─────────┼──────────┬─────────────┐
   The Passes   The Compact  The Mines  The Network   (every lane
  (military)   (diplomacy)  (industry)  (plebiscite)   needs two
      └────────────┴─────────┼──────────┴──────────┘   completed focuses
                   Assembly of the Peaks              to open the Assembly)
                       ┌────┴────┐
                  The Crown   The Federation
                       └────┬────┘
                       Roof of the World
```

- E138-S100 [derived] Hydro Dams and the Armoured Foundry exclude each other. The Crown and the Federation exclude each other. Everything else can be completed together.
- E138-S101 [derived] The Crown and the Federation focuses are visible only when Evolution II is active or when the pre-fire opening made them available. Without Evolution II the tree ends at the Assembly of the Peaks and the capstone is reachable from it.
- E138-S102 [derived] No focus inlay window is planned, since the decisions in part 4 and the state tooltips show the Allegiance and Share information clearly enough.

## Focus map

| Focus | Lane | Prerequisite | Reward | Icon motif |
| --- | --- | --- | --- | --- |
| E138-S103 [derived] Close the Passes | Entry | None | Fort levels in every matching state and the Fortify the Passes decision | A barred mountain gate |
| E138-S104 [derived] Mountain Warfare School | Passes | Close the Passes | Mountaineer divisions gain experience and the next doctrine step | Rope and ice axe |
| E138-S105 [derived] Highland Guard Expansion | Passes | School | Converts a share of infantry templates to mountaineers and adds guard divisions | Row of helmets on a ridge |
| E138-S106 [derived] Artillery in the Cliffs | Passes | Guard | Artillery and anti-air equipment for fort states and a bonus to fort defence | A gun in a rock face |
| E138-S107 [derived] Avalanche Doctrine | Passes | Cliffs | Unlocks Trigger the Avalanche, an attrition strike on attackers | A slope breaking loose |
| E138-S108 [derived] Envoys to the Valleys | Compact | Close the Passes | Unlocks the Compact decision and gives relations with every host | A rider on a switchback |
| E138-S109 [derived] The Highland Charter | Compact | Envoys | Raises the Compact state limit and opens the term mix | A sealed charter |
| E138-S110 [derived] Pass Toll Agreements | Compact | Charter | Trade income from each Compact | A toll gate |
| E138-S111 [derived] League of the Peaks | Compact | Toll | Creates the Highland League faction template for willing hosts | Linked peaks |
| E138-S112 [derived] Open the Deep Mines | Mines | Close the Passes | Extra building slots and a resource extraction step | A mine adit |
| E138-S113 [derived] Cable Lines and Rack Railways | Mines | Deep Mines | Infrastructure and supply across matching states | A cable car over a gorge |
| E138-S114 [derived] Hydro Dams | Mines | Rack Railways | Civilian factories and lower consumer goods, excludes the Foundry | A dam wall |
| E138-S115 [derived] The Armoured Foundry | Mines | Rack Railways | Military factories in matching states and a steel boost, excludes Hydro | A furnace in a cavern |
| E138-S116 [derived] Highland Brotherhoods | Network | Close the Passes | Unlocks Fund a Highland Network | Hands on one rope |
| E138-S117 [derived] Voices in the Valleys | Network | Brotherhoods | Allegiance gain from networks is multiplied by `highland_focus.voice_multiplier` | A bell tower |
| E138-S118 [derived] The Referendum Law | Network | Voices | Plebiscite cap rises by one and Allow opinion grows | A ballot box on a village green |
| E138-S119 [derived] Passes Without Borders | Network | Law | A Suppressed plebiscite now gives a wargoal at once and the Republic's wartime Allegiance gains rise | A broken border post |
| E138-S120 [derived] Assembly of the Peaks | Convergence | Two completed focuses in each lane | Unlocks the political fork and the capstone path | A hall of delegates |
| E138-S121 [derived] The Crown of the Peaks | Fork | Assembly, Evolution II | Becomes the Kingdom of the Mountains, with the monarch in part 4 | A crown on a summit |
| E138-S122 [derived] The Federal Charter | Fork | Assembly, Evolution II | Becomes the Highland Federation and lets Compact hosts join as partners | Many hands on one flag |
| E138-S123 [derived] Roof of the World | Capstone | Crown or Federation, or Assembly without Evolution II | Unlocks the Roof of the World national project and the Core the Highlands decision | The world seen from above the clouds |

- E138-S124 [derived] Rewards are chosen to vary. Each lane gives a decision, a spirit change, a unit or building change, and a diplomatic or political change before the convergence.
- E138-S125 [derived] AI follows the Passes and the Mines first, then the Compact and the Network when it holds claims against a weak host, and chooses the Crown when the leader's ideology is neutral or fascist and the Federation otherwise.
- E138-S126 [derived] Every focus has a motif above. The icon family is the mod's focus icon at 94 by 86 and each icon is a separate source piece.
- E138-S127 [derived] Every focus has a name, a description and a tooltip that names its decision, unit, building or diplomatic consequence, with no hidden reward.

| Constant | Proposed value |
| --- | --- |
| `highland_focus.voice_multiplier` | 1.5 |
| `highland_focus.lane_minimum` | 2 |

## Characters

- E138-S128 [derived] The Crown route needs one fictional monarch and the Federation route one fictional chancellor. Both are wholly fictional leaders of a deliberately high-chaos polity, so the portraits go to `chaosx_portrait_creator` through the fictional generated route. Each leader receives a name, a trait set and a short biography direction in part 7.
- E138-S129 [derived] No real person is portrayed. If the maintainer later wants the founder's historical leader changed on the Crown route, that portrait follows the sourced real-person route and is marked `open`.
