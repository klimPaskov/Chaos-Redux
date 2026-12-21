# Shaman implementation handoff

This file separates repository integration and engineering contracts from the idea-first specification.
It is a planning artifact.
All newly proposed helper names, paths and event descendants below require collision checks before creation.
The source-backed observations are pinned to `41bc4e5045a7b5c131be69dda2f08079d478634c` in `hoops-mccann-dev/Chaos-Redux`.

## Import disposition and future authorization

The user approved identity adoption and catalog migration on 2026-10-24; the parent owns that mutation in this turn. This documentation task does not change the workbook, runtime IDs, shared registries, or gameplay. Treat the detailed design as unresolved until the parent confirms its acceptance basis. Any world-wide candidate scan or recurring all-country iteration must be reviewed against AGENTS.md before implementation; this import request does not authorize that scope.

## Identity and catalog migration

The imported package records an earlier request for Event 118 with original catalog 129. Use that package identity for planning; the user approved catalog migration on 2026-10-24, and the parent owns its execution. The parent-provided pre-migration snapshot lists Shaman at 129 and Plague of locust at 118; both were Unavailable, and no roots for the imported identities were reported. The parent owns recording the user-approved migration result. This curator did not independently inspect the workbook or runtime registry.
The inspected `initialize_event_categories` range registers neither 118 nor 129.
The full fetched event-directory listing has no corresponding named event file.
A targeted `nr118` search returned prior source audits reporting no root, rather than a live root definition.
This is strong bounded evidence, not a substitute for a final checkout-wide definition scan.

Before implementation, search actual top-level `namespace` and `id` definitions, dispatch branches, constants, shared reservations and current packages.
Reserve the proposed root and original-ID hold in `docs/specs/shared_identifier_registry.md` and its machine-readable companion.
A numeric match with a super-event presentation or scenario is not an event-namespace collision.

The catalog update needs an explicit migration record: requested identity 118, source identity 129, preserved displaced Plague of locust concept, and retained original-ID hold.
Do not delete the locust concept, leave two live Shaman rows, reuse 129 for another event, or renumber an implemented incumbent.
If a new runtime collision appears, stop that integration boundary and return a concrete conflict report while completing unaffected work.

Only `docs/spreadsheets/chaos_redux_events_catalog.xlsx` is editable catalog authority.
The parent-provided pre-migration snapshot listed 118 = Plague of locust and 129 = Shaman, both Unavailable, and reported no roots for the imported identities; this curator did not independently inspect the workbook or runtime registry.
Preserve its real workbook structures, headers, stable rows, validation and unrelated contents.
CSV files are generated outputs.
The existing status contract uses Unavailable when no root exists, To Be Reworked for an unapproved root above 20, and Playable only with explicit approval.
After the parent records the migration, report the catalog status shown by the workbook. The proposed To Be Reworked classification is available only when a corresponding root exists; without one, status remains Unavailable.
After an accepted workbook update, run `.tools/export_event_catalog_csv.py` and verify all intended exports.
Do not mark implementation complete from a specification import.

## Proposed owned files

| Surface | Proposed location and scope |
| --- | --- |
| Root and reports | `events/118_shaman.txt`, namespace `chaosx.nr118` |
| Orchestration, quotes, receipts and cleanup | `common/scripted_effects/118_shaman_effects.txt` and matching `.md` |
| Read-only eligibility and exact context checks | `common/scripted_triggers/118_shaman_triggers.txt` |
| Constants with explicit units | `common/script_constants/118_shaman_constants.txt` |
| AI and median timing functions | `common/mtth/118_shaman_mtth.txt` |
| Ordinary actions and missions | `common/decisions/118_shaman_decisions.txt` and category owner file |
| Finite state effects | `common/dynamic_modifiers/118_shaman_state_modifiers.txt` |
| Production commitments | Existing native mission term or a narrowly owned timed idea file |
| Exact state and host hooks | `common/on_actions/118_shaman_on_actions.txt`, only affected registered actors and states |
| Cultural map manifest | `docs/events/118_shaman/regions.md` and the reviewed machine-readable state map |
| English and dynamic text | `localisation/english/118_shaman_l_english.yml` and owner scripted localisation |
| Sprite bindings | `interface/118_shaman.gfx` |
| System documentation | `docs/events/118_shaman/overview.md` and owner adapter documentation |
| Acceptance evidence | `docs/plans/118_shaman_plans/` |

