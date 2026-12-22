# Event 119: face pool plan

**Proposed, not decided.** No face has been collected or generated, and none is until the maintainer answers decision 16 of [release_open_decisions_2026-12-22.md](../release_open_decisions_2026-12-22.md).

## What the spec requires

[Part 11](../../specs/119_mistresses_specs/119_mistresses_spec_part_11_assets_audio.md) requires at least 1,000 distinct adults shipped (planned 1,250), at least 80% of them real sourced photographs and at most 20% generated.
It also says that an all-generated set does not satisfy the requirement, so the plan below replaces a stated requirement and needs the maintainer's explicit yes.

## Proposed generated pool

- Count: 1,000 shipped faces from about 1,300 generated, assuming that roughly one in four is rejected. A first batch of 50 measures the real rejection rate and time.
- Generator: `hoi4-imagegen`, portrait family, signed in through the ChatGPT login, delivered at 156 by 210.
- Each brief is written from a fictional record: an adult of a stated age from 25 to 70, period clothing, hair, expression, framing and print quality varied by a fixed table, with no person named and no "looks like".

## Checks before a face is accepted

- Adult: the brief states an age of 25 or more, and a reviewer who did not write the brief rejects any face that could be read as under 25.
- Fictional: the lineage record holds the prompt and the output hash, and no photograph of a person is ever given as a reference image.
- Like no real person: no names or likeness words in any brief; the reviewer rejects a face they can put a name to. This lowers the risk and cannot prove that no living person resembles a face; a reverse image search of every face is not planned, because it would send the set to an outside service.
- Distinct: a perceptual hash finds near duplicates, followed by a contact-sheet review in groups of 50.
- Game fit: no guilt cue differs between the groups, as Part 11 requires.

## Time on this machine

These are estimates and nothing here has been measured.
The images are made by a remote service, so the PC's memory and graphics card hardly matter; the limit is the account's rate limit, and the tool has so far learned to run 3 at a time.
At 1 to 2 minutes per image and 3 at a time, 1,300 images take about 7 to 14 hours of generation, plus about 4 to 6 hours of review.
Plan two days, and more if the account's quota stops the run.
