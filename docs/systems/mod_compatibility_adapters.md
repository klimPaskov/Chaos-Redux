# Mod compatibility adapters

## What it does

Generic Chaos Redux content asks the running game about ideologies through a few adapter triggers and effects, instead of naming the vanilla ideologies (`fascism`, `communism`, `democratic`, `neutrality`) directly. On the base game nothing changes. A compatibility patch for a mod with other ideologies replaces two files and the content follows.

## How it works

1. `common/scripted_triggers/compat_ideology_triggers.txt` defines `is_fascist_government`, `is_communist_government`, `is_democratic_government` and `is_non_aligned_government`. Each holds one `has_government` check of the vanilla ideology.
2. `common/scripted_effects/compat_ideology_effects.txt` defines `start_fascist_civil_war` (a fascist civil war of size 0.4) and `clear_communist_party_popularity`. HOI4 scripted effects take no arguments, so each fixes its values.
3. A patch loaded after Chaos Redux ships files at the same two paths. The last-loaded file of a path is the only one the game reads, so the patch's versions replace these whole, and every caller now checks or sets the other mod's ideologies. For Kaiserreich, for example, `is_fascist_government` could become `has_government = national_populist`.
4. The triggers stay defined in Chaos Redux even when a patch exists. A scripted trigger that no loaded file defines is dropped when the game loads, and the `limit` that held it then counts as true (HOI4 1.20.1 probe, 2026-12-04). A missing adapter would therefore run every guarded branch.

## Interaction with existing systems

First users: 053 Mysterious Man and 072 Ireland Reclaims the North (`start_fascist_civil_war`), 091 The Great Revolution (`is_communist_government`, `clear_communist_party_popularity`). Behaviour on the base game is unchanged.

## Why

Loaded beside Kaiserreich, Chaos Redux checks vanilla ideologies about 1,500 times. Kaiserreich defines none of them, so each check fails to load and is false, and `set_politics` or `start_civil_war` on them does nothing. Routing the checks through adapters lets one patch fix them all.

## Future plans

- Move the remaining vanilla ideology names in generic content behind these adapters, event by event, adding a trigger or effect where a new case needs one.
- A Kaiserreich patch with the ideology mapping, once the load-order conflicts in the shared files are solved (`common/ideologies/00_ideologies.txt` and the shared `interface/` and `history/countries/` files).
- State IDs: the universal state registry already holds them centrally. A patch for a mod with another map would replace the registry the same way.

## Test plan

- **State**: a new game on the base game with Chaos Redux alone.
- **Console commands**: `event chaosx.nr91.1` as any country, then `event chaosx.nr72.2` and pick option b.
- **Look at**: the event windows, the politics view and `error.log`.
- **Expected result**: the same as before this change: communist countries get the communist branch of 91, option b of 72 starts a fascist civil war, and `error.log` names neither adapter file.

## Icons

None.
