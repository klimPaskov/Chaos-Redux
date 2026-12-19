# Event 102: Serial killer

The design lives in `102_serial_killer_spec_part_1_core.md`, `102_serial_killer_spec_part_2_casebook.md`, `102_serial_killer_spec_part_3_evolutions_and_connections.md` and `102_serial_killer_spec_part_4_investigation_ai_and_aftermath.md`, read in that order.
The coding, asset, achievement and goal prompts sit beside them as `102_serial_killer_coding_prompt.md`, `102_serial_killer_asset_prompt.md`, `102_serial_killer_achievement_prompt.md` and `102_serial_killer_goal_prompt.md`.

## Tooling as of 19 December 2026

- Pictures and icons are produced by the hoi4-imagegen MCP (hoi4.image_* tools) for these families: event picture (report scenes R01 onward), news picture (N01 and N02), decision icon (D01 plus the category binding C01), idea icon (I01) and achievement icon; the current design needs no standalone portrait, and any later portrait goes through the portrait route.
- The spec has no scripted GUI, so the casebook events and the temporary re-entry decision are checked with HOI4 Agent Tools event renders and hoi4.script_validate.
- Scenario and mechanic tests replace manual playtests for the experience-level completion tests in 102_serial_killer_spec_part_4_investigation_ai_and_aftermath.md and the three evolutions in Part 3.
- The spec needs no 3D pipeline work because it adds no units or models.
