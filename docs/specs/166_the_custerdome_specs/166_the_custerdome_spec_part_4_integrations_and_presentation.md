# Event 166 The Custerdome, part 4: integrations and presentation

## Shared systems used

| System | Use | Reference |
| --- | --- | --- |
| Chaos Meter | The monthly sample reads `chaos_meter_value` and the tier range constants; gains and reliefs of part 2 | `docs/systems/chaos_meter/` |
| World-end catalog | Pax Custeriana as an ending with its own toggle (question 3) and the Dome Closes as a non-ending | `docs/systems/event_system/events_log_world_end_scenarios.md` |
| Diplomacy and war | White peace through the shared helper, breach sanctions, opinion modifiers, liberation of the site | `chaos-redux-diplomacy-war`, `docs/systems/liberation_release_coordinator.md` |
| Condemnation | Breach exposure | `docs/specs/condemnation_system_specs/` |
| Migration and civilian transfer | Evolution II settlers | `docs/systems/migration_system.md`, `docs/systems/civilian_transfer_system.md` |
| Famine | Famine and contamination states are the settler sources | `docs/systems/famine_system.md`, `docs/systems/air_cleanliness/` |
| Event log and details | Entry, two evolutions, streak log in Details | `docs/systems/event_system/events_log_*.md` |
| Triggerable scenarios | A manual scenario "The Dome Opens" with a fresh id from the registry | `docs/systems/event_system/triggerable_scenarios.md` |
| Super-event framework | Two super-events | `chaos-redux-super-events` |
| Test country | No new equipment or sub-unit, so no CXT package | `docs/testing/chaosx_test_country.md` |
| Custom achievements | Three achievements | `docs/systems/custom_achievements.md` |

## Accord window

An event-owned scripted GUI: members list with flags and join dates, the Treasury and the current payout per member, the next evolution timer, the streak log (before the Dome opens, in Event Details instead), a button each for Join, Leave, Submit to the Dome and Retire. Route to `chaosx_event_ui_worker`, following `chaos-redux-scripted-gui`; reference renders for: not a member, member, duel pending, Evolution II settlers, Dome closed. Contrast and non-colour cues are required.

## Tone and text direction

- Viewpoint: a ringmaster's bills and a newspaper of the Montana plain; the voice of the wire services for the world.
- Information: the streak is visible and honest; the Dome's glitter is shown with a hint that someone is selling something.
- Tone: affectionate irony and grand showmanship, never mocking suffering; duels end wars, so wounded pride and relief are both present; a loser's concession text is sober.
- Words to avoid: any quotation of the film the name echoes, any real person's words; General Custer is a name on a signboard, not a speaker.
- Placeholders: host country, members count, Treasury, date.

## Super-events

1. "The Dome Opens" (1 January 1945): the Dome lit against a winter plain, with a quote candidate on peace and wealth researched by `chaosx_super_event_text_researcher`; music through `chaosx_super_event_audio_researcher`.
2. "Pax Custeriana": a world festival picture, a different quote and a closing stinger.
Both research handoffs are required before final text.

## Art list

| Asset | Family | Count |
| --- | --- | --- |
| Event pictures: the site, the charter, the first duel, closing gates | `report_event`, `news_event` | 3 and 1 |
| Super-event pictures | `super_event` | 2 |
| Category picture and icon | `decision_category_picture`, `decision_category_icon` | 1 and 1 |
| Decision icons | `decision` | 6 |
| Spirit pictures: Dome Prosperity, Accord Member, Charter Host | `idea_spirit` | 3 |
| Dome site modifier icon | `state_modifier` | 1 |
| Dome landmark icon | `building` | 1 |
| Custerdome flag | `flag` | 1 |
| Ringmaster portrait (fictional) | `leader_portrait` via `hoi4.image_portrait` | 1 |
| Accord emblem | `faction_logo` | 1 |
| Window texture | `gui_texture` | 1 |
| Achievement icons | `achievement` | 3 states each |
| Dome lights (optional) | `anim_blend_glow` | 1 |

## Achievements (proposals)

1. "Calm Year": be the host of the Dome (the site owner) when it opens.
2. "Two Men Enter": win a duel as the weaker side (r below 0.7).
3. "Everyone Goes Home": be a member at Pax Custeriana without having been expelled.
Rules follow `docs/systems/custom_achievements.md`; no award on the manual scenario.
