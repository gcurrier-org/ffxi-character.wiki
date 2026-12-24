# Site configuration

The site reads `site\server\config.json` if it exists, otherwise `site\server\config.default.json`. To change a setting, copy `config.default.json` to `config.json` and edit the copy. Upgrades ship only `config.default.json`, so they do not replace `config.json`.

`dataRoot`, `webRoot`, `travelRefDir`, `characterDb` (if set) and `logDir` (if set) are resolved relative to the folder that contains the config file (`site\server\`).

## Settings

| Key | Default | Meaning |
|---|---|---|
| `host` | `127.0.0.1` | Listen address. Must be `127.0.0.1` or `localhost`. The process always binds `127.0.0.1`; any other value makes the server exit. |
| `port` | `8765` | Listen port (always on `127.0.0.1` only). |
| `dataRoot` | `../..` | Folder containing `<Name>-data\` character folders (and `characters.json` spool), relative to `server\` (so the folder that contains `site\`). |
| `webRoot` | `../web` | Folder with the web pages and read-only `ref\` data, relative to `server\`. |
| `characterDb` | `""` (empty) | Optional override path to a single SQLite database file (legacy shared mode or testing). When empty (default since 1.1.0), the server uses one database per character at `<dataRoot>\<Name>-data\<Name>.db`. |
| `autoImportOnStartup` | `true` | On startup, migrate any legacy `character_data.db` (if needed) and idempotently import spool JSON files and unimported `logs\*.log` files into each character's SQLite database. |
| `archiveImportedLogs` | `true` | Move committed `.log` files from `<Name>-data\logs\` into `<Name>-data\logs\archive\` after they are stored in SQLite. |
| `maxIngestBytes` | `8388608` | Maximum request body size for localhost HTTP ingest endpoints (8 MB). |
| `maxUploadBytes` | `26214400` | Largest note upload (25 MB). |
| `maxLogBytes` | `33554432` | Largest Battle Stats `.log` upload (32 MB). |
| `allowedNoteExtensions` | `.md` `.txt` `.pdf` `.png` `.jpg` `.jpeg` `.gif` `.webp` | Note types the Notes page accepts. |
| `checkMagicBytes` | `true` | Note uploads must match the file type their extension claims. |
| `refreshSettleSeconds` | `1.5` | Settle delay before [[Site-Usage#auto-refresh]] publishes a new database revision. Not in `config.default.json`; add it to `config.json` to override. |
| `travelRefDir` | unset | Optional other folder for travel reference data. When unset, the site uses `<webRoot>\ref\travel`. |
| `campaignTicker` | `true` | Show the [campaign bar](Site-Usage#campaign-ticker) and let the server fetch the public campaign list. `false` hides the bar and stops all internet requests. |
| `campaignRegion` | `eu` | `eu` or `us`: which PlayOnline feed to read (European times in GMT/BST, or North American times in PST/PDT). Other values are treated as `eu`. |
| `campaignRefreshMinutes` | `60` | How often the server fetches (15 to 1440). A failed fetch is tried again after 10 minutes. Not in `config.default.json`; add it to `config.json` to override. |
| `campaignCacheFile` | unset | Optional other path for the saved campaign list. When unset, the site uses `campaigns-cache.json` in the log folder. |
| `logDir` | unset | Optional other folder for `site-requests.log`. When unset, the site uses `<webRoot>\..\logs` (that is, `site\logs`). |

`config.default.json` omits `refreshSettleSeconds`, `travelRefDir`, `logDir`, `campaignRefreshMinutes` and `campaignCacheFile`; add them to `config.json` only when overriding.

The campaign bar is the only thing the site fetches from the internet: one small request about once an hour to `www.playonline.com`, sending nothing about you or your characters. With `campaignTicker` set to `false`, the site makes no outbound internet requests.

## Command-line options

These override the config file:

```
ffxi-character-info.exe [--port N] [--host 127.0.0.1] [--config PATH] [--data-root DIR] [--web-root DIR] [--char-db PATH] [--no-browser] [--version]
```

- `--host`, if given, must be `127.0.0.1` or `localhost`.
- `--char-db` sets `characterDb` (overrides per-character `<Name>-data\<Name>.db` mode with a single SQLite file path).
- Environment variables: `FFXI_SITE_PORT`, `FFXI_SITE_CONFIG`. Config resolution order: `--config`, then `FFXI_SITE_CONFIG`, then `server\config.json` if present, otherwise `server\config.default.json`.
- Arguments given to `start-site.bat` or `start-site.ps1` are passed through to the exe.

The start scripts also read two settings for the addon sync that runs before the server starts (see [[Addon-Installation]]). Neither is a site setting; the exe does not read them:

| Setting | Meaning |
|---|---|
| Environment variable `FFXI_CHARACTERINFO_DIR` | Full path of the installed `characterinfo` folder in Windower. Wins over the file below. |
| `characterinfo-path.txt` next to `start-site.bat` | The same path on its first line that is not empty and does not start with `#`. |

With neither, the sync uses `Windower4\addons\characterinfo` next to the `FFXI-Character` folder.

## Localhost HTTP API (`127.0.0.1` only)

All web pages read character data exclusively from SQLite through `/api/*` (zero `/data/*` requests):

| Endpoint | Purpose |
|---|---|
| `GET /api/characters` | Lists characters from each `<Name>-data/<Name>.db`, sorted most-recently-updated first. |
| `GET /api/character/<key>/sections` | Returns manifest-equivalent section metadata (`files[]`) for all 19 sections and 18 `bag:<name>` bags. |
| `GET /api/character/<key>/<section>` | Returns one section or bag JSON payload strictly from `<Name>.db` (accepts `bag:<name>` and `bag.<name>`). |
| `GET /api/version/<key>` | Returns the database revision token for auto-refresh polling. |
| `POST /api/ingest/snapshot` | Accepts a section or bag JSON snapshot pushed by CharacterInfo 0.5.0. |
| `POST /api/ingest/log-batch` | Accepts batched base64-encoded chat/battle log lines pushed by CharacterInfo 0.5.0. |
| `POST /api/ingest/import-logs` | Triggers an idempotent import of unimported `.log` files from `<Name>-data/logs/`. |
| `GET /api/logs/archive` | Lists archived `.log` file count and total size in `<Name>-data/logs/archive/`. |
| `POST /api/logs/archive/clear` / `DELETE /api/logs/archive` | Deletes `.log` files strictly inside `<Name>-data/logs/archive/` (keeps all SQLite rows intact). |
| `GET/PUT/DELETE /api/notes/<key>/...` | Manages plain note files under `<Name>-data/notes/` (outside SQLite). |

## Logs

`site\logs\site-requests.log` (or `logDir`) records start-ups, refused requests (403 and 409, with the reason, method, path, and the Origin, Host and Referer headers) and server errors. It rotates at 5 MB (3 backups) and never records cookies, passwords or file contents.

## Security

- Binds `127.0.0.1` only.
- Rejects any request whose `Host` is not `127.0.0.1:<port>` or `localhost:<port>`.
- Write requests (notes, scoring weights, battle log uploads, archive clearing) require matching same-origin `Origin` / `Referer` headers and `X-FFXI-Site: 1` (403 on mismatch).
- Localhost ingest endpoints (`/api/ingest/*`) enforce loopback client address, valid `Host`, and `maxIngestBytes`.
- Path traversal and symlinks outside the character's `<Name>-data\` folder are refused.
- Strict Content-Security-Policy on every page (no inline scripts, no external CDNs, 100% offline assets).
