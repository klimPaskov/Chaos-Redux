# Event chat brief

Fill the six blanks, change nothing else, and give the filled text to a fresh chat. The lead adds the chat's row to [BOARD.md](BOARD.md) before it starts: no row, no chat.

| Blank | Value |
|---|---|
| Event ids | `{EVENT_IDS}` |
| Spec packages | `{SPEC_PACKAGES}` |
| Shared contract | {SHARED_CONTRACT} |
| Work folder | `{WORK_FOLDER}` |
| Model and effort | {MODEL_AND_EFFORT} |
| Stays as it is | {STAYS} |

## Your task

You implement the events above from their spec packages at full spec depth, replacing the legacy stubs.
The maintainer decided (D-392) that every specified event ships: no release cuts, no placeholders, no simplification without his approval.

## Start

1. Read `CLAUDE.md` in the repository root and follow it. It wins over this brief where it is stricter, except for file ownership.
2. Read `{WORK_FOLDER}HANDOVER.md`. If it has entries, continue from them. If it does not exist, copy [HANDOVER_TEMPLATE.md](HANDOVER_TEMPLATE.md) there now.
3. Before your first edit, claim your event ids, from the mod folder: `sh ~/.claude/workhooks/current/own claim <ids>`, for example `own claim 054 060`. A refusal from the guard is not worked around: report the exact line to the lead.
   The guard does not check files that a script writes, so the rule is yours to keep: no script writes outside your own files.
4. Open the skills before the work: `chaos-redux-events`, then the system skills your specs name, `chaos-redux-event-assets` and `hoi4-imagegen` for pictures, `chaos-redux-super-events` if a spec has a super-event.
5. In each spec package read the entry file first, then every part and the acceptance or validation file. Tool versions named inside a spec are old; the ones below apply.
6. Open questions for your events are in `docs/plans/release_open_decisions_2026-12-22.md`. Follow its default where the maintainer has not answered, and say so in your report.

## Tools (22 December 2026)

HOI4 Agent Tools 4.23.1, hoi4-imagegen 1.0.1, HOI4 Live Tools 1.5.0, kit release package-2026-12-19. Run repository checks with `py -3.13 -B .tools/check.py`. A personal user-scope `hoi4_agent_tools` entry may name an older runtime: the project's `.mcp.json` entry must win.

## Your files and the shared files

The line `Stays as it is` in the table above names finished work that does not change, even in a file you own. Finished art, text or windows are changed only where the spec or the maintainer asks.

You work in one shared checkout on the branch named on your board row. Never switch branches, stash, reset, clean, rebase or force push.

You own the new files and folders that carry one of your event ids in their name (`events/<id>_*`, `common/*/<id>_*`, `localisation/english/<id>_*`, `interface/<id>_*`, `gfx/` files and folders, `sound/`), the legacy stub files of your events, and your events' folders under `docs/specs/`, `docs/plans/` and `docs/events/`. New files carry the id. Localisation is UTF-8 with BOM.

Every other existing file is shared and only the lead edits it: all `chaosx`, `chaos` and `zz` named files (on_actions, scripted effects, triggers and localisation, constants, tokens, achievements, decision categories, interface), `common/script_enums.txt`, `common/scripted_effects/chaosx_dynamic_effects.md`, `docs/spreadsheets/`, `descriptor.mod`, `.tools/` and the agent setup files. For each shared file your events need, write the exact block as `hot/<file name>.txt` in your work folder, with the line it goes after and why. The lead merges the blocks at 11:00, 14:00, 17:00 and 20:00 and tells you. Hand in the catalog row text (name, details, evolutions, type, Chaos level, cluster, status `Needs Testing`) as `hot/catalog_row.md`, worded exactly as your localisation.

Commit your own files only: `git add <new files>`, then `git commit --only -m "<message>" -- <paths>`. If `.git/index.lock` exists, wait 20 seconds and retry, never delete it. No `git add -A`, no `commit -a`, no push. No Co-Authored-By or other attribution line: the maintainer is the sole author.

## Machine rules

- Work in the day. No night runs.
- Models: Opus 5.6 where judgment is needed, Sonnet 5.6 for the rest, never Fable. Pass `model` on every subagent, `chaosx_*` ones included, never above high effort, each with a complete self-contained prompt.
- Linux (WSL) game tests are allowed by day: hands-off, load and log only, under a heavy slot whose text contains `playtest` and under the shared WSL game lock. Never start the game on Windows and never play it.
- Start no heavy step with less than 8 GB of free RAM or less than 10 GB free on C:.
- Heavy jobs take a slot and release it after; the command and who goes first are in `.tmp/cr_release/MACHINE.md`. C: has little free space: no repository copies, no worktrees, delete large temporary files when a step is done.
- Call HOI4 Agent Tools on your own paths, keys or ids only. Whole-mod checks (`mod_health`, mod index overview, compat, package checks) are the lead's.
- Pictures come from hoi4-imagegen, one asset at a time: plan, generate with `approve` and an `idempotency_key`, process, validate, review, install. Reuse existing assets that fit. Required pictures first.
- One paid image job at a time across all chats: `bash .tmp/cr_release/art_queue/art-slot.sh take "<event id> <asset>"` before the call, `release` with the same text right after. A wait (`wait_until`) is not a sign-out. On a real sign-in problem stop all image work and tell the lead; never sign in.
- Portraits of real people go to the maintainer's RunPod route: list each under `Portraits for RunPod` in your report and wire the source placeholder. Agents never operate RunPod.
- Images share one limited sign-in: list every picture you need under `Pictures needed` in your report and draw none until the assets lead (session `local_87bd5843-bd6b-42d6-b517-dfbdfd4688a0`) has given you a share. Never sign in.

## Handover, from your first hour

Keep `{WORK_FOLDER}HANDOVER.md` true: what is done, what is next, what is uncommitted. Update it after every step that changes files and before you wait for anything. A fresh chat must be able to continue from it without asking anybody.

## Done means

1. Every requirement of the spec parts and the acceptance or validation matrix is implemented, wired (events, decisions, ideas, AI weights, on_actions, logs, details, evolutions, super-event, achievements, CXT setup where the spec or `CLAUDE.md` 4.11 requires it), localised and given art. A spec item that is `unresolved` is listed with its question, not invented.
2. `check.py quick --paths <every path you changed>` reports no error, and `hoi4.script_validate` (one `path` per call) reports no error on every changed script file.
3. One HOI4 Agent Tools render of each event, decision category and window your events open, saved in your work folder and opened by you after the last change to it.
4. A fresh-context review of every picture, icon and window by a subagent that saw neither the prompt nor your reasoning. Fix what it finds and review once more. Judge every window beside a base-game or already accepted window of the same kind at the same size, list every way yours is worse, and work that list off. For a new window make a design picture first with hoi4-imagegen and build to it. Text fits at every length it can take, and every button does something.
5. Every weighted AI or probability change audited by `chaosx_ai_probability_auditor` with before and after numbers.
6. `REPORT.md` in your work folder: files, commits, renders, reviews, checks with results, `Fire test ids` (event and scenario ids), `Simplifications, omissions, and blockers` ("none" only if true) and `For the kit` (what slowed or misled you, public-clean lines). Then tell the lead.
7. As the last step, after your commit and report, release your claim: `sh ~/.claude/workhooks/current/own release`.
