# Event 158 Tomorrow's Girls, part 1: core flow and targeting

All design is `unresolved`. Numbers are constants named in part 2, in `common/script_constants/tomorrows_girls_constants.txt`.

## Flow

| Phase | Entry | Exit | What happens |
| --- | --- | --- | --- |
| 1 First Broadcast | Event fires | `phase1_days` pass | The Signal begins. Eight Girls are assigned to host countries. Each host receives a dossier decision. Verdict windows are open. |
| 2 Judgement | Dossiers issued | Every Girl has a standing verdict or her window closes | Hosts investigate and rule. AI hosts judge by the same clue model. |
| 3 Contact | Any alien Girl welcomed | Contact reaches 100, or all aliens removed | Contact grows each month. Removing a welcomed alien lowers it. |
| 4 Arrival | Contact reaches 100 | Collective ends | Evolution II. Sleepers awaken in the cities where welcomed aliens live. |

Phases 1 and 2 overlap in practice because each Girl has her own window. Phase 3 can be skipped (all aliens quarantined: the signal fades and the event ends peacefully with Chaos relief) or ended early.

## Selection

The origin is a random country weighted by population and radio reach, excluding countries already at the three-crisis cap (`docs/systems/event_system/individual_crisis_targeting.md`). The origin hears the first broadcast and is the first host.
Hosts: every human player country first (up to `girl_count`), then the origin, then countries chosen by weighted draw without replacement, favouring larger populations and neighbouring distinct regions so the eight Girls are spread out. A country hosts at most one Girl. If fewer than `girl_count` countries exist, the remaining Girls are dropped and `alien_count` is clamped.

At fire time the event builds the hidden truth once: `alien_count` aliens drawn uniformly from `alien_min` to `alien_max`, assigned to randomly chosen Girls. A Girl's truth never changes. For each Girl, four hidden tell slots are pre-rolled: a slot is "present" with probability `tell_present_alien` if she is an alien and `tell_present_human` otherwise. The truth and slots are stored per Girl as variables on a global array and never shown directly.

## The Dossier

Each host sees one dossier card: portrait, name, city, four tell slots (each unknown, seen or not seen), investigation buttons, verdict buttons and a countdown to the window's end. Tell slot kinds are fixed: Records (no matching registry entry), Rest (never seen to sleep), Pitch (hums off the broadcast pitch), Trace (unexplained residue on belongings). Descriptions are neutral and never mention the song's content.

An investigation costs a price and reveals the actual state of one chosen slot: present or absent. Each slot can be investigated once. Investigations are limited by cooldown (`investigation_cooldown_days`), so a full read of four slots takes about a month.

## Verdicts

| Verdict | Meaning | Reversal |
| --- | --- | --- |
| Welcome | Treated as a citizen under the Open Arms spirit: stability bonus, aliens grow Contact | Revocation allowed, cost `revoke_pp`, `revoke_stability` penalty |
| Quarantine | Taken into protective custody under a temporary decree. Human: Wrongful Quarantine. Alien: removed, Contact falls | Release allowed, cost `release_pp`, spirit remains for `wrongful_memory_days` |
| No verdict | Window closes with no decision | Same effect as Welcome without the spirit, so hesitation helps the aliens |

A verdict is never revealed as right or wrong by the event. The truth is revealed only by consequences: Contact growth for aliens, Condemnation and unrest for wrongful quarantine, and at the Arrival the truth of every Girl who is still welcomed.

## Sharing

A host may pay political power (`share_pp`) to fund an investigation for another country (decision "Share Findings", available to allies and to any country with positive opinion): one unrevealed slot of the receiver's own Girl is revealed for free to the receiver. A country hosts one Girl, so sharing is a gift of effort and not of facts. This is the only cooperation surface, and it lets two players (or a player and an AI ally) help each other judge.

## Endings

| Ending | Condition | Result |
| --- | --- | --- |
| The Signal Fades | All aliens quarantined, Contact zero | Signal Euphoria removed, Chaos relief, achievement |
| Stalemate | Phase 3 with Contact held under 100 for `stalemate_days` | Event ends; remaining welcomed aliens remain as flavor spirits, no Arrival |
| The Arrival | Contact reaches 100 | Evolution II |
| Collective ends | Collective capital occupied or capitulation | Cells dissolve, aliens "go home", Fear of Tomorrow removed |

## Evolutions

| Evolution | Entry | Effect |
| --- | --- | --- |
| I The Signal Grows | Chaos at or above `evo1_chaos_floor` while phase 2 is open | `extra_girls` more Girls appear (all hosts selected by the same rules), Signal range widens, the alien share is re-drawn for new Girls only |
| II The Arrival | Contact 100 | Collective founded, super-event, cells awaken |

Evolution toggles in Event Details work independently; disabling II means Contact caps at 99 and phase 3 persists.
