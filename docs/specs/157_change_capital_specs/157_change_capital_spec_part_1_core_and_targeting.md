# Event 157 Change capital, part 1: core flow and targeting

This part defines the firing transaction, which countries and states take part and how each new capital is drawn.
Part 2 owns the consequences and every constant.

## Premise

- E157-S018 [locked] Every country moves its capital to a random state. Basis: catalog row 157.
- E157-S019 [derived] The move happens on a single morning in every country. No country is given a reason and no country can refuse the principle. The event gives each country a choice only in how it carries the move out.
- E157-S020 [derived] Event 157 becomes the owner of the shared capital relocation transaction. Event 046 The Great Shuffle plans a conditional capital relocation family in its evolution V and Event 028 Asteroid Incoming relocates a capital before an impact. Both call the relocation effect defined here once it exists and keep their own state selection.
- E157-S021 [derived] No other event may call the native capital change directly for a country while a relocation transaction is open for it.

## Firing transaction

- E157-S022 [derived] The firing freezes the roster at once. A country is on the roster when it exists and owns at least one state.
- E157-S023 [derived] A country is deferred and not skipped when it is a host or participant of an open Liberation Release Coordinator plan, when an Event 028 impact transaction is open for it, or when another relocation transaction is open for it. A deferred country is retried by its own delayed event at `capital_move.retry_days` days and at most `capital_move.retry_max` times.
- E157-S024 [derived] The roster loop runs once inside the firing effect. No periodic all-country action is used before or after the firing.
- E157-S025 [derived] Each roster country is planned before any capital changes. A plan holds the old capital, the drawn state, the tier of the draw, the Seat Fit of the draw and a plan flag. The commit happens only after every plan is stored, so a failure in planning leaves every capital unchanged.
- E157-S026 [derived] The commit changes each capital through the shared relocation effect and then schedules that country's strain events.
- E157-S027 [derived] A human-controlled country receives a decision event after planning with the drawn state, the Seat Fit band and three answers, described below. The commit for that country waits for the answer for `capital_move.answer_days` days and then applies the default answer.
- E157-S028 [derived] AI countries receive their answer from the weights in part 4 at the same moment.
- E157-S029 [derived] Every human receives the same transaction in the same firing. The firing commits when the last human has answered or when the window closes.

## State pool and tiers

- E157-S030 [derived] A state is valid for a draw when it is owned and controlled by the country, is not the current capital, is not the previous capital of the country within `capital_move.previous_generation` firings, is not an uninhabitable, impassable or wasteland state, carries no crater, and is not reserved by a coordinator plan or any state flag that marks a capital as locked.
- E157-S031 [derived] Tier 1 is every valid state that is a core of the country.
- E157-S032 [derived] Tier 2 is every valid state that is not a core of the country.
- E157-S033 [derived] Tier 3 applies only when tiers 1 and 2 are empty and is every owned state controlled by an enemy. A country with a Tier 3 draw has no safe seat, so its capital stays where it is and the country receives the Seat Denied spirit for `capital_move.denied_days` days.
- E157-S034 [derived] The draw is uniform inside the first non-empty tier. The event never weights the draw by quality, safety or population, so the result is as random as the catalog states.
- E157-S035 [derived] The drawn state is stored and never re-evaluated. Later ownership changes do not redraw it. A drawn state that becomes invalid before the commit is replaced by one new uniform draw from the same tier and the replacement is recorded.
- E157-S036 [derived] A country with fewer than two valid states in Tiers 1 and 2 keeps its capital, and no spirit is applied. Its plan flag is cleared.
- E157-S037 [derived] A reroll, where a country buys one, is a second uniform draw from the same tier minus the first draw. The country always keeps the result of the second draw.

## Special countries

- E157-S038 [derived] Subjects draw their own capital like any other country. Their overlord's capital is independent of theirs.
- E157-S039 [derived] A government in exile has no owned state and is skipped. When the exile is reinstated its capital is whatever the reinstatement sets, and the event does not redraw it.
- E157-S040 [derived] A country created by Event 005 or Event 006 after the firing is not drawn retroactively. A country created inside the same firing window is drawn only after its package setup completes.
- E157-S041 [derived] A country that forms a new tag during the transaction is not on the roster. The formable decisions are reviewed under the capital consumers audit in part 5.

## Repeats

- E157-S042 [derived] The event is repeatable. Each firing is a fresh transaction. The previous capital is excluded for `capital_move.previous_generation` firings so one country is never returned to its former seat by chance.
- E157-S043 [derived] A global generation counter increments at each commit. Strain, ministry and wandering records carry the generation that made them so a late event from an older generation is discarded.
