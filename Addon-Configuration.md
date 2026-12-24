# Addon configuration

Settings live in `<Windower>\addons\characterinfo\data\settings.xml`, under a `<global>` block. Windower's config library can also store an optional per-character block in the same file. The shipped `settings.xml` already has the basic settings. You can edit the file, or change values in game with `//ci set` (which saves them).

`//ci settings` lists the current values. `//ci path` prints the output folder and this character's data folder.

Relative `output_root` values are resolved from the Windower folder. The default `../FFXI-Character` therefore means a sibling of the Windower folder, which is also where you extract the site (see [[Installation]]). You may instead set an absolute path.

Some settings have Lua defaults but may not appear in your `settings.xml` until you change them: `announce_auto_updates` (false), `import_fullstatdump_cache` (true), `login_delay` (15) and `auto_checkparam` (true) in a settings file from an older version. They are in effect at those defaults either way.

## Settings and defaults

| Setting | Default | Meaning |
|---|---|---|
| `output_root` | `../FFXI-Character` | Where `characters.json` and `<Name>-data\` are written. Relative to the Windower folder, or absolute. |
| `auto_update_zone` | `true` | Rewrite sections after a zone change. |
| `auto_update_login` | `true` | Rewrite everything when the login delay ends, after a login or a load while logged in. |
| `chat_log` | `false` | (0.4.0) Save the chat/battle log to `<Name>-data\logs\<Name>_YYYY.MM.DD.log`. Switched with `//ci log on` / `//ci log off`, not usually edited by hand. |
| `ingest_enabled` | `true` | (0.5.0) Push section/bag snapshots and batched chat/battle log lines over localhost HTTP (`ci_ingest.lua`) to the running site server. Atomic disk spool files are always written regardless. |
| `ingest_url` | `http://127.0.0.1:8765` | (0.5.0) Base URL of the local site server for HTTP ingest (`POST /api/ingest/snapshot` and `POST /api/ingest/log-batch`). Change this if you run the site on a different port. |
| `ingest_timeout` | `0.2` | (0.5.0) Synchronous LuaSocket HTTP timeout in seconds. Kept short (`0.2` s) so the game thread never stalls if the server is slow or stopped. |
| `login_delay` | `15` | Seconds after login (or a load while logged in) before the addon does anything active: no folders, writes or packet requests. Incoming packets are only cached meanwhile. `//ci update` and `//ci reindex` ask you to try again until it ends. Change with `//ci set login_delay <seconds>`. |
| `auto_checkparam` | `true` | Take a `/checkparam <me>` snapshot (accuracy, attack, evasion, defense, item level) 3 seconds after the login delay ends and after a job change. See [/checkparam snapshot](#checkparam-snapshot). |
| `auto_update_job_change` | `true` | Rewrite status, profile stats, abilities, skills, job points, weapon skills and equipment after a job change. |
| `zone_debounce_seconds` | `3` | After the first 0x056 packet of a zone-in burst, wait this many seconds before writing. |
| `zone_fallback_seconds` | `12` | If that packet never arrives, write anyway after this many seconds. |
| `job_change_delay_seconds` | `4` | Wait after a job change before writing. |
| `packet_debounce_seconds` | `4` | Wait after an incoming data packet before rewriting the affected sections. |
| `bag_retry_count` | `3` | If inventory is not ready, retry this many times. |
| `bag_retry_delay_seconds` | `3` | Seconds between bag retries. |
| `pretty_print` | `true` | 2-space indented JSON. Off writes compact JSON. |
| `allow_packet_requests` | `true` | Lets the addon send the same info requests the client sends when you open the status and currency menus: outgoing 0x061, 0x10F and 0x115. Nothing else is ever sent. |
| `currency_request_minutes` | `30` | Throttle for the zone-change currency request. `0` means never request currencies on zone change. |
| `request_wait_seconds` | `2` | Automatic updates (login capture, job change): after the stats and currency requests, wait this long before writing. |
| `request_timeout_seconds` | `6` | `//ci update`: the longest it waits for the game's answer to the stats and currency requests. It writes as soon as the answers are in, so a normal update does not take longer. See [When the game does not answer](#when-the-game-does-not-answer). |
| `announce_auto_updates` | `false` | When true, automatic updates (login, zone, job change) print the same single summary line as a manual update. Off is silent. |
| `import_fullstatdump_cache` | `true` | At login, fill missing mission/quest parts from `addons\fullstatdump\data\<Name>_056_cache.lua` (read-only). Parts received live always win. `//ci status` says how many parts came from there. |
| `capture_minutes` | `30` | `//ci capture` turns itself off after this many minutes. |
| `waypoint_menu_ids` | empty | Optional **extra** Waypoint menu ids (comma-separated). Empty is fine: the built-in defaults (5000–5008 per waypoint, 10121 Lower Jeuno) are always active and do not need editing. They sync automatically whenever a Waypoint teleport list opens (capture mode is not needed). |
| `visited_zones_verified` | `false` | Ignored since 0.2.2. Visited zone ids are always written now (see [Visited zones](#visited-zones)). The setting is kept only so older settings files still load. |
| `maw_inference` | `true` | A zone change between a past (S) zone and its present twin marks the present zone opened. |
| `debug` | `false` | Extra chat lines, and a step-by-step trace in `data\trace.log` (see below). Takes effect on the next load. |
| `sections.<name>` | all `true` | Per-section on/off. Section names: `status`, `profile_stats`, `skills`, `equipment`, `merits`, `job_points`, `currencies`, `weaponskills`, `abilities`, `key_items`, `spells`, `trusts`, `missions`, `quests`, `travel`, `bags`. |

A section file is written only once its data exists. For example, `profile_stats.json` appears only after packet 0x061, and `missions.json` / `quests.json` only after 0x056. `currencies.json` and `travel.json` are always written: data never received is `status:"not_received"` with `null` values, never `0` or `[]`. `alter_ego_points.json` and `celestite.json` (0.3.0+) are decoded passively from incoming zoning packets `0x08E` and `0x08F` (read-only; no outgoing packet is ever sent for them).

Outside the Mog House, a Mog House bag (Safe, Storage, Locker, Safe 2) that reads as empty is not written over an existing file.

## HTTP ingest and stall protection (0.5.0)

When `ingest_enabled` is `true` (default), `ci_ingest.lua` uses Windower 4's bundled LuaSocket (`socket.http` + `ltn12`) to push updates directly to the local site server at `ingest_url` (`http://127.0.0.1:8765` by default):

- **Snapshots:** pushes each captured section or bag to `POST /api/ingest/snapshot`.
- **Chat/battle log batches:** while `//ci log on` is active, pushes base64-encoded log lines to `POST /api/ingest/log-batch` in batches of up to `50` lines or every `5` seconds (never one HTTP request per line).
- **Zone markers:** while `//ci log on` is active, `ci_logger.lua` emits `[HH:MM:SS] [CharacterInfo] zone: <Zone Name> (<id>)` when logging turns on and on every zone change, so mid-zone log starts always record the current zone.
- **Game-thread stall protection:** because LuaSocket is synchronous on the game thread, every request uses `ingest_timeout` (`0.2` s by default). If the server is unreachable or returns an error, a `30`-second circuit-breaker backoff skips further HTTP pushes until the cooldown expires.
- **Durable disk spool fallback:** atomic JSON files (`*.json`) and `logs\*.log` files are always written to disk regardless of HTTP push status, so zero data is lost if the site is closed while you play. The site imports any unimported spool files automatically on startup.

## Folder creation

When a character's folders are missing, the addon creates `<Name>-data\`, `bags\`, `notes\` (left empty for the site) and its own `data\_cache\` with one Windows `mkdir` command, once, when the login delay ends. **A console window flashes briefly** and the game pauses for a moment. That normally happens once per new character, and never when the folders already exist.

The addon does not use Windower's `windower.create_dir`: for folders under `output_root` that call never returns and the game client hangs.

If a folder still does not exist afterwards, one red chat line names it: `cannot create folder … - please create it by hand, then //lua r characterinfo`. Writes that need it are skipped until then. Each folder is tried at most once per session.

## /checkparam snapshot

The profile packet has attack and defense but no accuracy or evasion. Those only come from the game's own `/checkparam <me>` command. With `auto_checkparam` on, the addon types that command once after the login delay and once after a job change (repeated job changes restart the wait). `//ci checkparam` (or `//ci cp`) takes one now and prints the saved values in one chat line.

- It is the normal text command, the same as typing it yourself. No packet is injected.
- The result lines are read from packet 0x029 by message id, so the game language does not matter. This was verified in game: each send delivered all six result lines as 0x029. They are hidden from the chat log only while the addon waits for its own request (up to 6 seconds). A `/checkparam` you type yourself still shows.
- Never during the login delay, while zoning, in a cutscene or event, or while KO.
- While a menu is open (for example the job-change menu), the game refuses the command with "You must close the currently open window to use that command." An automatic snapshot then retries quietly every 5 seconds for up to 60 seconds, and a new job change restarts that wait. The refusal line is hidden during automatic sends. A manual `//ci cp` refused that way says "a game menu is open - close it, then //ci cp again".
- Saved in `profile_stats.json` as `combat`, with its own `capturedAt`, the jobs at capture time and the equipped item ids. A line the game did not send is `null`.
- `combatCheck` says `no_reply` (with the time) only when an automatic snapshot used up its 60 seconds of retries without a single result line, or a manual one got no result line. The previous snapshot is kept, and the site shows the flag. This is the only failure flag.
- With `debug` on, `trace.log` gets one line per result packet: `0x029 raw msg=… actor=… target=… p1=… p2=…`.

Magic accuracy, magic evasion, magic defense bonus, haste and Store TP are not sent by the game in any packet or `/checkparam` line. They are listed in `profile_stats.notProvided` and never estimated.

## Debug trace

With `debug` set to `true`, the addon writes `<Windower>\addons\characterinfo\data\trace.log`: each step of loading, character setup, folder creation and writes, plus the first calls of each event. The file is emptied on every load and capped at 5000 lines. With `debug` off nothing is traced or written, and any old `trace.log` is left as it was. Change `debug` in `settings.xml` or with `//ci set debug on`, then reload with `//lua r characterinfo`.

## Changing settings in game

```
//ci set <setting> <value>
//ci set sections.<name> on|off
//ci auto [zone|login|jobchange] [on|off]
```

Boolean values accept `on`, `true` or `1` (and anything else is treated as off). Changing `output_root` re-initializes the current character's output folder.

## Commands

| Command | What it does |
|---|---|
| `//ci` / `//ci help` | Command list |
| `//ci update` | Write the current character now (`trigger:"manual"`). Requests stats/currencies first when allowed, waits for the game's answer (at most `request_timeout_seconds`), then prints one summary line. If the game did not answer, a second plain line says which values were kept and from when. Aliases for sections include `stats`, `jp`, `ki`, `ws`. You can also pass `all`, one or more section names, or `bags [bagKey]`. |
| `//ci status` | Capture health per section, and learned travel counts |
| `//ci auto [zone\|login\|jobchange] [on\|off]` | Show or toggle the auto-update switches |
| `//ci set …` / `//ci settings` | Change or list settings (saved to `data/settings.xml`) |
| `//ci path` | Output folder and this character's data folder |
| `//ci log [on\|off\|status]` | (0.4.0+) Switch the built-in chat/battle log on or off (remembered, off by default) or show its state, folder, today's file and the lines written this session. Emits `[CharacterInfo] zone:` markers on start and zone change (0.5.0) and pushes batched lines to the site when running. |
| `//ci checkparam` / `//ci cp` | Take a `/checkparam <me>` snapshot now (see above). Says why when it cannot run yet. |
| `//ci reindex` | Rebuild `manifest.json` and `characters.json` from the files on disk (deletes nothing) |
| `//ci request <stats\|currencies>` | Send the client's own info request once (only with `allow_packet_requests`) |
| `//ci capture <on\|off\|note text>` | One-time layout capture: logs incoming 0x032/0x033/0x034/0x05C menu id and parameter bytes (no NPC id) to `data/_capture/menus-YYYYMMDD.jsonl`. Turns itself off after `capture_minutes`. |
| `//ci maw <add\|remove\|list> [zone]` | Manual Cavernous Maw overrides (present-day zone name or id) |
| `//ci import navrouter` | One-time **read-only** import of NavRouter's Home Point / Survival Guide / maw state (sandboxed load of `addons/navrouter/data/*.lua`). Refused if the file names another character. Never overwrites a live menu capture. |

## Quest and mission names

Quest and mission names come from the game's own files. The table in `ci_names.lua` is generated from the title tables (`d_msg` DAT files) of a retail FFXI client, so the names use the same wording as the in-game Missions and Quests windows, including apostrophes. The addon does not read your game files while it runs: it loads the finished table. The table was made with the extractor tool in the repository (`tools\datnames`), and you can rebuild it from your own install (see below).

`ci_name_overrides.lua` keeps only what the game files do not settle on their own: the nation rank-2 branch titles that the client repeats, and the move of the Adoulin-block quests that the client lists under Other Areas. Campaign mission names, and id 0 of the TVR missions, are held back as unverified, because nothing confirms that the values the game sends match the client's table ids for them; they stay unnamed until that is checked. Ids with no name stay `name: null` and the site shows them as "Quest #id" or "Mission #id".

If you add your own `data\name_overrides.lua`, it wins over both bundled files. Format:

```lua
return {
  names = {[log]={[id]='Name'}},
  missions = {[missionLog]={[id]='Name'}},
  hide = {[log]={[id]=true}},
  relocate = {{from_log=,id=,to_log=,name=}}
}
```

Precedence: `data/name_overrides.lua` (yours, optional) > `ci_name_overrides.lua` (bundled) > `ci_names.lua`.

### Rebuilding the names after a game update

The names only change when the game's DAT files change. After a client update you can regenerate the table from your own install. The extractor opens the game files read-only and writes only into the folder you give it. It needs Python 3.9 or newer and nothing else. From a checkout of the repository:

```
cd tools\datnames
py extract.py --ffxi "<your FINAL FANTASY XI folder>" --out out ^
   --compare-names ..\..\characterinfo\ci_names.lua --compare-overrides ..\..\characterinfo\ci_name_overrides.lua
```

1. Open `out\REPORT.md`. It lists every name that differs from the current table, what was filled in, and what was held back.
2. If it looks right, copy `out\ci_names.lua` over `characterinfo\ci_names.lua`. Look at `out\ci_name_overrides.candidate.lua` only if you want to change the overrides.
3. Also copy `out\ci_mission_order.lua` over `characterinfo\ci_mission_order.lua` (the story order used for derived completed missions, below). The extractor stops with an error if a storyline's mission ids no longer rise with the table order.
4. Copy the changed files into `Windower4\addons\characterinfo\`, run `//lua reload characterinfo` in game, and zone once so missions and quests are written with the new names.

The repository contains the tool and its notes only. It has no game files and no extracted dumps, and you should keep any copies of your DAT files out of it. See `tools\datnames\README.md` for the details and the tool's credits.

## Spell and trust lists

When it writes `spells.json` or `trusts.json`, the addon looks at the ids already on disk. If the new list is empty, or smaller than the old one by more than 10% and by more than 2 ids, it does not overwrite the file. That protects a full list from a partial `get_spells()` answer at login or zone-in. A small drop (2 ids, or no more than 10%) is still written.

## Completed missions

The game sends a list of completed missions only for San d'Oria, Bastok, Windurst and Rise of the Zilart (packet 0x056 type 0x00D0) and for Treasures of Aht Urhgan and Wings of the Goddess (type 0x00D8). These entries in `missions.json` `completed[]` have `source: "packet-0x056"` and keep the raw bits in `bitfieldHex`. An empty list there is real: for example a San d'Oria character who never did Bastok or Windurst missions has `count: 0` for both.

Chains of Promathia, A Crystalline Prophecy, A Moogle Kupo d'Etat, A Shantotto Ascension, Seekers of Adoulin, Rhapsodies of Vana'diel and The Voracious Resurgence send only the current mission. The game client itself works out the completed ones from that value. Since 0.2.2 the addon does the same and writes them as `completed[]` entries with `source: "derived-from-current"`, `bitfieldHex: null` and `derivedFrom` (the current mission):

- Completed = every mission before the current one in story order. The order is the game's own mission table order (`ci_mission_order.lua`, made by the extractor, which checks that the ids rise with the order). Chapter headings are not missions and are left out; each derived mission carries its `chapter`.
- A value of 0 means not started, so nothing is listed. A value of 999 (Seekers of Adoulin, Rhapsodies, Voracious Resurgence) means the storyline is finished, so every mission is listed.
- While you are inside The Road Forks or Three Paths (Chains of Promathia), only the missions before that branch are listed, with a `note`: the branch's own progress is in a field that is not decoded.
- The Voracious Resurgence is written as `source: "not_captured"` with a `note` while it is in progress, because its value is not proven to match the game's table ids.

Sources: XiPackets `world/server/0x0056` (the client shows completed missions from these values), Windower `libs/packets/fields.lua` 0x056, and LandSandBoat's mission enums, which use the same ids and order.

## When the game does not answer

`//ci update` (and the login capture) send the same two requests the client sends when you open the status and currency menus (outgoing 0x061, 0x10F and 0x115, see `allow_packet_requests`). The game normally answers within a second (packets 0x061, 0x113 and 0x118). Since 0.2.3:

- `//ci update` waits until both the stats answer and both currency answers have arrived, for at most `request_timeout_seconds` (default 6). A slow answer no longer produces a warning.
- If an answer still has not arrived, the files are written with the values the addon already holds, and one calm line says so: `currencies: kept values from 4 Dec 23:39 (no reply this time)`. The date is when those values were last received. With nothing stored it says `no earlier values`.
- That section is marked `stale` in `manifest.json` (only `currencies` and `profile_stats` can be), and `currencies.json` carries the last-received time as `updatedAt` instead of the time of the write. The site already shows `stale` as a notice. When an answer arrives later, the section is rewritten as `ok` by itself.
- Kept values are often still the current ones. The line only means this update could not confirm them.
- Packets the addon copies from Windower's last-received list when it loads keep their original capture time when the bytes are the same as the ones already saved, so old values are not re-dated.
- `//ci status` shows the same wording for a stale section.

If the answer never comes, run `//ci update currencies` again later, or open the Currencies menu in game once. To see what is sent and received, set `debug` to true and read `data\trace.log`.

## Visited zones

`travel.json` `visitedZones` comes from packet 0x008, a 384-bit table sent at zone-in. Bit *n* is zone id *n* (lowest bit of each byte first), the same test the game client uses (XiPackets `world/server/0x0008`) and the way LandSandBoat fills the packet. Since 0.2.2 `zoneIds` lists those zone ids (Windower `res.zones` ids) next to `raw`. A table of all zeros is not a real history and is written as `not_received`, never as `ok` with no zones.

## Job point ranks

`job_points.json` takes spent / unspent job points and capacity points from packet 0x063 (order 5) and the rank of each category from Windower's `get_player().job_points`. The ranks are only there once the game's Job Points packets (0x08D) have arrived, which can be later than 0x063. A write in between used to show the spent points with every rank at 0.

Since 0.2.2:

- All-zero ranks for a job that has spent points never replace the ranks already in `job_points.json` for that job. That job gets `categoriesStatus: "kept_previous"`; spent / unspent / capacity points are still updated.
- With no earlier ranks on disk, the job gets `categoriesStatus: "not_received"` and the file is `partial` (`//ci status` says so). Its ranks show 0 but are not real.
- When the 0x08D packets arrive, `job_points.json` is written again with the real ranks (`categoriesStatus: "ok"`).

## Craft ranks

Since 0.2.4 the addon reads each craft's rank and the "capped" flag (skill-ups stopped until the rank test) from the skills packet the game sends (incoming 0x062; layout from Windower's `packets/fields.lua`). It only listens: it never sends or asks for this packet, and there is no setting for it. The values go into `skills.json` as `rank`, `rankName` and `capped`, with `craftRanks` saying when the packet arrived. Until the packet has been seen the fields are left out, never written as zeros, and the last good values are kept in the addon's cache across reloads. After upgrading, run `//lua reload characterinfo`: on load the addon takes the last 0x062 the client has received this session, if any, and the next capture (`//ci update`, login or zone change) writes the fields. If none has arrived yet, they appear once the game sends one. The Recipes page shows the rank and the rank cap from these fields; see [[Site-Usage#recipes]].

## Missions and quests after a late load

The client sends the quest and mission log parts (packet 0x056) only when you zone in. An addon loaded later never sees the earlier parts. CharacterInfo therefore keeps every part it has seen in its own cache, and (when `import_fullstatdump_cache` is on) fills parts it never saw from FullStatDump's cache file. Without either, `missions.json` is `partial` and quests are not rewritten until you zone once.

The data folder is keyed by character name. A rename is not detected automatically.

Fields the game does not send (magic accuracy, magic evasion, magic defense bonus, haste, Store TP: `profile_stats.notProvided`) are never written as values and never shown as zero.