A compact proposed descendant map is `.1` validated entry, `.2` audience, `.10` rite selection and confirmation, `.20` rite resolution, `.30` aftercare resolution, `.100` evolution activation, `.110` vision issue, `.111` response confirmation, `.120` source adjudication, and `.190` closure.
Split further only where native event structure requires it.
These are implementation working identifiers, not a requirement to put every button in a separate event.

## Existing integration surfaces

Register the root atomically with its eligibility, pre-fire context, dispatch and log mapping.
Use `initialize_event_categories` and the existing fire-once array, the shared event-weight and enabled gates, `get_event_type`, event names and unavailable reasons, pre-fire host selection, and `events_log_set_default_actor_for_current_event`.
Check current total-event bounds before adding an index beyond the implemented range.

Add the one True Sight preview row and its actual activation row to the existing evolution and Event Details framework.
Honor the shared `is_current_evolution_enabled` context.
Set the event ID, stage, tier and actor immediately before the shared evolution record call.
Activation itself changes Chaos by zero.
Do not alter unrelated Event Details or settings layout.

Register event-owned Chaos reasons through the current shared history owner after checking numeric occupancy.
Register four achievements using the actual achievement system and required icon states.
Every entry has one actual qualifying record and one durable awarded flag.

## Durable record and invariants

One encounter record owns original host ID and incarnation, home state, regional profile, generation, authority epoch, current phase, Local Cooperation, backing context, hidden capability, rite entitlement and issued-vision count.
One active action owns action generation, target set, mode, pace, quote version, transport mode, exact stock debits, dispatched and held balances, industrial-burden identity, actual work days, original due dates, cached outcome and terminal disposition.

An active vision additionally owns source family, exact source tuple, component hypothesis, meaningful threshold, issue date, window, source revision, inquiry receipt, the limited/full quote pair, upgrade state, owner credit and final adjudication.
Event targets can carry synchronous scope.
They are not the sole identity for delayed work.

All callers initialize consumed temporary outputs before calling helpers.
Use private nested-loop variables.
Retain original actor and state identity until scoped removal succeeds or is explicitly recorded unresolved.
Never clear the pointers first and lose the ability to retire the old modifier.

The invariants are one campaign opening, one rite commitment, one active vision, at most three issued visions, one source credit per physical job, no hidden reroll, no double payment or refund, no transferred bargain, and no extension of absolute expiry through a callback.
The bounded daily military presence check exists only while its exact paid objective is active.

## Shaman-owned helper map

All names in this table are proposed.

| Helper | Scope and inputs | Outputs and mutation boundary |
| --- | --- | --- |
| `shaman_prepare_event_context` | Shared dispatcher with eligible major pool and reviewed regional manifest | Select one host/profile/home before log, persist validated context or return no candidate without consuming event |
| `shaman_validate_context` | Original actor or exact state plus encounter/action generation | Pure live validity and one reason, no selection, payment, RNG or refresh |
| `shaman_quote_action` | Actor, target set, mode, pace and live shared prices | Immutable ordinary and modified quote, transport substitution, duration and owner capability checks |
| `shaman_commit_action` | Frozen intent and current affordability | Measure debit, dispatch and hold shares, begin industrial burden, consume entitlement once, publish receipt |
| `shaman_resolve_rite` | Paid current receipt and cached draw | Call the exact owner branch, record delivered classification and contribution, close work once |
| `shaman_issue_vision` | Valid evolved idle contact and bounded candidates | One cached hypothesis and source record, no source creation or RNG consumption in the disaster owner |
| `shaman_upgrade_response` | Limited receipt plus immutable full quote | Atomic delta debit and pending upgrade, actual credited work, full credit enabled only at completion |
| `shaman_adjudicate_vision` | Exact source receipt and response record | Separate source occurrence, modelled reduction, actual consequence, useful/partial/unused/void response |
| `shaman_settle_action` | Original receipt and terminal reason | Refund only actual held balances, remove exact industrial burden, retire unused owner credits idempotently |
| `shaman_reconcile_authority` | Exact affected state or actor hook | Record a hostile military loss first, then disable or remove old bindings and close invalid work |

