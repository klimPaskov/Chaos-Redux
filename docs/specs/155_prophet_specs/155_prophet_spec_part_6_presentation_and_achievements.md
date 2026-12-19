# Event 155 Prophet, part 6: presentation, assets and achievements

Everything here is direction.
No final localisation, quotation, slogan or audio choice is fixed by this part.

## Text direction

- E155-S176 [derived] The viewpoint of every visit event is the people on the road and in the town, never the prophet's own thoughts. The prophet is described through what he does and what listeners repeat afterwards.
- E155-S177 [derived] Nobody in any text knows who he is or why he walks. Texts give no origin, no age and no explanation, and they never label his words as a warning or a sign.
- E155-S178 [derived] Each saying is shown as a short remembered phrase that listeners attach to a concrete place or trade in the visited country. The phrase differs by region, so a saying in a farming country mentions the harvest and the same saying in a port mentions the quay. Cultural phrasing needs the research gate below before any final wording.
- E155-S179 [derived] Heed has a sincere, slightly weary tone. Keep Quietly has a practical tone in which a government agrees to something it intends to manage. Silence has a dry tone from a security service that has met many strangers on roads. Atrocity and mass suffering contexts take grim irony and never jokes.
- E155-S180 [derived] Blocked tooltips for nonstandard costs name the missing item in plain words, such as too few trucks, too little fuel, too little army experience or too little construction capacity.
- E155-S181 [derived] No text uses the formulas barred by the events skill. It uses no official denials, archive scenes or paperwork drama, and it does not set the prophet's words against a government's reaction.

## Research gate

- E155-S182 [derived] Before final wording, regional peace phrases and hospitality customs for the countries most likely to be visited are researched and sourced, and the findings are handed to the localisation work. The sources are recorded in the implementation handoff and never as player-facing text.

## Super-event

- E155-S183 [derived] A single super-event is proposed for the Truce on the Field. It is gated by the Last Pilgrimage consequence that at least `prophet_chaos.truce_min` wars end. Quote, remark and music research is routed to `chaos-redux-super-events` and the matching researcher agents and is not written here. It is `open` until the maintainer accepts it.

## Asset inventory

| Asset | Count | hoi4-imagegen family | Notes |
| --- | --- | --- | --- |
| E155-S184 [derived] Event pictures | 7 | picture, report event | Road at arrival, village stay, procession, saying at a gate, empty road after Silence, front line at the Last Pilgrimage, Echo footprints |
| E155-S185 [derived] News pictures | 3 | picture, news event | Rumour, the gathering crowd, the second voice |
| E155-S186 [derived] Idea icons | 20 | icon, idea 64x64 | Twelve sayings, three Echo sayings and Silenced Road, Broken Saying, Following, Contested Faith, Kept Saying |
| E155-S187 [derived] Decision and mission icons | 12 | icon, decision 32x32 | Nine decisions and three missions |
| E155-S188 [derived] Decision category pictures | 2 | picture, decision category | The Prophet's Road and Pilgrim Road |
| E155-S189 [derived] Achievement icons | 4 triplets | picture, achievement | Completed, grey and not-eligible produced by the tool from one subject each |
| E155-S190 [derived] Super-event picture | 1 | picture, super-event | Only if the super-event is accepted |

- E155-S191 [derived] The prophet is never given a face in any picture. Figures are shown from behind or far away, and listeners may have faces. Real people are not depicted.
- E155-S192 [derived] No flag, portrait, unit counter or focus icon is needed.
- E155-S193 [derived] Sprites are registered in the interface `.gfx` files with stable names before art is requested, so filenames do not change later.

## Achievements

All four register through the shared achievement registry in `docs/systems/custom_achievements.md`.
Each needs a 64 by 64 completed icon and grey and not-eligible variants from the same subject.

| Key and title direction | Eligible route and unlock | Disqualifiers | Tier | Tracking |
| --- | --- | --- | --- | --- |
| E155-S194 [derived] ACH155_KEPT, a promise held through war | A player country Heeds S04, S05 or S06 while at war with Chaos at 400 or higher, then completes Keep the Saying without an oath break | Silence at any time, any Disavow | Hard, visible | The Heed date, the Chaos at Heed and the mission result are stored on the country |
| E155-S195 [derived] ACH155_TABLE, a table that was set | A player country Heeds S08 while its war score is negative and Hold the Table succeeds with at least `ach155.table_countries` countries in the settled war | Having declared the war | Very hard, visible | The war participants are counted at the settlement |
| E155-S196 [derived] ACH155_WEAPON, the last weapon put down | A player country Heeds S12 while holding at least `ach155.bombs` nuclear weapons and holds Kept Saying for `ach155.weapon_days` days with no nuclear use or test | Any nuclear use, any rebuild of the dismantled arsenal | Extreme, visible after the first Heed | The arsenal size at Heed and every nuclear use flag are stored |
| E155-S197 [derived] ACH155_STOP, the final stop | The player country is the final stop of the Last Pilgrimage, takes part in a war that ends in white peace through the Truce on the Field and the war has at least `ach155.stop_countries` countries | Refusing the mediation | Very hard, secret until earned | Final stop, war participants and result are stored |

| Constant | Proposed value |
| --- | --- |
| `ach155.table_countries` | 6 |
| `ach155.bombs` | 3 |
| `ach155.weapon_days` | 365 |
| `ach155.stop_countries` | 5 |

- E155-S198 [derived] Each achievement needs a combination of a hard campaign state, a costly choice and a held promise, and none can be earned by clicking the obvious option or by surviving a few days.
- E155-S199 [derived] Icon direction. A lantern on an empty road for the kept promise. A laid table with an empty chair for the table. A dismantled silhouette of a warhead for the weapon. A single walker at the end of a front line for the final stop.
