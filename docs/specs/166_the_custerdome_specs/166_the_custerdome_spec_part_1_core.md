# Event 166 The Custerdome, part 1: core flow and targeting

All design is `unresolved`. Constants named here are in part 2, in `common/script_constants/custerdome_constants.txt`.

## The Calm Year streak

The path opens only if the world is calm through 1944.

- Sampling: once a month, at the existing Chaos Meter monthly update (the same place that applies the monthly natural decline), a single scripted effect `custerdome_sample_chaos` runs. It does not add an all-country `on_monthly` iteration (CLAUDE.md section 1 rule 8). The implementer locates that update with `hoi4.source_lookup` and calls the new effect from the global scope there.
- Window: the twelve samples taken from 1 January 1944 to 31 December 1944.
- Rule: each sample is calm when `chaos_meter_value` is below `calm_ceiling` (the Calm World tier maximum, 200, read from the existing tier range constant). A sample at or above the ceiling is a breach. The streak survives up to `allowed_breaches` (0) breaches; the first breach beyond that sets `custerdome_year_broken` and the path is closed for the campaign.
- After a complete year: the global flag `custerdome_open` is set with the date.
- If the campaign starts after 1944 or the Chaos Meter is disabled, the path is unavailable.
- Samples are recorded in a short log (month, value, calm or breach) shown in Event Details so the player can see the year is live.

## Fire rule

On the first monthly sample on or after 1 January 1945 with `custerdome_open`, the event fires once as a Major: it is an earned milestone, not a lottery. It counts as a fired Major and resets major buildup (question 2). If the event is disabled in settings at that moment the path stays open and fires when it is enabled again, and the streak is not re-evaluated.

## The site

Site candidates in order: Montana (state 388), South Dakota (390), Wyoming (381), Idaho (387). The first whose owner exists, is not at war and is not occupied is chosen; if none qualifies the event cannot fire and retries each month for `site_retry_months` before giving up. The owner of the site is the host. The state is released as the Custerdome country: independent, a free city with a charter, cores on the site state only.

The host receives the first event, "The Charter": accept (released with a compensation of `host_compensation_pp` and the permanent spirit Charter Host, with a larger dividend share) or decline (the next candidate site is tried; if all decline the Dome rises as a puppet-less independent city on the first candidate regardless, the host losing nothing but gaining nothing). The player never loses a state without a choice. Human hosts choose; AI hosts accept by weight (part 3).

## Phases

| Phase | Entry | Exit | What happens |
| --- | --- | --- | --- |
| 1 Charter | Event fires | Host answers | The site is released, the Custerdome tag exists, the Treasury starts. |
| 2 Accord | Charter done | Ending reached | Every country is notified and may join. |
| 3 Evolutions | Timers and Chaos | | Gate Receipts then The Open Dome. |

## Endings

| Ending | Condition | Result |
| --- | --- | --- |
| Retire to the Dome | A country meets the retirement test (part 2) and runs the decision | That country's campaign ends in victory; other countries continue |
| Pax Custeriana | At least `pax_member_share` of the major powers are Accord members, no war among majors for `pax_peace_days`, Chaos below the ceiling | The world campaign ends in a positive ending; presentation and achievements |
| The Dome Closes | Chaos at or above `collapse_ceiling` for `collapse_months` consecutive samples | Accord dissolved, Treasury paid out, spirits removed, the free city remains |

Pax Custeriana is checked at each monthly sample after the Dome opens, and the world-end catalog and toggles (question 3) govern whether it can end the campaign. Automatic events stop worldwide once Pax Custeriana begins, as for any world end.

## Evolutions

| Evolution | Entry | Effect |
| --- | --- | --- |
| I Gate Receipts | `evo1_months` after the Dome opens with Chaos below the ceiling | Open Market: members gain trade and consumer goods benefits; Treasury inflow rises |
| II The Open Dome | `evo2_months` after the Dome opens, Chaos below `evo2_ceiling`, at least `evo2_members` members | Settler Charter: members can send civilians from devastated states to the Dome through the civilian transfer primitive |

Evolution toggles in Event Details act independently.
