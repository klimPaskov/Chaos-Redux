# Release open decisions, 22 December 2026

This is a read-only review of the 88 spec packages in batches 1 to 9 and the 10 packages in batch 10 of the [release plan](release_2027_01_01_plan.md).
It lists only the decisions that are still open and belong to the maintainer.
All 88 packages, and all 10 batch 10 packages, are present and complete enough to implement from.
Batches 1 to 9 hold 18 open decisions, and batch 10 holds the 41 proposals already written up in its own file.
Every recommendation and "If not answered" line below is **proposed**, not decided: nothing is written into a spec or the catalog as decided until the maintainer has answered.
If nothing is answered, the "If not answered" line of each entry is what would apply.
Without an answer, event 119 would stay unfinished for now, event 104 would be held back if the engine test fails, and 085 and 103 would miss a part if their engine tests fail.
Dates follow the current plan, with batch 1 on 24 December and batch 10 on 2 January.

## Completeness

| Batch | Day | Packages present and complete | Open decisions |
| --- | --- | --- | --- |
| 1 | 24 Dec | 10 of 10 | 3 |
| 2 | 25 Dec | 10 of 10 | 3 |
| 3 | 26 Dec | 10 of 10 | 0 |
| 4 | 27 Dec | 10 of 10 | 0 |
| 5 | 28 Dec | 10 of 10 | 0 |
| 6 | 29 Dec | 10 of 10 | 3 |
| 7 | 30 Dec | 10 of 10 | 6 |
| 8 | 31 Dec | 8 of 8 | 0 |
| 9 | 1 Jan | 10 of 10 | 3 |
| 10 | 2 Jan | 10 of 10 | 41 proposals in one file |

What was checked: one folder per event, an entry file, every relative link, file sizes, truncation, UTF-8 readability, placeholder sections and acceptance criteria.
Scripts checked every file, and samples plus every flagged file were read, so this is not a full read of all packages.
Complete means that the files are there and usable; it does not mean that the design was judged or that engine questions are solved.

Notes that need no decision:

- Twelve packages have an entry file with another name than README.md: 038, 071, 079, 089, 092, 098, 100, 103, 104, 108, 111 and 113.
- Two historical audit files in the 105 evidence folder contain dead links to an old workspace; nothing in the implementation depends on them.
- The READMEs of 038 and 091 say that the second pass of their 10 October audit was not finished, so their lanes should watch for contradictions between parts.
- The very long parts of 089 were not consolidated in that audit either.

## Batch 1, 24 December

### 1. Event 058 Random Buildings: extermination camps

- Question: May the event's rare extreme results at Evolution I place an extermination camp in a random state?
- Options: remove extermination camps from the random results, or keep them as empty sites.
- Recommendation: remove them, because camps elsewhere in the mod follow from a government's own decisions; concentration camps stay as empty, dormant sites.
- If not answered: they are removed.
- Source: `docs/specs/058_random_buildings_specs/README.md`, Open questions.

### 2. Event 065 Random Trait: limit per leader

- Question: Should a leader be able to collect unlimited traits from repeated firings?
- Options: a limit of six traits from this event with the newest replacing the oldest, another limit, or no limit.
- Recommendation: the limit of six, because tooltips become unreadable and extreme modifiers pile up without it.
- If not answered: the limit of six is used.
- Source: `docs/specs/065_random_trait_specs/README.md`, Open questions.

### 3. Events 054 Gift from Scientists and 060 Research Failure: how gifts and losses interact

- Question: Should gifted technologies be special, either by favouring ones a country lost or by being safe from later loss, and may Event 16's special technologies be gifts?
- Options: keep gifts purely random and unprotected, or favour lost technologies, or protect gifted ones; for Event 16, allow its seven operational technology families, all of its technologies, or none.
- Recommendation: purely random and unprotected, a loss is applied before a gift when both happen in one episode, and only the seven operational families of Event 16 can be gifts.
- If not answered: the recommendation applies, and the shared contract is already written that way.
- Source: `docs/specs/054_gift_from_scientists_specs/README.md`, Open questions and For the maintainer; `docs/specs/060_research_failure_specs/README.md`, Open questions.

