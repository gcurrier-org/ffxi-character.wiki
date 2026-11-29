# Addon configuration

Settings live in `<Windower>\addons\characterinfo\data\settings.xml`, under a `<global>` block. Windower's config library can also store an optional per-character block in the same file. The shipped `settings.xml` already has the basic settings. You can edit the file, or change values in game with `//ci set` (which saves them).

`//ci settings` lists the current values. `//ci path` prints the output folder and this character's data folder.

Relative `output_root` values are resolved from the Windower folder. The default `../FFXI-Character` therefore means a sibling of the Windower folder, which is also where you extract the site (see [[Installation]]). You may instead set an absolute path.

Two settings have Lua defaults but may not appear in a fresh `settings.xml` until you change them: `announce_auto_updates` (false) and `import_fullstatdump_cache` (true). They are in effect at those defaults either way.

## Settings and defaults

| Setting | Default | Meaning |
|---|---|---|
| `output_root` | `../FFXI-Character` | Where `characters.json` and `<Name>-data\` are written. Relative to the Windower folder, or absolute. |
| `auto_update_zone` | `true` | Rewrite sections after a zone change. |
| `auto_update_login` | `true` | Rewrite on load (if already logged in) and about 10 seconds after login. |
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
| `debug` | `false` | Extra chat lines. |
| `sections.<name>` | all `true` | Per-section on/off. Section names: `status`, `profile_stats`, `skills`, `equipment`, `merits`, `job_points`, `currencies`, `weaponskills`, `abilities`, `key_items`, `spells`, `trusts`, `missions`, `quests`, `travel`, `bags`. |

A section file is written only once its data exists. For example, `profile_stats.json` appears only after packet 0x061, and `missions.json` / `quests.json` only after 0x056. `currencies.json` and `travel.json` are always written: data never received is `status:"not_received"` with `null` values, never `0` or `[]`.

Outside the Mog House, a Mog House bag (Safe, Storage, Locker, Safe 2) that reads as empty is not written over an existing file.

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

Some fields the game does not send (Accuracy, Evasion, Magic Accuracy, Magic Evasion and the rest of `profile_stats.notProvided`) are shown on the site as "not available", never as zero.
