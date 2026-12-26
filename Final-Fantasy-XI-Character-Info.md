# Final Fantasy XI Character Info

FFXI Character Info is a local-only gatherer and browser viewer for Final Fantasy XI character data.

- **CharacterInfo (Windower 4 addon, v0.6.0):** reads live character data in game, writes JSON and optional chat/battle log files to a local spool folder, and pushes snapshots and log batches to the local site server on `127.0.0.1`.
- **Site (v1.5.0):** stores each character in its own SQLite database (`<Name>-data/<Name>.db`) and serves a local-only web UI for stats, Trust Ascension, inventories, crafting recipes, trusts, missions, travel routing, battle stats and notes. Battle Stats (since 1.5.0) is database-first: optional From / To date filters replace the log-file picker, and the manual Upload and Import buttons are gone.

See [[Home]] for the full guide index.