## Batch 2, 25 December

### 4. Event 047 Boom!: severity in its cluster

- Question: Is Boom! a Low or a Severe member of the Various Anomalies cluster?
- Options: Low, as the catalog says now, or Severe, as the spec proposes.
- Recommendation: Severe, because the blast can kill most of a state's population and strike several continents.
- If not answered: Severe is used and the catalog row is changed with it.
- Source: `docs/specs/047_boom_specs/README.md`, Open questions.

### 5. Event 047 Boom!: a choice for the country that is hit

- Question: Should the country that is hit get one choice, or should the event stay without any?
- Options: no choice, or one choice between paying political power to evacuate survivors and leaving them in place.
- Recommendation: no choice, because the accepted design keeps the blast simple and the famine and migration systems already give the player something to do afterwards.
- If not answered: no choice is added.
- Source: `docs/specs/047_boom_specs/README.md`, Open questions.

### 6. Type, Chaos level and cluster of events whose spec still calls them proposals

- Question: Can the type, Chaos level and cluster proposed in the specs be entered in the catalog as they stand?
- Options: accept them all, or name the rows to change.
- Recommendation: accept them all; the catalog rows are blank or describe an older idea.
- If not answered: the values in the specs are used.
- Source: the README or core part of each event in the table below, and the event catalog.

| Batch | Event | Type | Chaos level | Cluster and severity |
| --- | --- | --- | --- | --- |
| 2 | 123 Equipment choice | Minor Repeatable | 1 | Sudden Abundance and Military Preparation, both Medium |
| 3 | 102 Serial killer | Minor Fire-Once | 1 | None |
| 3 | 132 Secret Society Influence | Minor Fire-Once | 1 | Intelligence, Medium, and Domestic Unrest, Low |
| 5 | 115 Heroic Crusade | Minor Fire-Once | 1 | None |
| 5 | 116 Warlords | Minor Fire-Once | 1 | Liberations, High |
| 5 | 120 Widespread Mutiny | Minor Repeatable | 1 | Domestic Unrest, Low |
| 6 | 051 Heat Wave | Minor Repeatable, while the catalog says Fire-Once | 1 | Natural Disasters, High |
| 6 | 118 Shaman | Minor Fire-Once | 1 | None |
| 6 | 124 Sun moves away | Major | 2 | Natural Disasters, High |
| 6 | 131 Immigrations | Minor Repeatable | 1 | Domestic Unrest, Medium |
| 7 | 107 Lootboxes | Minor Fire-Once | 1 | None |
| 9 | 119 Mistresses | Minor Fire-Once | 2 | None |
| 9 | 121 Investment | Minor Repeatable | 1 | Positive Economy, Low |
| 9 | 122 Gandhi | Minor Fire-Once | 1 | Liberations, High |

## Batches 3, 4 and 5, 26 to 28 December

No decision is open apart from the rows of entry 6.

## Batch 6, 29 December

### 7. Event 043 Monsters from the Deep: cluster

- Question: Does the sea monster event belong to the Alien Invasions cluster or to no cluster?
- Options: Severe member of Alien Invasions, as the catalog says, or no cluster, as the spec says.
- Recommendation: Severe member of Alien Invasions, because the spec left it out only partly by the brief's later wording and partly because the cluster did not exist in its catalog copy, and the batch 10 proposals for 158 and 162 build on it.
- If not answered: the existing membership stays.
- Source: `docs/specs/043_monsters_from_the_deep_specs/README.md`; `docs/spreadsheets/chaos_redux_clusters_catalog.csv`, cluster 17; `docs/plans/release_batch10_maintainer_decisions.md`.

### 8. Event 085 Ten Plagues of Egypt: Evolution III without world endings

