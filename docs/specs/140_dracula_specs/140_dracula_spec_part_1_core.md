# Event 140 Dracula, part 1: core flow and targeting

All design here is `unresolved` pending maintainer acceptance. Numbers are named constants listed in part 2.

## Ring states

The Carpathian ring is the set of vanilla states 84 Transylvania (the heart), 76 North Transylvania, 82 Banat, 83 Crisana and 80 Bucovina. The Count rests in state 84. Implementers confirm ids and current owners with `hoi4.map_inspect` and `hoi4.source_lookup` before coding; the ring is stored in a global array so a later map change edits one place.

## Who is the target

The target is the current controller of state 84 (the "warden"), whoever it is: Romania, Hungary, Germany after conquest, the Soviet Union, the player, or a puppet. If state 84 has no controller or is controlled by a capitulated country, the event is unavailable. Target weight follows the individual crisis targeting rules in `docs/systems/event_system/individual_crisis_targeting.md` (three-package cap, load factor), so a country already carrying three crises is skipped. A player warden faces the shorter Terror clock (part 2, `warden_player_gain_factor`) as the shared player rule requires. The warden may change during the event by conquest; the title "warden" follows state 84's controller each month and the former warden is remembered for the kingdom's first war.

## Phases

| Phase | Entry | Exit | What happens |
| --- | --- | --- | --- |
| 1 Terror | Event fires | Hunt reaches 100 (Count slain), or Terror reaches 100 | The Count stalks the ring. Terror rises monthly, Hunt rises only through actions. Ring states lose people and gain unrest. |
| 2 Reckoning | Terror reaches 100 | Same day | If Hunt is below `hunt_safe_threshold` the kingdom is founded (phase 3). If Hunt is at or above it the Count is cornered: a Last Stand event (one battalion fight in state 84 resolved by a Hunt roll) either slays him or lets him flee into the kingdom path with half the ring. |
| 3 Kingdom | Kingdom founded | Kingdom capitulates, Count dead without a coffin, or ending reached | Evolution I. The ring states flip to the Vampire Kingdom, which declares war on the former warden at once. |
| 4 Voyage | Kingdom holds at least `voyage_state_count` states or `voyage_days` have passed | Kingdom ends, or England falls | Evolution II. The Count and a Thrall levy sail for England with a coffin ship mission. |
| 5 Night | Kingdom holds at least `night_state_count` states | Kingdom ends | Evolution III. Fear of Dracula spreads to every neighbor of the kingdom and Blood income rises. |

Phase 1 can also end with the Count slain early. That is the only clean ending of the event and awards its achievement, a small Chaos reduction and the Slayer spirit for the warden.

## Founding the kingdom

Founding is one atomic effect on the warden's scope:
1. Create the Vampire Kingdom tag (its own country tag file, `common/country_tags/140_dracula_countries.txt`).
2. Transfer ownership of every ring state whose local Terror is at or above `state_flip_terror` to the kingdom; state 84 always flips. Cores and the capital in 84 are set.
3. Spawn the Count unit in state 84 (part 2) and a Thrall levy sized by flipped states.
4. Create the war: kingdom against the former warden with a wargoal tied to the flipped states' former owner, and a guarantee-free declaration so allies of the warden may join through the normal call to arms.
5. Add the Chaos gain `chaos_kingdom_founded` and fire the super-event.

If the warden is the player the same sequence applies, and the player keeps full control of their remaining country; the event never removes the player.

## The kingdom's war on England

Evolution II marks England (the current holder of the tag ENG, or the United Kingdom successor if the tag changed) as the Voyage target. If England no longer exists, the kingdom picks the strongest naval power by existing Chaos Redux target helpers. The kingdom declares war when the Voyage mission completes (part 2). The Count unit is not transported by the naval engine: the Voyage is a mission, and on completion the Count is recreated in a British port state with a Thrall levy. Between sailing and arrival the Count is hidden from the kingdom's order of battle, and its absence starts the Coffin clock (part 2) so the "one battalion decides the fate" rule has teeth.

## Ending conditions

| Ending | Condition | Result |
| --- | --- | --- |
| Slain in the Carpathians | Hunt 100 during phase 1 | Terror cleared, spirits removed, achievement |
| Kingdom broken | Count slain and no coffin intact for `coffin_grace_days` | Kingdom capitulates, its states return by the shared liberation release coordinator, Fear removed worldwide |
| Kingdom conquered | Kingdom capital state occupied and kingdom capitulated | Same as above, plus the Count flees as a hidden 1-battalion Fugitive (no further effects) |
| Night endures | Evolution III active for `endless_night_days` with the Count alive | No end; the event continues as a lasting world threat and the world-threat state (`docs/systems/world_threat_mechanic.md`) is notified |

There is no automatic termination. A hunting country can always end the Count by reaching Hunt 100 against the kingdom's Count unit during phase 3 through a Hunt-by-battle path (part 3, mission "The Stake").

## Fear of Dracula

Every country that borders a ring state in phase 1, or borders any kingdom state in phases 3 to 5, receives the Fear of Dracula national spirit (part 2). The spirit lifts when the country confronts the kingdom, defined as meeting any one of: it is at war with the kingdom and has held a kingdom state for `confront_hold_days`; it has completed the mission "Close the Passes" without the kingdom having conquered its territory; the Count is slain. Fear is applied per country and removed per country, so neighbors act at their own pace.

## Selection and pacing notes

- The event is a Major. It uses the adaptive major buildup, resets it on firing and counts once for pacing.
- Dracula does not fire if the warden is already involved in a crisis from another event that changes state 84 control within its first month, which avoids a race with Soviet Collapse or Independence Wave creating the same tags.
- Evolutions I to III advance by their own conditions, not by Chaos thresholds alone; the Chaos thresholds only gate the final evolution (part 2).
