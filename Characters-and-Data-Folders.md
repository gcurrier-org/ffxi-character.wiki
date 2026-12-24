# Characters and data folders

Since site **1.1.0**, FFXI Character Info follows a strict **Source -> Storage -> Display** architecture:

1. **Source (CharacterInfo 0.5.0):** writes JSON section files and optional chat/battle logs to `<Name>-data\` as a durable local spool, and pushes live snapshots (`POST /api/ingest/snapshot`) and batched log lines (`POST /api/ingest/log-batch`) to `http://127.0.0.1:8765`.
2. **Storage (per-character SQLite):** the server stores each character's data in its own SQLite database at `<Name>-data\<Name>.db`.
3. **Display (DB-only reads):** every page in the browser reads character data strictly from SQLite via `GET /api/characters`, `GET /api/character/<key>/sections`, `GET /api/character/<key>/<section>`, and `GET /api/version/<key>` — zero `/data/*` requests fire during normal browsing.

## Per-character SQLite database (`<Name>-data\<Name>.db`)

Each FFXI character gets its own SQLite file matching its unique name (for example `Scratcht-data\Scratcht.db`). Each database runs with:

- `PRAGMA journal_mode=WAL`
- `PRAGMA foreign_keys=ON`
- `PRAGMA busy_timeout=5000`
- Versioned `schema_version` table (currently `1`)

Tables stored per character:

| Table | Contents |
|---|---|
| `characters` | Character metadata (`key`, `name`, `data_dir`, `updated_at`, `addon_version`). |
| `section_snapshots` | Latest JSON payload and SHA-256 hash for all 19 sections plus 18 `bag:<name>` bags. |
| `section_history` | Append-only history recorded whenever a section's payload SHA-256 changes. |
| `ingested_logs` | Index of imported and live-ingested `.log` files (for idempotent dedup). |
| `log_events` | Every timestamped chat/battle log line (never drops non-battle lines; deduplicated). |
| `fights` | Deterministically rebuildable fight records derived from `log_events`. |
| `fight_participants` | Per-fight player and trust combat totals. |
| `fight_enemies` | Per-fight enemy totals and kill records. |

### Startup auto-migration and fallback import

- **Upgrading from 1.0.0:** If a legacy shared `character_data.db` exists in `dataRoot` and `<Name>-data\<Name>.db` does not yet exist, the server migrates that character's rows transactionally into `<Name>-data\<Name>.db`, verifies row counts, and leaves `character_data.db` untouched as a backup.
- **Spool import:** When `autoImportOnStartup` is `true` (default), the server also idempotently imports any newer `<Name>-data\*.json` spool files and unimported `<Name>-data\logs\*.log` files so data captured while the site was closed is never lost.

## What stays outside SQLite

- **Notes (`<Name>-data\notes\`):** Plain files (`.md`, `.txt`, `.pdf`, images) live on disk outside SQLite and are served via `/api/notes/<key>/...`. The addon creates `notes\` empty; only the site writes inside it.
- **Static reference data (`site\web\ref\`):** Read-only game reference data stays outside character databases: `ref.db` (crafting recipes and items), `merit_points.json` (296 merit definitions), `spells.json`, `trusts.json`, `trust_notes.json`, `weapon_skills.json`, `zones.json`, `travel\`, and `lineups\`.

## What the addon writes to `<Name>-data\`

Under `output_root` (default `../FFXI-Character`, a sibling of `Windower4`), the addon maintains:

- `characters.json` — spool index of characters (updated on writes; can be rebuilt from disk with `//ci reindex`).
- `<Name>-data\*.json` and `<Name>-data\bags\*.json` — atomic JSON snapshots for all captured sections and bags, plus `manifest.json` and append-only `job_history.json`.
- `<Name>-data\logs\<Name>_YYYY.MM.DD.log` — chat/battle logs written when `//ci log on` is enabled (or uploaded/copied from Windower Logger). Once imported and committed into `<Name>.db`, `.log` files move into `<Name>-data\logs\archive\` (when `archiveImportedLogs` is `true`). You can delete archived `.log` files from disk via **Battle Stats -> Clear archived logs** without affecting database rows.

The data folder is keyed by character name; a rename is not detected automatically. Writes happen when:

- a character logs in (if `auto_update_login` is on, after `login_delay`, 15 seconds)
- you zone (if `auto_update_zone` is on)
- you change jobs (if `auto_update_job_change` is on)
- you run `//ci update`
- you reload the addon with `//lua reload characterinfo` (if already logged in and `auto_update_login` is on)

## Optional example character (in the zip)

`examples\` in the release zip is a fictional character, Testchar: `examples\characters.json`, `examples\Testchar-data\`, and `examples\Testchar-data\notes\welcome.md`. It is a format reference or demo, not a live character. To browse Testchar instead of your own characters:

```
ffxi-character-info.exe --data-root "%~dp0examples"
```

Or pass the same `--data-root` through `start-site.bat` or `start-site.ps1`. Your own character folders and databases are not modified.