Do not create a generic helper library without real call sites.
Keep Shaman orchestration in its owner.
Add small shared owner adapters only at their real mutation or observation seams.

## Famine owner contracts

Observed `famine_add_reserves` is state-scoped, uses thousand-person-day reserve units, clamps to capacity and reports actual added stock.
Its current proof inputs do not by themselves establish a cross-system Shaman receipt.
Wrap it in proposed `famine_register_external_harvest_credit` and exact retirement/readback functions owned and documented by famine.

The wrapper accepts source 118, encounter and action generation, original actor, exact state, paid receipt, frozen daily need, positive reserve budget and absolute expiry.
Validate all fields before registration.
Deposit into headroom, decrease credit by actual added output only, and keep the state in the owner's existing sparse work while credit remains.
Separate owner initialization stock from Shaman delivery.
Reject replay, conflicting actor, invalid state, zero need and expired budget.
Return accepted, remaining and consumed amounts, plus stable receipt and terminal reason.

Spoilage needs a separate famine-owned bounded reserve-loss adapter.
It measures actual existing reserves before and after, applies the lesser of seven days of current need and 25 percent of available reserves, and records this source exactly once.
`famine_consume_reserve_for_relief` is not suitable because it grants relief while consuming stock.
Positive pressure APIs do not accept invented negative values.
`famine_mark_relief_access` is not called without a real corridor proof.

Already delivered food remains in the physical ledger after control changes.
Unspent Shaman credit is canceled.
Existing food-security scoring, recovery clocks and mortality remain famine-owned.
No population resurrection or independent duplicate Deaths entry is permitted.

## Event 013 owner contracts

The observed public `call_natural_disaster` gateway schedules a disaster.
It is forbidden as a prediction observer.
The following are explicitly proposed additions to the Event 013 owner.

| Adapter | Inputs | Output and responsibility |
| --- | --- | --- |
| `natural_disaster_observe_external_state_risk` | Exact state, authorized observer, source encounter, bounded horizon | Read-only accepted job tuple, public forecast, current exposure and permitted component classes. No queue change, RNG, initialization or damage |
| `natural_disaster_register_external_preparation` | Exact job, actor, paid receipt, component, finite strength, expiry and pending/ready state | One owner credit, duplicate returns original receipt, conflicting or stale source fails closed |
| `natural_disaster_replace_external_preparation` | Same logical receipt, saved limited and pending full terms | Atomic upgrade at completed work, never simultaneous limited and full credit |
| `natural_disaster_apply_external_recovery_credit` | Exact open incident card, current phase, source receipt and finite work request | Clamp accepted work to meaningful shortfall, retain owner reassessment and named physical-action gates |
| `natural_disaster_read_external_consequence_receipt` | Exact job and credit identity | Pending, executed, prevented, expired or canceled status with modelled pre/post request and actual measured application |
| `natural_disaster_retire_external_preparation` | Exact original source and owner receipt | Idempotently retire unused credit without altering source queue or existing warning |

Use a stable job identity.
A current array index is insufficient.
The reviewed source supports a tuple of sequence, state, job type, reserved due date and path segment, with physical-origin proof where relevant.
If a real ambiguity exists, add a private stable job ID inside Event 013.
Preserve its identity and dates when the source owner transfers queues.

Preparation applies to one component, after existing warning mitigation, with Part 3's 10/25 percent residual reduction and combined-floor rule.
This intentionally differs from the architecture review's exploratory 20/35 percent proposal.
The final Part 3 values govern.
Never write `preparation_score`, replace a native warning choice, grant a mission slot or manipulate aligned queue rows from Shaman.

At execution, record the existing resolved consequence request before Shaman, after Shaman, and the engine's measured applied delta.
A cancelled job is not a successful prediction.
A prevented component needs a concrete owner prevention receipt.
The owner must not run a second damaging command or RNG draw to manufacture a counterfactual.

Active relief uses two work units effective, three exceptional and one inconclusive, bounded by the same incident's current open phase.
Do not set named action flags or close the phase directly.
Existing rescue/stabilization/reconstruction thresholds and relief capacity remain authoritative.

## Disease care contract

