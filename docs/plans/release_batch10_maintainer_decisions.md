# Release batch 10 maintainer decisions

This list gathers the classification and the non-technical design and canon questions for events 140, 158, 139, 151, 166, 155, 157, 138, 144 and 162.
The decisions are due by 23 December, ahead of batch 10 on 29 December, and nothing in batches 1 to 9 depends on them.
Every item carries one recommended answer and one line of reasoning, so accepting the whole file settles all of it and only disagreements need a reply.
Technical questions (tag collisions, registry generators, coordinator reuse, tuned numbers) are settled separately.
Disposition of every item below: proposed, awaiting maintainer acceptance.

## Classification (proposed, awaiting maintainer acceptance)

The catalog rows for nine of the ten events have blank Type, Chaos level and cluster.
Event 166 is already Major in the catalog.
Levels follow the specs and the catalog pattern that the level is the minimum Chaos tier, with clusters taken from the existing cluster catalog.

| Event | Type | Chaos level | Cluster | Modelled on | Why |
| --- | --- | --- | --- | --- | --- |
| 140 Dracula | Major | 3 | None | 2 Zombie Outbreak, 20 The Black Plague | A one-time country-founding terror that threatens the world, like the other Majors, and Rising Chaos suits a supernatural kingdom. |
| 158 Tomorrow's Girls | Minor Fire-Once | 2 | 17 Alien Invasions (High) | 43, the cluster's Severe member | A single invasion that begins through a hidden-identity game, and the cluster already holds the alien theme. |
| 139 Mysterious creature | Minor Repeatable | 1 | None | 37 Mysterious People, 53 Mysterious Man | A local hunt that can recur in any major country, and cluster 11 is fire-once at level 4. |
| 151 Teleportation Experiment | Minor Fire-Once | 2 | 11 Various Anomalies (Medium) | 42 Equipment from Heavens, 47 Boom! | One host runs one program, and the cluster holds the genuine anomalies. |
| 166 The Custerdome | Major | 1 | None | 25 Alien Technology in Antarctica, 30 Time Traveler | The catalog already says Major, and the extra Calm Year streak is a fire condition rather than a higher tier. |
| 155 Prophet | Minor Fire-Once | 2 | 4 Peace (Medium) | 9 White Peace | One pilgrimage per campaign, and a preacher of peace needs wars to matter. |
| 157 Change capital | Minor Repeatable | 2 | 14 Randomizations (High) | 46 Unknown Event | Each firing is an independent randomisation, and event 46 already holds the Medium slot. |
| 138 The Kingdom of the Mountains | Minor Fire-Once | 2 | 6 Formables (High) | 12 Africa Is One, 48 Old Great Bulgaria | A country is founded once per campaign, like the other formable unions. |
| 144 Freedom or Death | Major | 3 | 2 Liberations (High) | 5 Soviet Union Collapse, 6 Independence Wave | A world-scale shock that fires once, built on the liberation events. |
| 162 Tin foil hat | Minor Fire-Once | 2 | 17 Alien Invasions (Low) | 43, 36 Chemical and Biological Weapons Convention | A single United States coalition reacting to alien fear, as the cluster's mildest member. |

## Recommendations

### 140 Dracula

1. Recommended: keep all three evolutions (The Vampire Kingdom, Voyage to England, Night Over the World).
   Why: the catalog idea already names the kingdom, the attack on England and the threat to the world, so the evolutions are the idea's own stages.
2. Recommended: the Count is a dedicated one-battalion sub-unit with its own counter, registered through the test-country extension contract.
   Why: the catalog makes this single unit the kingdom's fate, so it should read as a distinct, killable thing on the map.
3. Recommended: no Tithe action.
   Why: paying civilian lives to slow Terror adds a morally heavy lever the catalog idea does not ask for.

### 158 Tomorrow's Girls

4. Recommended: keep the mild stability bonus from the signal before the Arrival.
   Why: people feeling slightly better for hearing it is the hook that makes the invasion creepy rather than loud.
5. Recommended: quarantine of wrongly judged humans carries Condemnation only and does not feed the camp or genocide systems.
   Why: a guessing game with imperfect clues should not trigger the mod's heaviest atrocity systems.
6. Recommended: a dedicated dossier window owned by the event, built through the event UI route.
   Why: judging eight women from imperfect clues is a reading task, and a dossier with the tells side by side makes the guessing game playable.

### 139 Mysterious creature

7. Recommended: keep both evolutions, It Learns and The Brood.
   Why: evolutions are the standard Chaos escalation, and the Brood is the repeatable event's high-Chaos payoff.
8. Recommended: no cluster.
   Why: cluster 11 is fire-once at level 4 and cannot hold a repeatable level 1 event.

