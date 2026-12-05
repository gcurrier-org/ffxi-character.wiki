# Site configuration

The site reads `site\server\config.json` if it exists, otherwise `site\server\config.default.json`. To change a setting, copy `config.default.json` to `config.json` and edit the copy. Upgrades ship only `config.default.json`, so they do not replace `config.json`.

`dataRoot`, `webRoot` and `travelRefDir` (and `logDir`, if you set it) are resolved relative to the folder that contains the config file (`site\server\`).

## Settings

| Key | Default | Meaning |
|---|---|---|
| `host` | `127.0.0.1` | Listen address. Must be `127.0.0.1` or `localhost`. The process always binds `127.0.0.1`; any other value makes the server exit. |
| `port` | `8765` | Listen port (always on 127.0.0.1 only). |
| `dataRoot` | `../..` | Folder with `characters.json`, relative to the `server\` folder (so the folder that contains `site\`). |
| `webRoot` | `../web` | Folder with the pages, relative to the `server\` folder. |
| `refreshSettleSeconds` | `1.5` | How long a character's data files must stay unchanged before [[Site-Usage#auto-refresh]] reports a new version. |
| `maxUploadBytes` | `26214400` | Largest note upload (25 MB). |
| `allowedNoteExtensions` | `.md` `.txt` `.pdf` `.png` `.jpg` `.jpeg` `.gif` `.webp` | Note types the Notes page accepts. |
| `checkMagicBytes` | `true` | Uploads must really be the type their extension says. |
| `travelRefDir` | unset | Optional other folder for travel reference data. When unset, the site uses `<webRoot>\ref\travel`. |
| `campaignTicker` | `true` | Show the [campaign bar](Site-Usage#campaign-ticker) and let the server fetch the public campaign list. `false` hides the bar and stops all internet requests. |
| `campaignRegion` | `eu` | `eu` or `us`: which PlayOnline feed to read (European times in GMT/BST, or North American times in PST/PDT). Other values are treated as `eu`. |
| `campaignRefreshMinutes` | `60` | How often the server fetches (15 to 1440). A failed fetch is tried again after 10 minutes. Not in `config.default.json`; add it to `config.json` to change it. |
| `campaignCacheFile` | unset | Optional other path for the saved list. When unset, the site uses `campaigns-cache.json` in the log folder. |
| `logDir` | unset | Optional other folder for `site-requests.log`. When unset, the site uses `<webRoot>\..\logs` (that is, `site\logs`). |

`config.default.json` does not include `travelRefDir`, `logDir`, `campaignRefreshMinutes` or `campaignCacheFile`; omit them unless you need to override them.

The campaign bar is the only thing the site fetches from the internet: one small request about once an hour to `www.playonline.com`, nothing about you or your characters sent. With `campaignTicker` set to `false` the site makes no internet request.

## Command-line options

These override the config file:

```
ffxi-character-info.exe [--port N] [--host 127.0.0.1] [--config PATH] [--data-root DIR] [--web-root DIR] [--no-browser] [--version]
```

`--host`, if given, must also be `127.0.0.1` or `localhost`.

Environment variables: `FFXI_SITE_PORT`, `FFXI_SITE_CONFIG`. The config path is chosen in this order: `--config`, then `FFXI_SITE_CONFIG`, then `server\config.json` if it exists, otherwise `server\config.default.json`.

Arguments given to `start-site.bat` or `start-site.ps1` are passed on to the exe.

The start scripts also read two settings for the addon sync that runs before the server starts (see [[Addon-Installation]]). Neither is a site setting; the exe does not read them:

| Setting | Meaning |
|---|---|
| Environment variable `FFXI_CHARACTERINFO_DIR` | Full path of the installed `characterinfo` folder in Windower. Wins over the file below. |
| `characterinfo-path.txt` next to `start-site.bat` | The same path on its first line that is not empty and does not start with `#`. |

With neither, the sync uses `Windower4\addons\characterinfo` next to the `FFXI-Character` folder.

## Logs

`site\logs\site-requests.log` records start-ups, refused requests (403 and 409, with the reason, method, path, and the Origin, Host and Referer headers) and server errors. It never records cookies, passwords or file contents. It is capped at about 1 MB × 3 files (`site-requests.log`, `.1` and `.2`) and rotates by itself. The zip ships an empty `logs\` directory and no log files.

## Security

- Listens on 127.0.0.1 only, never on your network.
- Requests must name the site itself as Host (`127.0.0.1:<port>` or `localhost:<port>`). Changes (upload, new folder, delete, saving weights) need the site's private request header (`X-FFXI-Site: 1`) and are refused when they carry another site's Origin. Only origins on 127.0.0.1, localhost or [::1] (with or without the port) are accepted; a "null" Origin is refused. Other websites cannot change your files.
- Serves only files the addon listed in its manifest, plus your notes. `.tmp` / `.old` files are never read.
- Pages run under a strict Content-Security-Policy (no remote scripts, styles or images).
