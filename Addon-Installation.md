# Addon installation

CharacterInfo is a Windower 4 addon that writes one character's data as JSON files for the FFXI Character Info site. Version **0.2.0**, data format "CharacterInfo data spec v0.2" (`schemaVersion "0.2"`). Commands: `//ci` (long form `//characterinfo`).

Third-party addons are not made or supported by the game's publisher.

## Install

1. From the release zip, copy `addon\characterinfo\` into `<Windower>\addons\`.
   In a source checkout the same folder is `characterinfo\` at the repository root.
2. The folder includes `data\settings.xml` with the basic settings. `output_root` is relative to the Windower4 folder, so the default `..\FFXI-Character` means a folder beside Windower4; an absolute path also works. Packet requests are allowed and every section is on. Change those settings only if you need to; see [[Addon-Configuration]].
3. In game: `//lua load characterinfo`. To unload: `//lua unload characterinfo`.
4. Optional autoload: add `lua load characterinfo` to `<Windower>\scripts\init.txt`.
5. When a character logs in, the addon waits `login_delay` (15 seconds), then writes `characters.json` and a `<Name>-data\` folder under `output_root`. The first time, a console window flashes briefly while the folders are created (see [[Addon-Configuration]]). If you are already in game when you load it, the same happens 15 seconds after the load; you can also run `//ci update` after that, or zone once. Then start the site as in [[Installation]].

## What it writes

```
<output_root>\                     default ..\FFXI-Character, relative to the Windower4 folder (a folder beside Windower4)
  characters.json                  index of all characters (other characters' entries are kept)
  <Name>-data\
    manifest.json                  one entry per existing file
    status.json  profile_stats.json  skills.json  equipment.json  merits.json  job_points.json  currencies.json
    weaponskills.json  abilities.json  key_items.json  spells.json  trusts.json  missions.json  quests.json  travel.json
    bags\<bag>.json
    notes\                         created empty by the addon; only the website writes in it
```

- Writes are atomic (a temp file, then a swap).
- UTF-8, LF, sorted keys, 2-space indentation (when `pretty_print` is on).
- The addon does not send anything except the client's own information requests (stats and currencies), and only while `allow_packet_requests` is on. It does not contact the internet.
- It never writes or reads `site\`, other addons' folders, or any file it does not own. It creates `notes\` empty but never writes in it. It deletes only its own `.tmp` / `.old` siblings.
- It never exports passwords, account data, server id, the character's entity id, linkshell, party or friends. The character name is the only identity.

Private caches, which the site never reads, live under the addon's `data\_cache\`. If a cache is lost, travel blocks and weapon-skill samples are rebuilt from the addon's own `travel.json` / `weaponskills.json`.

## Upgrading the addon

Unload it in game, replace `<Windower>\addons\characterinfo\` with the new copy from the zip, and keep the existing `data\` folder if you have changed settings. Then load it again. Details are in [[Updating]].