The reviewed shared hygiene effects are country policies.
The reviewed Black Plague state action finisher belongs to an existing paid lifecycle.
Neither is a generic local cure.
Required new proposed `black_plague_register_external_care` must be implemented at the actual state-outbreak consequence owner, with corresponding read and retirement contracts.

Inputs are exact state outbreak identity and generation, actor, source action, paid receipt, finite protection percentage and expiry, plus an optional exceptional treatment contribution.
The owner validates normal civilian applicability, active source, original authority and aggregate treatment caps.
Its mortality calculation consumes the modifier on the next applicable owner transactions.
It records modelled request reduction and actual population loss separately.
An adverse multiplier applies only to that same positive owner request.
It cannot start disease or reverse previous losses.

The exceptional contribution is one ordinary owner treatment-step equivalent, subject to the current outbreak's remaining work and its ordinary completion rules.
It does not invent a private treatment scale or silently pay a second native action.
If the implementation cannot find a valid treatment-step seam, complete and document that owner seam before enabling the exceptional disease route.

A same-family recurrence can consume the defined 30-day readiness only through an explicit owner match.
An unrelated plague does not inherit it.
An unavailable adapter is a named incomplete feature and keeps the action disabled.
Full package implementation cannot claim completion while silently omitting the user-requested disease mode.

## Local modifiers and service

The reviewed native candidates are `local_supplies`, `army_speed_factor_for_controller`, `attrition_for_controller`, `max_dig_in`, `state_production_speed_bunker_factor` and `state_repair_speed_industrial_complex_factor`.
Each final numeric interpretation, holder, beneficiary, removal behavior and state-border transition requires installed-version verification.

Use state-held modifiers bound to the original actor, with explicit `attacker_modifier = no`, and initialize all state-owned input values before installation.
The reviewed `add_human_state_dynamic_modifier` binds every existing human country and is unsuitable for this actor-exclusive military benefit.
Do not use permanent country-wide `add_unit_bonus`.

Repair service is timed local acceleration, 60/120 days at +50/+75 percent under the accepted design, not factory-days or proven completed work.
The finite Event 012 repair service is a structural precedent only.
Do not call its private funding or borrow its actor identity.

The preselected maximum-entrenchment fallback is the explicit local bunker-construction window in Part 2.
If even the essential locality of supply, movement or attrition cannot be verified, report the failed requirement and retain the blocker.
Do not silently replace the central regional promise with a nationwide spirit.

Production commitment follows the observed `consumer_goods_factor` route, with current state of the economy reflected in an estimate.
The authoritative value is the factor and duration.
A factory-count eligibility check is not a paid reservation.

## Shared dates, settings and migration

Use the project's shared date helpers for stored absolute due dates.
Do not add raw day counts to an encoded engine date.
On load, validate existing receipts and synchronize native mission timers to the remaining actual work.
A missed callback resolves the same pending work once.
It does not extend the original service or create a new draw.

Disabling the root prevents future openings.
Disabling the evolution prevents new visions and withdraws issued unpaid response offers.
A paid inquiry can finish without opening a new preparation, and an already paid preparation can settle without a new upgrade.
Already accepted paid work resolves or cancels under its explicit source/authority contract and then retires.
Settings never erase spent stock or strand a production burden.

Existing saves with no Shaman state initialize only empty owner records.
Do not reset shared event history, weights, famine reserves or disaster queues.
A save containing a stale experimental Shaman record needs an explicit versioned migration with preserved paid receipts and terminal reporting.
Do not infer entitlement from an unrelated legacy 118 catalog number.

## Evidence and completion boundary

The source-review ledger covers every supplied project source.
Targeted repository inspection is separately documented in `118_shaman_research_and_evidence.md` and its JSON manifest.
It does not claim a complete reading of every repository file.
Installed game documentation, exact state files, actual native modifier behavior, rendered game consumers and live campaigns were not available or run in this planning task.

Those limits are implementation gates, not reasons to omit the full design.
Full feature acceptance requires at least one complete natural-consequence forecast and mitigation path through the real Event 013 owner, and the outbreak-specific civilian disease branch.
Military readiness alone does not complete True Sight.
The coding agent must resolve these requirements against the actual checkout, report any material incompatibility, and satisfy the acceptance matrix before claiming implementation completion.
Planning completeness, source correctness, native rendering and live-game behavior are distinct statuses.
