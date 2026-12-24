# Troubleshooting

| You see | Do this |
|---|---|
| "Port 8765 is already in use" | The site is already running: open `http://127.0.0.1:8765/`, or close the other window. Only one copy can run per port. To use another port, see [[Configuration]]. |
| "site pages not found" | The exe is not inside the extracted `site\` folder, or `web\` is missing: extract the whole zip again. |
| No characters listed on the Characters page | The addon has not captured data yet, or `dataRoot` does not point at the addon's output folder. Load CharacterInfo and run `//ci update`, zone once, or `//lua reload characterinfo`. On startup the server imports spool files into `<Name>-data\<Name>.db`. To browse the optional Testchar demo instead, start with `--data-root examples`. See [[Characters-and-Data-Folders]]. |
| Legacy `character_data.db` is still sitting in `FFXI-Character\` after upgrading to 1.1.0 | Expected and safe. On first startup, 1.1.0 migrates each character into `<Name>-data\<Name>.db`, verifies row counts, and leaves `character_data.db` untouched as a backup. You may archive or delete it once you confirm your data looks right. |
| Live updates do not arrive while the site was started after the game | CharacterInfo 0.5.0 backs off for `30` seconds after a failed HTTP push to `127.0.0.1:8765`, while still writing spool files to disk. On startup the site imports any spool files automatically, and the next addon write after the 30-second backoff pushes live again. Check `ingest_enabled` and `ingest_url` in `settings.xml` if you changed the site's port. |
| The campaign bar is missing, or says "No campaign info yet" | The site fetches the list from PlayOnline at start and then about once an hour, so it needs a moment and an internet connection. It is also off when `campaignTicker` is `false` ([[Configuration]]), and it is not shown on Notes, Scoring or Changes. See [[Site-Usage#campaign-ticker]]. |
| A page looks old after an upgrade | Press Ctrl+F5 once. |
| `Windower addons folder not found: ...` when starting | The start script could not find Windower next to `FFXI-Character\`, so it skipped addon sync. The site still starts. Set `FFXI_CHARACTERINFO_DIR` or `characterinfo-path.txt` as described in [[Addon-Installation]]. |
| Battle Stats lists my damage under "Unknown" | The site could not tell which job you played. It uses `job_history` (from CharacterInfo 0.4.0+) for timestamped logs and `status` otherwise; if neither has a main job yet, reload the addon (`//lua reload characterinfo`) and run `//ci update`. |
| Battle Stats says "No battle logs yet" | Type `//ci log on` in game (CharacterInfo 0.4.0+) and play; lines are pushed live and spooled to `<Name>-data\logs\<Name>_YYYY.MM.DD.log`. Or upload a Windower Logger `.log` file on the page. |
| Battle Stats shows blank zone for fights started mid-zone | Update to CharacterInfo 0.5.0 (`//lua reload characterinfo`). Version 0.5.0 emits `[HH:MM:SS] [CharacterInfo] zone: <Zone Name> (<id>)` when `//ci log on` starts and on every zone change. |
| `logs\archive\` is growing on disk | Committed `.log` files are moved into `<Name>-data\logs\archive\` after import. Click **Clear archived logs** on the Battle Stats page (with inline confirmation) to remove archived `.log` files from disk while keeping all fight data in `<Name>.db`. |
| `//ci log on` says it is on but no file appears | Nothing is written during the first 15 seconds after login, or while no character is logged in. Wait for the next chat line, then check `//ci log status` for the folder and line count. A chat line starting with `chat log: cannot create` or `chat log: cannot write` means the folder is not writable. |
| Battle Stats shows battle events instead of clock time | The log has no timestamps. Logs made with `//ci log on` always have `[HH:MM:SS]` timestamps. For a standalone Logger file, set `<AddTimestamp>true</AddTimestamp>` and `<TimestampFormat>[%H:%M:%S] </TimestampFormat>` in Logger's settings. |
| After an addon update the site still shows the old addon version | The version comes from the last capture. Run `//lua reload characterinfo` in game, then `//ci update` (or zone once). Note: site-only updates (such as 1.1.0) keep CharacterInfo at 0.5.0 and need no reload. |
| `currencies: kept values from ... (no reply this time)` after `//ci update` | The game did not answer the currency (or stats) request within the wait, so the addon kept the values it already had and marked that section `stale`. Nothing is lost. Run `//ci update currencies` again later, or open the Currencies menu once. See [[Addon-Configuration#when-the-game-does-not-answer]]. |
| New data from the addon does not show at once while you use the page | Expected for a moment: an update waits while a mouse button is held, while a drop-down you opened is still open (up to 20 seconds), and for 1.5 seconds after your last click, key or pick, so it never redraws under you. See [[Site-Usage#auto-refresh]]. |
| `CharacterInfo updated to ...` when starting | The addon files in Windower differed from the ones shipped with the site and were replaced. If you are in game, run `//lua reload characterinfo`. |
| The Changes tab says a snapshot was saved and shows nothing else | Expected on the first visit in a browser. Changes show after CharacterInfo writes new data that differs from the snapshot. See [[Site-Usage]]. |
| A console window flashes once, about 15 seconds after login | Expected the first time for a character: the addon is creating its folders. See [[Addon-Configuration]]. |
| Chat says `cannot create folder ...` | Create the named folder by hand, then `//lua reload characterinfo`. |
| `//ci update` says "just logged in" | The addon waits `login_delay` (15 seconds) after login or load. Try again in a moment. |
| The game froze the first time the addon wrote (older addon versions) | Update the addon: older versions used `windower.create_dir`, which hangs the game for these folders. |
| Windows or antivirus blocked the exe | See [[Installation]]. Verify the SHA-256 checksum first. |
| An action is refused on the page | The message names the reason. The same line is in `site\logs\site-requests.log`. |
| Missions or quests say "not captured yet" | Zone once in game with the addon loaded so it can see packet 0x056. See [[Addon-Configuration]]. |
| Waypoints show as unknown, not "none learned" | Open a Waypoint teleport list in game so the addon can capture `registeredOffsets`. Auction House offsets 4 and 20 are ignored on purpose. |
| The Recipes page says "The recipe database is missing" | `web\ref\ref.db` is missing from the site folder. Extract the whole release zip into `site\` again; in a source checkout, run `python site\tools\build_refdb.py`. |
| Merits & JP chart shows uncategorized merits (source checkout) | Ensure `site\web\ref\merit_points.json` is present; rebuild it from Windower resources with `python site\tools\build_merit_points_ref.py` (see [[Building-from-Source]]). |
| Saved scoring weights vanished after an upgrade | The zip can replace `web\ref\lineups\weights.json`. Copy that file aside before you extract, then copy it back. See [[Updating]]. |

## Logs

`site\logs\site-requests.log` records start-ups, refused requests (403 and 409, with the reason, method, path, and the Origin, Host and Referer headers) and server errors. It never records cookies, passwords or file contents. See [[Configuration]].
