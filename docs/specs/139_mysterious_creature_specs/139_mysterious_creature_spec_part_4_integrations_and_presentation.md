# Event 139 Mysterious creature, part 4: integrations and presentation

## Shared systems used

| System | Use | Reference |
| --- | --- | --- |
| Famine system | Crop loss is a food shock input to the state's Food Security; no parallel food number | `docs/systems/famine_system.md` |
| Deaths ledger | Cycle deaths through the exact-loss helper with the cause Creature | `docs/systems/chaos_meter/chaos_meter_deaths_mechanic.md` |
| Chaos Meter | Small gains and reliefs of part 2 | `docs/systems/chaos_meter/` |
| Individual crisis targeting | Target selection and the cap of three | `docs/systems/event_system/individual_crisis_targeting.md` |
| Migration | Evacuation of a feeding region is possible through ordinary migration orders; nothing special is added | `docs/systems/migration_system.md` |
| Event log and details | Entry, evolutions, per-creature rows with host actors | `docs/systems/event_system/events_log_*.md` |
| Repeatable weight recovery | Standard repeatable behavior | `docs/systems/event_system/` |

The creature is deliberately not a unit: no sub-unit registration or test-country package is needed.

## Text direction

- Viewpoint: provincial reports, farmers' accounts, a district gendarmerie, the hunters' own log.
- Uncertainty: descriptions come from witnesses and contradict each other until Knowledge rises. Never state the species before the reveal.
- Tone: rural dread with a thread of dry humour in the hunters' voice; deaths are described plainly and respectfully.
- Words to avoid: monster labels before the reveal, cryptozoology jargon, any real folk creature name used as a joke.
- Placeholders: the state, the species noun (after reveal), the days since last sighting.
- Research need: regional folklore for the host country for flavor (the news pictures carry a different "local legend" per region); research handled in localisation, not as a gameplay branch.

## Presentation

No custom window. A decision category with tooltips, a state modifier on feeding grounds, one map popup at each cycle only for the player (muted, grouped to avoid spam). Event pictures progress with Knowledge. No super-event.

## Art list

| Asset | Family | Count |
| --- | --- | --- |
| Sighting pictures per species (shadow variants and revealed variants) | `report_event` | 5 and 5 |
| Kill picture | `report_event` | 1 |
| Panic and spread newspaper pictures | `news_event` | 2 |
| Category picture and icon | `decision_category_picture`, `decision_category_icon` | 1 and 1 |
| Decision icons | `decision` | 8 |
| Spirit pictures: Unease or Panic, Hysteria, Trophy, Legend | `idea_spirit` | 4 |
| Feeding Ground modifier icon | `state_modifier` | 1 |
| Master Tracker card (fictional) | `advisor_card` via `hoi4.image_portrait` | 1 |
| Achievement icons | `achievement` | 3 states each |

## Achievements (proposals)

1. "Nothing Left but Tracks": slay a creature within 90 days of the first Sighting.
2. "Wrong Kind of Bait": slay a creature after the player used its resisted response at least three times.
3. "Beast of Two Nations": a creature that crossed a border is slain by a country that did not originally host it.
Rules follow `docs/systems/custom_achievements.md`.
