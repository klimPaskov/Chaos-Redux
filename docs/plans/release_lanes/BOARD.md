# Release board

One row per event chat, written by the lead before the chat starts: no row, no chat. Before merging an event the lead compares its changed files with the brief's `Stays as it is` line. States: `ready`, `running`, `waiting`, `report in`, `merged`, `loaded clean`.

| Event ids | Chat | Branch | State | Next | Waits on |
|---|---|---|---|---|---|
| 059 (pilot) | not started | `cr-batch-2026-12-23-pilot` | ready | lead creates the branch, starts the chat | the main coordinator's word; gate items P3, P4, P8, P10; guard trial |
| 077 (pilot) | not started | `cr-batch-2026-12-23-pilot` | ready | design picture of the chamber window first, before any interface code | the same, and runs at the same time as 059 |
