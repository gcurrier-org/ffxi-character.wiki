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
| `request_wait_seconds` | `2` | After `//ci update` (or a login capture) requests packets, wait this long before writing. |
| `announce_auto_updates` | `false` | When true, automatic updates (login, zone, job change) print the same single summary line as a manual update. Off is silent. |
| `import_fullstatdump_cache` | `true` | At login, fill missing mission/quest parts from `addons\fullstatdump\data\<Name>_056_cache.lua` (read-only). Parts received live always win. `//ci status` says how many parts came from there. |
| `capture_minutes` | `30` | `//ci capture` turns itself off after this many minutes. |
| `waypoint_menu_ids` | empty | Optional **extra** Waypoint menu ids (comma-separated). Empty is fine: the built-in defaults (5000–5008 per waypoint, 10121 Lower Jeuno) are always active and do not need editing. They sync automatically whenever a Waypoint teleport list opens (capture mode is not needed). |
| `visited_zones_verified` | `false` | Set to `true` only after bit *n* = zone id *n* is confirmed. Until then `visitedZones.zoneIds` is `null` and only `raw` is written. |
| `maw_inference` | `true` | A zone change between a past (S) zone and its present twin marks the present zone opened. |
| `debug` | `false` | Extra chat lines, and a step-by-step trace in `data\trace.log` (see below). Takes effect on the next load. |
| `sections.<name>` | all `true` | Per-section on/off. Section names: `status`, `profile_stats`, `skills`, `equipment`, `merits`, `job_points`, `currencies`, `weaponskills`, `abilities`, `key_items`, `spells`, `trusts`, `missions`, `quests`, `travel`, `bags`. |

A section file is written only once its data exists. For example, `profile_stats.json` appears only after packet 0x061, and `missions.json` / `quests.json` only after 0x056. `currencies.json` and `travel.json` are always written: data never received is `status:"not_received"` with `null` values, never `0` or `[]`.

Outside the Mog House, a Mog House bag (Safe, Storage, Locker, Safe 2) that reads as empty is not written over an existing file.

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
| `//ci update` | Write the current character now (`trigger:"manual"`). Requests stats/currencies first when allowed, waits `request_wait_seconds`, then prints one summary line. Aliases for sections include `stats`, `jp`, `ki`, `ws`. You can also pass `all`, one or more section names, or `bags [bagKey]`. |
| `//ci status` | Capture health per section, and learned travel counts |
| `//ci auto [zone\|login\|jobchange] [on\|off]` | Show or toggle the auto-update switches |
| `//ci set …` / `//ci settings` | Change or list settings (saved to `data/settings.xml`) |
| `//ci path` | Output folder and this character's data folder |
| `//ci checkparam` / `//ci cp` | Take a `/checkparam <me>` snapshot now (see above). Says why when it cannot run yet. |
| `//ci reindex` | Rebuild `manifest.json` and `characters.json` from the files on disk (deletes nothing) |
| `//ci request <stats\|currencies>` | Send the client's own info request once (only with `allow_packet_requests`) |
| `//ci capture <on\|off\|note text>` | One-time layout capture: logs incoming 0x032/0x033/0x034/0x05C menu id and parameter bytes (no NPC id) to `data/_capture/menus-YYYYMMDD.jsonl`. Turns itself off after `capture_minutes`. |
| `//ci maw <add\|remove\|list> [zone]` | Manual Cavernous Maw overrides (present-day zone name or id) |
| `//ci import navrouter` | One-time **read-only** import of NavRouter's Home Point / Survival Guide / maw state (sandboxed load of `addons/navrouter/data/*.lua`). Refused if the file names another character. Never overwrites a live menu capture. |

## Quest and mission names

Quest and mission names in `ci_names.lua` are derived from LandSandBoat (GPL-3.0). Corrections in `ci_name_overrides.lua` are included; that file's header credits FFXIclopedia, BG-Wiki and LandSandBoat. Ids with no name stay `name: null` and the site shows them as "Quest #id" or "Mission #id".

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

## Missions and quests after a late load

The client sends the quest and mission log parts (packet 0x056) only when you zone in. An addon loaded later never sees the earlier parts. CharacterInfo therefore keeps every part it has seen in its own cache, and (when `import_fullstatdump_cache` is on) fills parts it never saw from FullStatDump's cache file. Without either, `missions.json` is `partial` and quests are not rewritten until you zone once.

The data folder is keyed by character name. A rename is not detected automatically.

Fields the game does not send (magic accuracy, magic evasion, magic defense bonus, haste, Store TP: `profile_stats.notProvided`) are never written as values and never shown as zero.