- Question: What should Evolution III do when the player has switched world endings off?
- Options: allow exactly one renewed round of plagues when global Wrath is extreme, or allow none.
- Recommendation: exactly one renewed round, so the evolution still matters without an endless cycle.
- If not answered: one renewed round is used.
- Source: `docs/specs/085_ten_plagues_of_egypt_specs/README.md`, Open question 1.

### 9. Event 085 Ten Plagues of Egypt: Boils, only if the disease system cannot carry it

- Question: If the disease system cannot take an outbreak that is not a weapon, may Boils cause deaths through its own rule instead?
- Options: allow that substitute, or extend the disease system first.
- Recommendation: try to extend the disease system, and allow the substitute only if that fails.
- If not answered: the lane tries the disease system first; if that fails, Boils stays unfinished, because the brief asks for the disease system.
- Source: `docs/specs/085_ten_plagues_of_egypt_specs/README.md`, Open question 2.

## Batch 7, 30 December

### 10. Event 104 Rule: the game may have no way to change game rules mid-campaign

- Question: What should this event do if the game cannot change its own game rules during a campaign?
- Background: the installed 1.20.3 effect documentation lists an effect for country permissions but none that sets a game rule, so this is likely; a live test has not been made.
- Options: change real country-level rules for every country instead and describe them as such, or hold the event back.
- Recommendation: test it before 30 December, and use country-level rules if the test fails, with a report that says plainly what changed.
- If not answered: the event is held back if the test fails, because its spec forbids a substitute without approval.
- Source: `docs/specs/104_rule_specs/104_rule_native_feasibility.md` and `104_rule_coding_prompt.md`, first blocking gate.

### 11. Event 090 Deal with the Devil: countries with a single state

- Question: May a country with only one state be chosen as host, although it cannot lose land to the Dominion and stay playable?
- Options: leave such countries out, or design a separate version for them.
- Recommendation: leave them out; a host needs at least one connected region it can lose while keeping its capital.
- If not answered: they are left out.
- Source: `docs/specs/090_deal_with_the_devil_specs/README.md`, Open question 1.

### 12. Event 103 Chaos Directorate: if a player cannot control the boss

- Question: If a player turns out to be unable to take control of the Directorate, may its order decisions be for the AI only and its three boss-player achievements be dropped?
- Options: accept that reduction, or hold the event until player control works.
- Recommendation: accept it, but only after a test shows that control does not work, because the boss still conquers and resists as designed.
- If not answered: the full version is built; if control fails, the AI plays the boss and the three achievements are reported as missing.
- Source: `docs/specs/103_chaos_directorate_specs/00_package_guide.md`, Open question 1.

### 13. Event 046 The Great Shuffle: how much Evolution V may change

- Question: May one firing at 1,000 Chaos or more shuffle almost everything for every country at once?
- Options: keep nearly full coverage, or set a ceiling below it.
- Recommendation: keep it, because World Collapse is the end state the event builds toward and the evolution can be switched off.
- If not answered: nearly full coverage is kept.
- Source: `docs/specs/046_the_great_shuffle_specs/README.md`, Open questions.

### 14. Event 089 Doctor Wu: people created by cloning

- Question: May Doctor Wu's medical cloning create a fixed number of people who can each be settled only once, as civilians, soldiers or a unit?
- Options: accept this addition to the shared clone system, or leave it out.
- Recommendation: accept it, because it prevents the same people from being counted twice and leaves existing clone content unchanged.
- If not answered: it is built as specified.
- Source: `docs/specs/089_doctor_wu_specs/integration/`, part 18, item D03.

### 15. Event 089 Doctor Wu: evolutions that were switched off

- Question: If an early evolution was switched off and a later one has already happened, can the early one still happen after it is switched on again?
- Options: it stays skipped for that campaign, or it can still arrive late.
- Recommendation: it stays skipped, because a late arrival would tell the story out of order.
- If not answered: it stays skipped.
- Source: `docs/specs/089_doctor_wu_specs/integration/`, part 18, item N-D11.

## Batch 8, 31 December

