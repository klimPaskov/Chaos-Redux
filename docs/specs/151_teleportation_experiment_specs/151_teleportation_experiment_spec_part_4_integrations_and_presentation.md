# Event 151 Teleportation Experiment, part 4: integrations and presentation

## Shared systems used

| System | Use | Reference |
| --- | --- | --- |
| Stockpile and equipment debit | The Test Division's real cost through the shared stockpile debit helpers | `common/scripted_effects/chaosx_dynamic_effects.md` (`stockpile_debit_helpers`) |
| Units and divisions skill | Template, locked template, unit spawn conservation, manpower handling | `chaos-redux-units-divisions` |
| Chaos Meter | Gains and reliefs of part 2 | `docs/systems/chaos_meter/` |
| World tension | Per-test tension | `docs/systems/world_threat_mechanic.md` (read for tension hooks) |
| Individual crisis targeting | Host selection and the cap | `docs/systems/event_system/individual_crisis_targeting.md` |
| Event clusters | Proposed member of Various Anomalies | `docs/systems/event_system/event_clusters.md` |
| Event log and details | Entry and the breakthrough evolution with host actor mapping | `docs/systems/event_system/events_log_*.md` |
| Test country | The Test Division template is an existing infantry template; no sub-unit or equipment registration is required, so no CXT package is added | `docs/testing/chaosx_test_country.md` |

## Text direction

- Viewpoint: the laboratory's field notebook and the general staff's incident reports.
- Uncertainty: the first reports do not use the word teleportation. The log says "the division is not at its post"; the word appears only after the first return.
- Tone: dry and procedural, with awe that the staff officers are embarrassed by. Losses are described in procedural terms with respect for the soldiers; no joke at a loss.
- Words to avoid: science-fiction slang, "portal", game terms such as Calibration in prose (use laboratory language such as "the alignment").
- Placeholders: the host, the Gate state, the Beacon state, the number of days of limbo.

## Presentation

No custom window and no super-event. The Beacon and Gate states are highlighted by the decision target selector. An optional frame animation (`anim_blend_glow`) pulses the category icon in the decision list while the cooldown is ready.

## Art list

| Asset | Family | Count |
| --- | --- | --- |
| Event pictures: laboratory, empty field, the return | `report_event` | 3 |
| Breakthrough newspaper picture | `news_event` | 1 |
| Decision icons | `decision` | 5 |
| Spirit pictures: Program Funding, Displacement Shock | `idea_spirit` | 2 |
| Beacon, Gate and Ruin state icons | `state_modifier` | 3 |
| Test Division emblem | `division_emblem` | 1 |
| Gate landmark (optional) | `building` | 1 |
| Achievement icons | `achievement` | 3 states each |
| Pulse (optional) | `anim_blend_glow` | 1 |

## Achievements (proposals)

1. "Arrival Time Is Approximate": three consecutive Arrive outcomes.
2. "Nobody Ordered This Division": a division returns from a Delay of 25 days or more at a Beacon that was captured during limbo (redirected).
3. "Rapid Redeployment": complete a Gate Transfer of four divisions to an overseas Beacon while at war.
Rules follow `docs/systems/custom_achievements.md`.
