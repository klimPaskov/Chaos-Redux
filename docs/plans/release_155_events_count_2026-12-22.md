# Count for 155 events at release, 22 December 2026

Companion to the [release plan](release_plan_2027_01.md).
It was made from the [event catalog export](../spreadsheets/chaos_redux_events_catalog.csv), the folders under `docs/specs/`, the two survey files of the release plan and the maintainer's private event notes.
Disposition: `unresolved` for the replacement ideas, the writer split and the slip order, which are proposals.

## Count

The arithmetic holds: 38 + 88 + 10 + 19 = 155 catalog rows.
It does not give 155 different events, because rows 090 and 161 are one idea, so the catalog holds 154 events and one replacement is needed.

| Group | Count | Basis | Ids |
| --- | --- | --- | --- |
| Built to spec | 38 | Status "Needs Testing" | 001-030, 033-037, 039, 040, 042 |
| Spec packages, batches 1-9, rework of a legacy stub | 61 | Status "To Be Reworked" | 031, 032, 038, 041, 043-069, 071-100 |
| Spec packages, batches 1-9, new | 27 | Spec folder, no entry root | 070, 101-124, 131, 132 |
| Spec packages, batch 10 | 10 | Spec folder, status "Unavailable" | 138, 139, 140, 144, 151, 155, 157, 158, 162, 166 |
| No spec folder | 19 | Status "Unavailable" | 125, 134, 137, 141, 142, 143, 145, 146, 147, 148, 152, 153, 154, 156, 159, 160, 161, 164, 165 |
| Total | 155 | 155 unique ids, highest 166 | |

Not built: 88 + 10 + 19 = 117.
A release with 150 events leaves room for at most five of those 117 to slip, once row 161 holds a new idea.

## Discrepancies

| # | Finding | What it needs |
| --- | --- | --- |
| 1 | Row 161 repeats the event that the spec for 090 describes (next section). | A new idea for 161. |
| 2 | Row 070 has an id and nothing else: no name, description, type or status. The spec package `070_cookie_click_specs` exists. | Fill the row when 070 is implemented. |
| 3 | Id 012 has two spec folders, `012_africa_specs` and `012_africa_is_one_gods_of_africa_specs`. There are 137 numbered folders for 136 ids. | Nothing for the count. |
| 4 | The release plan's lane table lists 87 events in batches 1-9. The 88th is 077, moved to the pilot run, so batch 3 lists nine. | Nothing for the count. |
| 5 | The release plan has no batch 11 or 12. It puts the freeze on 2 January, the full load on 3 January and the release on about 4 January, while batch 11 is implemented on 3 January and batch 12 on 4 January. | The freeze, load, filming and release days need new dates, or batches 11 and 12 need earlier ones. |
| 6 | Catalog descriptions that belong to another row: 055-058, 083-085 and 088-090 look shifted by one. Among the 19, rows 134, 145 and 146 do not match the maintainer's notes (table below). | Correct the workbook. Spec writers for 134, 145 and 146 start from the note, not the row. |
| 7 | Ids 126-130, 133, 135, 136, 149, 150 and 163 have no row. The [package import of 24 October](repo_cleanup/planning_package_import_2026-10-24.md) moved several ideas to new ids. The notes archive still holds notes under the old numbers. | No event is missing because of the gaps. |
| 8 | The same import displaced ten ideas that have no id now: Stability or War support, Anti-player ideology, Paranoia, Fury, Custom laws, 5-Way Civil War, Plague of locust, Random New Alliance, Massive Volcano Eruption and The Pact. Some are covered by other events. | A source for the replacement. |
| 9 | The notes archive has a note titled 167 "The Second Coming". It is empty and has no catalog row. | Maintainer's call whether it is an event. |
| 10 | All 19 rows without a spec have blank type, Chaos level and cluster. | The writers propose them, and the maintainer confirms. |

## Is 161 a duplicate of 090?

Yes, as an event, although the two catalog rows do not look alike yet.
The rows read as follows.

| ID | Event Name | Details | Evo IV | Type | Chaos level | Cluster | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 090 | "Kamikaze" | "Every country gains access to kamikaze strikes." | blank | Minor Fire-Once | 1 | blank | To Be Reworked |
| 161 | "Deal with the Devil" | "The Devil offers power in exchange for escalating bargains. Accepting more deals deepens the demonic influence, while refusal can bring new offers and harsher consequences before the pact is broken." | "The demonic influence reaches a second visual stage, with the leader's eyes changing." | blank | blank | blank | Unavailable |

