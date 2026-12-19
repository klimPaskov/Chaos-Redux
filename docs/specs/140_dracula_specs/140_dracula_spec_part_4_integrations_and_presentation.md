# Event 140 Dracula, part 4: integrations and presentation

## Shared systems used

| System | How Dracula uses it | Reference |
| --- | --- | --- |
| Chaos Meter | Direct gains and reliefs listed in part 2 through `add_chaos_meter_value`; war declaration counting applies to the kingdom's declarations through the existing war hook | `docs/systems/chaos_meter/` |
| Deaths ledger | Monthly ring losses recorded with the cause Dracula, population applied through the exact-loss helper so recruitable manpower is not credited | `docs/systems/chaos_meter/chaos_meter_deaths_mechanic.md`, `apply_exact_state_civilian_population_loss` |
| Migration and civilian transfer | Evacuate the Valleys submits a request; the primitive owns the debit and credit | `docs/systems/migration_system.md`, `docs/systems/civilian_transfer_system.md` |
| Condemnation | The Tithe action adds exposure | `docs/specs/condemnation_system_specs/` |
| Individual crisis targeting | Warden selection and the three-package cap; the warden counts as one package until the Count is slain or the kingdom ends | `docs/systems/event_system/individual_crisis_targeting.md` |
| Event log and details | Entry, three evolutions, history rows with actor mapping | `docs/systems/event_system/events_log_*.md` |
| Liberation release | The ending "Kingdom broken" returns flipped states through the shared coordinator | `docs/systems/liberation_release_coordinator.md` |
| World threat | Evolution III raises the world-threat flag | `docs/systems/world_threat_mechanic.md` |
| Super-event framework | One super-event, the founding | `chaos-redux-super-events` |
| Settings | Event toggle, evolution toggles in Event Details | `docs/systems/chaosx_settings/` |
| Test country | The kingdom tag and Count unit register a CXT setup effect per CLAUDE.md section 4.11 only if question 3 of the README makes the Count a dedicated sub-unit | `docs/testing/chaosx_test_country.md` |

## Event log and details

Direction only, no final text. The entry row names the warden country and the ring. The evolution rows name the kingdom and later England. Details explain requirements in the standard form (Chaos tier, kingdom state counts) and show the Terror and Hunt values in the details window. Tone: Gothic report, restrained, with period newspaper register for the news pictures and dry irony for the neighbors' Fear text. Atrocity wording around ring losses stays plain, never comic.

## Window

A small event panel, "The Hunt", shows two bars (Terror, Hunt), the ring map button and the three most recent expeditions. It is event-owned and routes to `chaosx_event_ui_worker`, following `chaos-redux-scripted-gui`; reference render checked with `hoi4.gui_render`. If the maintainer prefers, the Terror and Hunt values can instead live in decision-category tooltips (no window); flagged as an open point.

## Super-event

"The Vampire Kingdom Rises": picture of the Carpathian castle over a darkened valley, a quote candidate from Stoker's 1897 novel (public domain, research through `chaosx_super_event_text_researcher`) or an attributed folk saying, and gothic organ music researched by `chaosx_super_event_audio_researcher`. Shown once at founding.

## Art list

| Asset | Family | Count | Note |
| --- | --- | --- | --- |
| Event pictures: terror, expedition, cornering, kingdom founded, voyage, endurance | `report_event` and `news_event` | 4 and 2 | Period style |
| Super-event picture | `super_event` | 1 | |
| Decision icons | `decision` | 12 | One per decision |
| Idea pictures: Fear of Dracula, Slayer, Night Terror | `idea_spirit` and `state_modifier` | 3 | |
| Count Dracula, Professor Van Helsing portraits | `commander_portrait`, `advisor_card` | 2 | Fictional route through `hoi4.image_portrait`, archived by `chaosx_portrait_creator` |
| Vampire Kingdom flag | `flag` | 1 | Three sizes |
| Panel texture | `gui_texture` | 1 | |
| Achievement icons | `achievement` | 3 | Locked, unlocked and hidden states |
| Count counter (optional) | `counter_small`, `counter_large` | 2 | Only if question 3 selects it |
| Faint pulse on the Terror bar (optional) | `anim_blend_glow` | 1 | Frame sheet by `chaos-redux-frame-animation` |

All sprites are registered in `interface/` `.gfx` before art is requested so filenames never change.

## Achievements (proposals)

1. "Garlic Diplomacy": slay the Count in phase 1 within 12 months as the warden.
2. "Night Falls on London": the kingdom or its Count captures London (or an English capital state).
3. "Sunrise Over the Carpathians": break the Vampire Kingdom after Evolution II began.
Rules follow `docs/systems/custom_achievements.md`: ironman-safe, no manual-scenario award.
