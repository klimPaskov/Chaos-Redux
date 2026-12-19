# Event 151: Teleportation Experiment

Status: unresolved proposal for maintainer acceptance, per CLAUDE.md "Specs and Plans". Nothing here is accepted, implemented or validated.
Prepared 19 December 2026 for implementation on 29 December 2026 by one session.

## Identity

| Field | Value | Basis |
| --- | --- | --- |
| Event ID | 151 | Catalog |
| Name | Teleportation Experiment | Catalog |
| Catalog idea | A teleportation experiment makes one division vanish. A later breakthrough can move several divisions and shorten the cooldown. | Catalog |
| Evolution IV | A teleportation breakthrough moves multiple divisions and shortens the cooldown. | Catalog (the other evolution slots are blank) |
| Type | Minor, fire once | Proposed, `unresolved` |
| Chaos level | 2 (Gathering Storm) | Proposed, `unresolved` |
| Cluster | 11 Various Anomalies, proposed Medium member | Proposed, `unresolved` |
| Evolutions | The catalog places the breakthrough in slot IV. The proposal keeps it as the only evolution and asks whether it should occupy slot I instead (question 1). | `unresolved` |
| New country tag, super-event | None | |

## The experience in one paragraph

A government's secret laboratory sends a division into a humming field and the division is not there any more. Days later it is somewhere else, or it never comes back. The program is the player's to continue: each test moves a division across the map in an instant, with odds that improve as the laboratory learns. When the physics finally holds, the program breaks through and sends whole stacks of divisions across the world at once, on a shorter cooldown.

## Package map

| File | Contents |
| --- | --- |
| [Part 1: Core flow and targeting](151_teleportation_experiment_spec_part_1_core.md) | Host selection, the opening vanishing, program phases, Beacons, endings |
| [Part 2: Mechanics and values](151_teleportation_experiment_spec_part_2_mechanics_and_values.md) | Test Division, outcome table, Calibration, Gate Transfer, constants |
| [Part 3: Decisions, AI and balance](151_teleportation_experiment_spec_part_3_decisions_ai_balance.md) | Decisions, AI, arithmetic, scenarios |
| [Part 4: Integrations and presentation](151_teleportation_experiment_spec_part_4_integrations_and_presentation.md) | Shared systems, text direction, art, achievements |
| [Acceptance matrix](151_teleportation_experiment_acceptance_matrix.md) | Every item with its check |

## Open questions for the maintainer

1. Evolution slot: keep the breakthrough in slot IV as the catalog has it, or renumber it as Evolution I.
2. Whether the optional rival-espionage hook (part 3) is wanted.
3. Whether a Drift or a Delay may place a division in an allied country's territory (the proposal allows allies and host-controlled states only).
4. Whether a decision with a state target (the proposal) is the preferred control, or a map-click interface.

## Tooling as of 19 December 2026

- Imagegen families (`hoi4.image_*`): `report_event` for the laboratory, the vanishing and the return pictures, `news_event` for the breakthrough picture, `decision` for five decision icons, `idea_spirit` for Program Funding and Displacement Shock, `state_modifier` for the Beacon and Gate states, `building` optional for a Gate landmark, `division_emblem` for the Test Division, `achievement` for the three states of each achievement, `anim_blend_glow` optional for the Calibration pulse.
- Renders: `hoi4.event_render` for the chain, `hoi4.decision_inspect` for the target decisions and their state lists, `hoi4.map_inspect` to confirm radar stations as Beacons.
- Scenario tests: `hoi4.scenario_test` for the opening vanishing, each outcome, the cooldown and the Gate Transfer, `hoi4.mechanic_test` for the outcome probabilities and the Calibration arithmetic, `hoi4.probability_analyze` (compare, sweep over Calibration) for the outcome table.
- Script checks: `hoi4.script_validate`, `python -B .tools/check.py quick`.
- Fire test: the daily test overlay fires event 151.
- 3D units: none. The Test Division is an existing infantry template; the Gate and Beacons are existing radar stations.
- Portraits of real people: none. If a scientist advisor is added later it is a fictional character through `hoi4.image_portrait`.