The [spec package for 090](../specs/090_deal_with_the_devil_specs/README.md) is Deal with the Devil and replaces the old idea of row 090.
Its [identity part](../specs/090_deal_with_the_devil_specs/specs/090_spec_part_01_identity_and_secrecy.md) says that the Event 161 duplicate "must be retired as a duplicate or receive an explicitly different future idea", and the maintainer's note for 090 says the same.
Row 090 gets the new name when 090 is implemented in batch 7.

No other duplicate was found: no two rows share a name or a description, and 070 is the only empty row.
Near neighbours that the writers should keep apart: 146 and 147 (both intelligence, and their rows read almost alike), 148 and 084 (pacifism), 142 and 106 (partisans), 152 and 162 (conspiracy fear), 137 and 121 (investment), 145 and 090 (a demonic bargain).

### Replacement ideas for row 161 (proposals)

1. **The Pact** (a displaced idea of the maintainer's, cluster Pacts, which has one member). The strongest country of a random ideology invites its peers into a pact in which every member guarantees all the others. One careless war then pulls the whole circle in, and members can leave only by breaking their word in public.
2. **Crop Circles** (new, cluster Alien Invasions as a Low member, beside 162). Huge figures appear overnight in the fields of several countries, and governments choose to study them, plough them under or sell tickets. A country that studies them long enough reads a date, which matters to 162's coalition and 158's invasion.
3. **The Second Coming** (title from the notes, content new, no cluster). A quiet man in a minor country is hailed as the one returned, and pilgrims cross borders to see him. Governments may crown him, examine him or expel him, and rival churches and crusaders answer each choice.

## The 19 events without a spec

Type, Chaos level and cluster are blank in every one of these rows.
Neighbour clusters marked "proposed" come from a spec or the batch 10 file and are not in the catalog yet.
"Note" means the file of that name among the event specs in the maintainer's private notes archive, outside this repository.
The archive has no README, and its `index.md` lists the notes.
The notes for these events are short seeds of one or two sentences, mostly followed by the same general instruction to write full specs, and no longer brief was found for any of the 19.

| ID | Name | Catalog description | Type / cluster | Neighbours | Notes and mentions |
| --- | --- | --- | --- | --- | --- |
| 125 | Non-Aggressions | "Two random countries sign a non-aggression pact." | blank / blank | 124 Sun moves away (Natural Disasters, proposed); 131 Immigrations (Domestic Unrest, proposed) | Note `125 - Non-Aggressions`; [011 handoff](../specs/011_secret_alliance_specs/handoffs/repo_explorer_style_handoff.md) |
| 134 | Duchies | "Countries face a sudden surplus of military equipment." | blank / blank | 132 Secret Society Influence (Intelligence, proposed); 137 | Note `134 - Duchies`: **differs**, every country's duchies try to break away and political power holds them; the 021 spec has a section on it |
| 137 | Research Investment | "Every country receives a choice of research investment in one category." | blank / blank | 134; 138 The Kingdom of the Mountains (Formables, proposed) | Note `137 - Research Investment` (a 100% boost in one category); sections in the 016 and 060 specs |
| 141 | Mass suicides | "Whispers drive mass suicides in a random major country or the player. As deaths spread, generals and leaders can disappear until the country itself collapses." | blank / blank | 140 Dracula (none, proposed); 142 | Note `141 - Mass suicides`; named in the famine and migration system specs. Sensitive subject: treat as a supernatural menace and show no method |
| 142 | Partisans | "A major country or player with strong ideological support faces partisan divisions, some of them armored, in proportion to its support." | blank / blank | 141; 143 | Note `142 - Partisans` (over 5% support, half chance of armor); 021 and [031](../specs/031_random_terror_specs/031_random_terror_spec_part_10_cross_event_system_interactions.md) say how they meet it |
| 143 | A Game | "A rock-paper-scissors contest decides a territorial dispute. Victory transfers the state, while defeat costs part of the player's industry." | blank / blank | 142; 144 Freedom or Death (Liberations, proposed) | Note `143 - A Game` |
| 145 | The Book | "Intelligence agencies expand their clandestine networks." | blank / blank | 144; 146 | Note `145 - The Book`: **differs**, a demonic book gives growing buffs and ends in civil war under a "Kingdom of Satan"; mentioned in the 015 and 052 specs |
| 146 | Add operative | "Counterintelligence improves across the world." | blank / blank | 145; 147 | Note `146 - Add operative`: **differs**, every agency gains one operative slot; 011 handoff and 052 spec |
| 147 | Counterintelligence | "Every country gains one point of counterintelligence." | blank / blank | 146; 148 | Note `147 - Counterintelligence`; 011 and 052 specs expect a shared effect from it |
| 148 | Pacifism | "Pacifism rises again as a political force." | blank / blank | 147; 151 Teleportation Experiment (Various Anomalies, proposed) | Note `148 - Pacifism`; [061 AI part](../specs/061_return_to_peacetime_specs/specs/061_return_to_peacetime_spec_part_4_ai_integration.md) has a section on it |
| 152 | Conspiracy Theorists | "A conspiracy-theorist movement forms." | blank / blank | 151; 153 | Note `152 - Conspiracy Theorists`; check against the 077 spec |
| 153 | Random Guarantee | "A random major country guarantees a random minor." | blank / blank | 152; 154 | Note `153 - Random Guarantee`; 063 source inventory |
| 154 | New Zealand | "New Zealand begins questioning its own existence." | blank / blank | 153; 155 Prophet (Peace, proposed) | Note `154 - New Zealand` |
| 156 | Great Success | "A travelling man reaches the United States and leaves behind a series of disruptive events." | blank / blank | 155; 157 Change capital (Randomizations, proposed) | Note `156 - Great Success`: points at a film comedy character, so the spec needs an original one |
| 159 | The Free World | "A vision of a unified world of salads and sun spreads across the campaign." | blank / blank | 158 Tomorrow's Girls (Alien Invasions, proposed); 160 | Note `159 - The Free World` (inspired by the song "Only a Fool Would Say That"); sections in the 015 spec. No lyrics |
| 160 | Shark infested waters | "Shark-infested waters increase casualties whenever ships sink." | blank / blank | 159; 161 | Note `160 - Shark infested waters` |
| 161 | Deal with the Devil (duplicate) | See the row above | blank / blank | 160; 162 Tin foil hat (Alien Invasions, proposed) | Note `161 - Deal with the Devil`; the 090 package supersedes it |
| 164 | Mr. LaPage | "Mr. LaPage is a dangerous kidnapper inspired by the song Everyone's Gone to the Movies." | blank / blank | 162; 165 | Note `164 - Mr. LaPage`. Keep the spec to the catalog wording, with no sexual content involving children. No lyrics |
| 165 | Kamakiriad | "A futuristic car travels the world." | blank / blank | 164; 166 The Custerdome (none, proposed) | Note `165 - Kamakiriad` |

## Writing batches for three spec writers (proposal)

Batch 11 holds the ten events with more to build, so that they are not left for release day.
Batch 12 holds nine small ones, including the replacement for 161.
Each writer writes the batch 11 packages first, at the compact size of the batch 10 packages.

| Writer | Theme | Batch 11, specs by 27 December | Batch 12, specs by 30 December |
| --- | --- | --- | --- |
| A | Politics and intelligence | 145, 142, 152 | 146, 147, 148 |
| B | Countries, land and diplomacy | 134, 143, 141 | 125, 137, 153 |
| C | Travellers and oddities | 156, 159, 164, 165 | 154, 160, 161 (replacement) |
| Total | | 10 | 9 |

Writer A settles 146 and 147 together, so that both use one intelligence effect.
The replacement for 161 has to be chosen by 28 December.

## The five that would slip first (proposal)

The order goes by effort and risk, from the 117 events not built.
All five are size L in the survey.
None of the 19 spec-less events is expected to rank here, but their size is not measured until their specs exist.

| Rank | Event | Reason |
| --- | --- | --- |
| 1 | 119 Mistresses | The spec asks for over a thousand cleared portrait identities, on top of a new window, new countries and 3D units, and the open decision on those photographs has no answer. |
| 2 | 070 Cookie Click | The survey calls it the largest package (new country, seven focus branches, eight unit families in 3D, a window and a super-event), with no country tag chosen and two providers it depends on unproven. |
| 3 | 068 ZIN | About 34 country packages and 3D in a 580 KB spec with no final asset list, and names that may still change. |
| 4 | 111 This is SPARTA!!! | A map state split that must pass its own gate, plus nine super-events, twenty achievements, six formables, a window and 3D. |
| 5 | 043 Monsters from the Deep | Sixteen monster countries, each with its own large 3D unit, a world ending and a triggerable scenario. |

Next in line would be 108 Wrestling Tournament, because at least 80 portraits depend on the maintainer's own styling runs.
If all five slip and every other event lands, the release holds 150.