### 151 Teleportation Experiment

9. Recommended: renumber the breakthrough as Evolution I, the only evolution.
   Why: a lone evolution in slot IV would sit behind the highest Chaos threshold and hide the content the idea promises.
10. Recommended: include the rival-espionage hook.
    Why: other countries trying to steal the program makes the laboratory a target and ties the event to the intelligence systems.
11. Recommended: a Drift or a Delay may place a division in an allied country's territory and in host-controlled states.
    Why: this is the proposal's own rule, and it keeps the chaos inside the player's reach without trespassing on enemies.
12. Recommended: a decision with a state target, not a map-click interface.
    Why: decisions are the established control and need no new input system.

### 166 The Custerdome

13. Recommended: the Custerdome is a domed arena free city on the old Montana frontier, named for General Custer in text only, where champions settle disputes before a paying crowd and the gate receipts make everyone rich.
    Why: it fits the catalog's "place of wealth and peace" and echoes a famous arena film without quoting or depicting it.
14. Recommended: the event fires automatically on the first monthly sample on or after 1 January 1945 once the Calm Year streak holds, not through a weighted Major draw.
    Why: it is an earned milestone, and a lottery would let a calm year fail to pay off.
15. Recommended: yes, Pax Custeriana is a world ending with its own checkbox in the world-end catalog, and the global Disable World End setting also switches it off.
    Why: this is consistent with every other world end, and the Dome Closes stays a non-ending failure branch.
16. Recommended: the "low Chaos" ceiling is the Calm World tier, below 200.
    Why: it reuses the existing tier range and keeps the streak a rare, readable achievement.

### 155 Prophet

17. Recommended: accept the narrow hook on the native declaration of war for the oath rule.
    Why: it returns at once for any country without the oath flag and prevents a war being punished up to thirty days late.
18. Recommended: the prophet is never killable.
    Why: the pilgrimage is a world-scale narrative, and no country should be able to end it early.
19. Recommended: yes, one super-event for the Truce on the Field.
    Why: it shows the prophet on a silent battlefield as wars end through mediation, with a plain spoken saying as the quote and a quiet choral piece as the sound idea, and it is the peak of the event.
20. Recommended: keep Keep Quietly.
    Why: the hedge gives AI and cautious players a real middle answer at half the benefit and burden.

### 157 Change capital

21. Recommended: ministries are placed by a uniform draw among the owned and controlled states outside the capital, never two in one state, and Evolution I may place them in states without a rail link.
    Why: Cut Off ministries and the Link the Ministry decision are the evolution's gameplay.
22. Recommended: yes, a Seats of Government state map mode.
    Why: players need to see capitals, ministries and Cut Off links across the map at a glance.
23. Recommended: keep the single reroll.
    Why: one costed reroll gives the player agency against a bad draw without removing the randomness the catalog asks for.

### 138 The Kingdom of the Mountains

24. Recommended: yes, one super-event for the coronation of the Kingdom of the Mountains.
    Why: it shows a crown carried up a mountain road to the new fictional monarch, with a short royal proclamation as the quote and a brass-and-horn fanfare as the sound idea, and it is the turn from republic to kingdom.

### 144 Freedom or Death

25. Recommended: Pact members that declare become Associates of the Front and stay in the Pact under the Pact owner's rules.
    Why: a country cannot join two factions, and event 144 should not ask the Pact owner to remove anyone.
26. Recommended: human subjects may choose Remain Loyal at a stability cost.
    Why: a player-controlled subject needs agency, and the cost keeps the choice honest.
27. Recommended: yes, include the net Chaos target compensation.
    Why: native independence awards would otherwise make a mass liberation reduce Chaos, which contradicts a Major shock.

### 162 Tin foil hat

28. Recommended: when the United States already leads a faction, the Anti-Alien Coalition uses the charter spirit on that faction rather than a second faction.
    Why: it is the spec's default and avoids depending on engine support for two factions.
29. Recommended: the sourced hat portrait is for the sitting United States leader at the start, Franklin Roosevelt, and later leaders receive the trait without a portrait variant.
    Why: it bounds portrait work to one grounded subject, supplied by the user through RunPod, while agents source only the placeholder.
30. Recommended: keep the dry satire tone aimed at the institution and never at anyone harmed.
    Why: it matches the catalog idea and the mod's tone, with the hat appearing in summit photographs.
31. Recommended: yes, one super-event for the Welcome Committee's first state banquet.
    Why: it shows a formal dinner with a foil-free table beside the hat-wearing summit photographs, with a deadpan host's toast as the quote and a polite string quartet as the sound idea, and it is the satire's punchline.
