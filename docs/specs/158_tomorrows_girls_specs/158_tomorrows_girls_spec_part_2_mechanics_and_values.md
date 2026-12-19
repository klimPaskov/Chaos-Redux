# Event 158 Tomorrow's Girls, part 2: mechanics and values

Constants live in `common/script_constants/tomorrows_girls_constants.txt` as `constant:tomorrows_girls.<key>`; fields that reject constants take a variable assigned from them first. Values are proposals.

## Persistent values

| Value | Scope | Range | Meaning |
| --- | --- | --- | --- |
| Contact | Global | 0 to 100 | Hidden growth of welcomed aliens. Shown to players only as a vague bar label (Faint, Steady, Loud, Overhead), never as a number, so the player cannot back-calculate the count of aliens. |
| Dossier state per Girl | Global array entry | Unknown, Welcomed, Quarantined, Window closed | Verdict record. |

There is no other persistent meter.

## The tells model

Hidden truth per Girl: alien (A) or human (H). Four independent tell slots. P(present | A) = `tell_present_alien` (0.70), P(present | H) = `tell_present_human` (0.25).

Likelihood ratio of a present tell is 0.70/0.25 = 2.8; of an absent tell is 0.30/0.75 = 0.4. The prior alien share is `alien_count` over `girl_count` (0.5 at 4 of 8; 3 of 8 at the low end, 5 of 8 at the high end). The window shows no probability; it shows tells only.

## Verdict effects

| Truth | Welcome | Quarantine | No verdict |
| --- | --- | --- | --- |
| Alien | Contact grows `contact_per_alien_month` each month; host receives Open Arms (`open_arms_stability`) | Alien removed (leaves quietly), Contact falls by `contact_drop_on_removal`, Chaos change `chaos_per_removal` | Same as Welcome, no spirit |
| Human | `human_welcome_stability` bonus and Open Arms | Wrongful Quarantine: stability `wrongful_stability`, Condemnation exposure `wrongful_condemnation`, Chaos `chaos_per_wrongful`, a Witch Hunt spirit when the host has `witch_hunt_threshold` or more wrongful holdings (only possible with the Evolution I extra Girls) | No effect |

A host's quarantine of a human is a political act with consequences, not a mortality system; no deaths are recorded and the camp system is not engaged (question 3 of the README).

## Signal Euphoria

While the Signal plays, every hearing country has the national spirit "Signal Euphoria": stability `signal_stability_bonus`, war support `signal_war_support_bonus`. It is removed worldwide when the Signal Fades, when Contact reaches 100 (the Arrival removes it at once) and when the event ends otherwise. It is a flavor lure: the cost of removing the song is felt before the invasion is felt.

## Contact growth

Monthly: Contact += `contact_per_alien_month` times the number of welcomed or unjudged aliens, clamped to 100. Contact never falls except through removals and through the player decision "Jam the Broadcast", which does not affect Contact but reduces Signal reach (halves Euphoria, no other effect). When Contact reaches 100 the Arrival fires once.

## The Arrival

On the Arrival, for every Girl whose truth is alien and whose state is Welcomed or Window closed, an awakened cell forms in the Girl's city state:
1. Create the Tomorrow Collective tag (own country tag file `common/country_tags/158_tomorrows_girls_countries.txt`) if not yet created, with the first awakened cell's state as capital.
2. Transfer the state to the Collective; spawn `cell_infantry` infantry battalions and `cell_armor` armour battalions per cell, using existing sub-units and division spawn effects, not drawn from host manpower (the aliens bring their own, like Event 42's equipment).
3. Declare war between the Collective and each host whose state flipped. Hosts with an alien Girl that was quarantined are untouched.
4. Collective leader: a fictional named character "The Voice" (leader portrait).
5. Spawn `arrival_levy_per_month` additional battalions per cell per month for `arrival_levy_months` months.
6. Chaos gain `chaos_arrival`, super-event fires.

Hosts with no alien Girl (human Girls) and quarantined aliens see only the broadcasts and the war from a distance. The Collective AI targets its hosts first, then neighbors of its states.

A state flips at most once; if a host's Girl state is already occupied by an enemy, the cell forms on the controller's side by flipping control instead of ownership.

## Collective end

Capital occupied for `collective_end_hold_days`, or capitulation: cells dissolve, states return to their pre-Arrival owners through the liberation release coordinator, and the event ends with a Chaos relief.

## Constants table

| Key | Proposed |
| --- | --- |
| girl_count | 8 |
| alien_min / alien_max | 3 / 5 |
| tell_present_alien | 0.70 |
| tell_present_human | 0.25 |
| tell_slots | 4 |
| investigation_cooldown_days | 7 |
| investigation_pp | 15 |
| investigation_extra_cost | by kind: Records 10 PP, Rest 1 intel-share action worth 15 PP, Pitch 25 PP, Trace 40 PP |
| window_days | 120 |
| revoke_pp | 50 |
| revoke_stability | -0.02 |
| release_pp | 40 |
| share_pp | 30 |
| contact_per_alien_month | 4 |
| contact_drop_on_removal | 25 |
| signal_stability_bonus | 0.03 |
| signal_war_support_bonus | 0.02 |
| open_arms_stability | 0.02 |
| human_welcome_stability | 0.01 |
| wrongful_stability | -0.05 |
| wrongful_condemnation | 1 unit of the Condemnation exposure scale |
| wrongful_memory_days | 365 |
| witch_hunt_threshold | 2 |
| stalemate_days | 540 |
| evo1_chaos_floor | 400 |
| extra_girls | 4 |
| cell_infantry | 6 |
| cell_armor | 2 |
| arrival_levy_per_month | 1 |
| arrival_levy_months | 24 |
| collective_end_hold_days | 30 |
| chaos_arrival | +20 |
| chaos_per_removal | -1 |
| chaos_per_wrongful | +2 |
| chaos_signal_fades | -10 |
| phase1_days | 30 |
