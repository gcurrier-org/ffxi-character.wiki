# Troubleshooting

| You see | Do this |
|---|---|
| "Port 8765 is already in use" | The site is already running: open `http://127.0.0.1:8765/`, or close the other window. Only one copy can run per port. To use another port, see [[Configuration]]. |
| "site pages not found" | The exe is not inside the extracted `site\` folder, or `web\` is missing: extract the whole zip again. |
| "no characters.json" / no characters | The addon has not written the file yet, or the site is not looking at the addon's output folder. Load the addon and, if you are already in game, run `//ci update`, or zone once, or `//lua r`. A fresh login also writes after a short delay. To browse the optional Testchar demo instead, start with `--data-root examples`. To use a different folder, set `dataRoot`. See [[Characters-and-Data-Folders]]. |
| The campaign bar is missing, or says "No campaign info yet" | The site fetches the list from PlayOnline at start and then about once an hour, so it needs a moment, and an internet connection. It is also off when `campaignTicker` is `false` ([[Configuration]]), and it is not on the Notes, Scoring and Changes pages. See [[Site-Usage#campaign-ticker]]. |
| A page looks old after an upgrade | Press Ctrl+F5 once. |
| `Windower addons folder not found: ...` when starting | The start script could not find Windower next to the `FFXI-Character` folder, so it skipped the addon sync. The site still starts. Set `FFXI_CHARACTERINFO_DIR` or `characterinfo-path.txt` as described in [[Addon-Installation]]. |
| Battle Stats lists my damage under "Unknown" | The site could not tell which job you played. It uses `job_history.json` (CharacterInfo 0.4.0) for logs with timestamps and `status.json` otherwise; if neither has a main job yet, reload the addon (`//lua reload characterinfo`) and run `//ci update`. |
| Battle Stats says "No battle logs yet" | Type `//ci log on` in game (CharacterInfo 0.4.0, after `//lua reload characterinfo`) and play; the file `<Name>_YYYY.MM.DD.log` appears in `<Name>-data\logs\`. Or upload a Windower Logger `.log` file. |
| `//ci log on` says it is on but no file appears | Nothing is written during the first 15 seconds after login, or while no character is logged in. Wait for the next chat line, then check `//ci log status` for the folder and the number of lines written. A chat line starting with `chat log: cannot create` or `chat log: cannot write` means the folder could not be created or written, so check that the output folder is writable. |
| Battle Stats shows battle events instead of clock time | The log has no timestamps. Logs made with `//ci log on` always have them, so use that for new fights. For a standalone Logger file, set `<AddTimestamp>true</AddTimestamp>` and `<TimestampFormat>[%H:%M:%S] </TimestampFormat>` in the Logger plugin's settings; the Logger's default format has no brackets and is not recognised. |
| After an addon update the site still shows the old addon version | The version comes from the last capture. Run `//lua reload characterinfo` in game, then `//ci update` (or zone once). The open page picks up the new capture by itself. |
| `currencies: kept values from 4 Dec 23:39 (no reply this time)` after `//ci update` | The game did not answer the currency (or stats) request within the wait, so the addon kept the values it already had and marked that section `stale`. Nothing is lost. Run `//ci update currencies` again later, or open the Currencies menu once. See [[Addon-Configuration#when-the-game-does-not-answer]]. |
| New data from the addon does not show at once while you use the page | Expected for a moment: an update waits while a mouse button is held, while a drop-down you opened is still open (up to 20 seconds), and for 1.5 seconds after your last click, key or pick, so it never redraws under you. The header line then says `Updated 23:44: ...` or `Data checked 23:44: nothing on this page changed`. See [[Site-Usage#auto-refresh]]. |
| `CharacterInfo updated to ...` when starting | The addon files in Windower were different from the ones shipped with the site and were replaced. If you are in game, run `//lua reload characterinfo`. |
| The Changes tab says a snapshot was saved and shows nothing else | Expected on the first visit in a browser. Changes show after CharacterInfo writes new data that differs from the snapshot. See [[Site-Usage]]. |
| A console window flashes once, about 15 seconds after login | Expected the first time for a character: the addon is creating its folders. See [[Addon-Configuration]]. |
| Chat says `cannot create folder …` | Create the named folder by hand, then `//lua r characterinfo`. |
| `//ci update` says "just logged in" | The addon waits `login_delay` (15 seconds) after login or load. Try again in a moment. |
| The game froze the first time the addon wrote (older addon versions) | Update the addon: older versions used `windower.create_dir`, which hangs the game for these folders. |
| Windows or antivirus blocked the exe | See [[Installation]]. Verify the checksum first. |
| An action is refused on the page | The message names the reason. The same line is in `site\logs\site-requests.log`. |
| Missions or quests say "not captured yet" | Zone once in game with the addon loaded, so it can see packet 0x056. See [[Addon-Configuration]]. |
| Waypoints show as unknown, not "none learned" | Open a Waypoint teleport list in game so the addon can capture `registeredOffsets`. Auction House offsets 4 and 20 are ignored on purpose. |
| The Recipes page says "The recipe database is missing" | `web\ref\ref.db` is not in the site folder (an incomplete extract, or it was deleted). Extract the whole release zip into the `site\` folder again; the site does not rebuild it and needs no internet connection for it. |
| Saved scoring weights vanished after an upgrade | The zip can replace `web\ref\lineups\weights.json`. Copy that file aside before you extract, then copy it back. See [[Updating]]. |

## Logs

`site\logs\site-requests.log` records start-ups, refused requests (403 and 409, with the reason, method, path, and the Origin, Host and Referer headers) and server errors. It never records cookies, passwords or file contents. See [[Configuration]].