No decision is open.

## Batch 9, 1 January

### 16. Event 119 Mistresses: photographs of real people

- Question: Should the suspect-screening game really use at least 800 photographs of real people, given that the player may accuse or kill the people shown?
- Background: the spec asks for at least 1,000 different adult faces, at least 80% of them real photographs with cleared rights, and that amount cannot be assumed to be ready in one batch day.
- Options: keep the 80% share, allow mostly generated fictional faces with the same total, or lower the total.
- Recommendation: keep 1,000 faces but let generated fictional adults make up most of them, and use real photographs only when they are public domain and the person is long dead.
- If not answered: the spec stands, sourcing should start now, and the event stays unfinished until 1,000 cleared faces exist.
- Source: `docs/specs/119_mistresses_specs/119_mistresses_spec_part_11_assets_audio.md`.

### 17. Event 068 ZIN: names and geography

- Question: Should the event use the maintainer's newer names and places for this setting instead of the older ones in this spec?
- Background: several kingdoms and characters have been renamed since the spec was written, and the Worshipdom's homeland, which this spec leaves open, has been fixed.
- Options: update the event to the newer names, or keep the older ones.
- Recommendation: update them, so the retired names do not return.
- If not answered: the newer names and homeland are used.
- Source: `docs/specs/068_zin_specs/068_zin_02_atlas_and_history.md` and `068_zin_07_greater_powers.md`; the maintainer's later naming decisions.

### 18. Event 068 ZIN: civilian life in human societies

- Question: Should human ZIN countries have famine and migration like ordinary countries?
- Options: yes for human societies with ordinary civilian life, or no for every ZIN country, as now.
- Recommendation: yes for the human ones, and no for nonhuman and dark societies.
- If not answered: the recommendation applies.
- Source: `docs/specs/068_zin_specs/README.md`, Open questions.

## Batch 10, 2 January

All 41 proposals are in [release_batch10_maintainer_decisions.md](release_batch10_maintainer_decisions.md): 10 classifications and 31 recommendations, each with a reason.
No answer to them was found.

| Event | Classifications | Recommendations |
| --- | --- | --- |
| 140 Dracula | 1 | 1 to 3 |
| 158 Tomorrow's Girls | 1 | 4 to 6 |
| 139 Mysterious creature | 1 | 7 and 8 |
| 151 Teleportation Experiment | 1 | 9 to 12 |
| 166 The Custerdome | 1 | 13 to 16 |
| 155 Prophet | 1 | 17 to 20 |
| 157 Change capital | 1 | 21 to 23 |
| 138 The Kingdom of the Mountains | 1 | 24 |
| 144 Freedom or Death | 1 | 25 to 27 |
| 162 Tin foil hat | 1 | 28 to 31 |

- Question: Can the whole file be accepted?
- Options: accept all of it, or name the numbers to change.
- Recommendation: accept all of it; numbers 13 (what the Custerdome is), 5 (wrongful quarantine) and 29 (a portrait of Franklin Roosevelt with a hat) deserve a look first.
- If not answered: the recommendations apply.

## Checked and not listed

- Decision D-392 of 19 December ships all 88 events at full spec depth, which settles the many notes that call an expanded design unaccepted, including the design of 115, the parts of 038 that were once deferred, the four body models of 084 and the optional animation of 051.
- The identity decisions of 24 and 25 October in the [shared identifier registry](../specs/shared_identifier_registry.md) settle the owner of Sparta (111, not 108), the first free box of 107 and the cluster of 109.
- The flat version of 097 was chosen on 10 October, so the questions of its older nested version no longer apply.
- The six open proposals of 032 fall under the general permission recorded in that package to take recommended decisions without asking.
- Technical items for the lanes: the Crusade Council window of 038, the state mapping of 071, the audio licence of 077, attainability of the 103 achievements and the engine checks named in the other packages.
- Grounded portraits still need the maintainer's own styling step, most of all the 80 or more wrestlers of 108; this is work to plan rather than a decision.
