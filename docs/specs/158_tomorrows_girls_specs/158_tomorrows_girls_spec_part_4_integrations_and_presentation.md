# Event 158 Tomorrow's Girls, part 4: integrations and presentation

## Shared systems used

| System | Use | Reference |
| --- | --- | --- |
| Chaos Meter | Gains and reliefs of part 2 through `add_chaos_meter_value` | `docs/systems/chaos_meter/` |
| Condemnation | Exposure from wrongful quarantine | `docs/specs/condemnation_system_specs/` |
| Individual crisis targeting | Host selection and three-crisis cap; a host's slot is held while her window is open or her cell is active | `docs/systems/event_system/individual_crisis_targeting.md` |
| Alien Invasions cluster 17 | Proposed High member alongside Event 43 | `docs/systems/event_system/event_clusters.md` |
| Event log and details | Entry, two evolutions, per-Girl rows in history (actor mapping to hosts) | `docs/systems/event_system/events_log_*.md` |
| Liberation release | Collective end returns states | `docs/systems/liberation_release_coordinator.md` |
| Super-event framework | The Arrival | `chaos-redux-super-events` |
| Settings and manual scenarios | Event toggle, evolution toggles; a triggerable scenario is not proposed | `docs/systems/chaosx_settings/` |
| Multiplayer | Every human is a host; state stored per Girl, no per-client divergence | `docs/systems/chaosx_settings/` |

## Dossier window

An event-owned scripted GUI window, "Dossier": one card per hosted Girl for the viewing player (a second tab for allied Girls shared through Share Findings), the four tell slots as icons that turn from unknown to seen or not seen, six buttons for the decisions, a countdown ring for the window, and a Contact label. The window is the social game: reasoning from partial clues, comparing with allies, deciding under time pressure. Route to `chaosx_event_ui_worker`, following `chaos-redux-scripted-gui`; reference renders for the states: no reads, partial reads, welcomed, quarantined, window closed. Accessibility: tells shown with text labels as well as icons; the window never needs colour alone.

## Tone and text direction

- Viewpoint: a state radio monitor and the host's interior ministry; plain and bureaucratic.
- Show uncertainty: dossiers say what was observed, never what is true.
- The song is described only as a broadcast that pleases listeners; its title appears in the event name and the log only. No lyric, quotation, mood description of its words, or musical analysis of its content.
- Humour mode: dry civil-service irony in option text, never over the quarantine of human Girls, which is treated as a moral cost.
- Words to avoid: invader labels before the Arrival, any wording that tells the player the truth of a Girl.
- Dynamic placeholders: the host's name, the Girl's city, number of tells seen.

## Super-event

"The Arrival": picture of a night city with every window glowing the same pale colour, one street lit differently. Quote candidate from a public-domain work about the unknown arriving, researched by `chaosx_super_event_text_researcher` (not song-related). Music: a specific licensed or public-domain piece researched by `chaosx_super_event_audio_researcher`; it is not the song, and the song is never reproduced or sampled.

## Art list

| Asset | Family | Count |
| --- | --- | --- |
| Event pictures: first broadcast, dossier, quarantine, arrival | `report_event`, `news_event` | 3 and 1 |
| Super-event picture | `super_event` | 1 |
| Decision icons | `decision` | 9 |
| Spirit pictures: Signal Euphoria, Open Arms, Wrongful Quarantine, Witch Hunt, Fear of Tomorrow | `idea_spirit` | 5 |
| Awakened-cell state modifier icon | `state_modifier` | 1 |
| Girl portraits (fictional, spread across eras and regions), The Voice | `leader_portrait` via `hoi4.image_portrait` | 9 |
| Collective flag | `flag` | 1 |
| Dossier board texture, tell slot icons (four kinds, three states each) | `gui_texture`, `modifier_stat_icon` | 1 and 12 |
| Achievement icons | `achievement` | 3 states each |
| Contact bar pulse (optional) | `anim_blend_glow` | 1 |

## Achievements (proposals)

1. "Trust, Verified": host a Girl, read all four slots and rule correctly.
2. "Quiet Night": Signal Fades with no wrongful quarantine anywhere in the world.
3. "Beautiful Stranger": hold the Collective's capital as the original host of the Voice's Girl.
Rules follow `docs/systems/custom_achievements.md`; no award on manual setups.
