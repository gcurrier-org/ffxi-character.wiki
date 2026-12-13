# Addon installation

CharacterInfo is a Windower 4 addon that writes one character's data as JSON files for the FFXI Character Info site. Version **0.2.4**, data format "CharacterInfo data spec v0.2" (`schemaVersion "0.2"`). Commands: `//ci` (long form `//characterinfo`).

Third-party addons are not made or supported by the game's publisher.

## Install

1. From the release zip, copy `addon\characterinfo\` into `<Windower>\addons\`.
   In a source checkout the same folder is `characterinfo\` at the repository root.
2. The folder includes `data\settings.xml` with the basic settings. `output_root` is relative to the Windower4 folder, so the default `..\FFXI-Character` means a folder beside Windower4; an absolute path also works. Packet requests are allowed and every section is on. Change those settings only if you need to; see [[Addon-Configuration]].
3. In game: `//lua load characterinfo`. To unload: `//lua unload characterinfo`.
4. Optional autoload: add `lua load characterinfo` to `<Windower>\scripts\init.txt`.
5. When a character logs in, the addon waits `login_delay` (15 seconds), then writes `characters.json` and a `<Name>-data\` folder under `output_root`. The first time, a console window flashes briefly while the folders are created (see [[Addon-Configuration]]). If you are already in game when you load it, the same happens 15 seconds after the load; you can also run `//ci update` after that, or zone once. Then start the site as in [[Installation]].

## Automatic sync at start

After the first install you do not have to copy the addon again. Each time you run `start-site.bat` (or `start-site.ps1`), the start script first runs a small PowerShell script, `sync-characterinfo.ps1`, that keeps Windower's copy of the addon in step with the copy that came with the site (`addon\characterinfo\` in the release zip).

- **What it compares.** The addon's code files: the `.lua` files, plus `README.md` when the folder has one (the release zip has none, so only the `.lua` files count there). It hashes each file with SHA-256 and compares one overall fingerprint of the shipped files with the same files in the installed copy. A file missing from the installed copy counts as different.
- **When they match.** It prints `CharacterInfo up to date (<version>)` and writes nothing.
- **When they differ.** It copies only those shipped files over the installed ones, and prints `CharacterInfo updated to <version>. If you're in game, run //lua reload characterinfo.` The version is read from `characterinfo.lua`. The addon in game keeps running its old code until you reload it. The site shows the new addon version (Home page, "Addon version") only once the addon has been reloaded (`//lua reload characterinfo`) and a new capture has run (`//ci update`, or the next login or zone change).
- **What it never touches.** `data\settings.xml` (your settings), anything else in `data\`, and anything the addon writes. It makes no backup and deletes nothing.
- **When it cannot work.** If the Windower addons folder is not there, it says so (for example `Windower addons folder not found: ...`) and skips. If the addons folder exists but has no `characterinfo` folder yet, it says the addon is not installed there and skips; do the one-time install above. Any other problem prints a single `CharacterInfo sync skipped: ...` line. The site starts in every case.

**Where Windower is.** The script looks, in this order, at:

1. the environment variable `FFXI_CHARACTERINFO_DIR`, set to the full path of the installed `characterinfo` folder (for example `D:\Games\Windower4\addons\characterinfo`);
2. the first line that is not empty and does not start with `#` in a text file named `characterinfo-path.txt`, next to `start-site.bat`, holding that same path;
3. the default: `Windower4\addons\characterinfo` next to the `FFXI-Character` folder, which is where the folder layout in [[Installation]] puts it.

In a source checkout, `site\start-site.bat` runs the same script from `packaging\` against the checkout's `characterinfo\` folder; there, `site\..\..\Windower4` is only a default, so setting one of the two options above is usually needed.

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

- `skills.json` (since 0.2.4): the crafting skills (Fishing to Synergy) can also carry `rank` (0–10), `rankName` (Amateur … Expert) and `capped` (`true` when skill-ups have stopped until the rank test), plus a top-level `craftRanks` with where and when they were read (the game's incoming 0x062 packet). They appear only after `//lua reload characterinfo` and a fresh capture; until then they are left out, and the Recipes page shows no rank.
- Writes are atomic (a temp file, then a swap).
- UTF-8, LF, sorted keys, 2-space indentation (when `pretty_print` is on).
- The addon does not send anything except the client's own information requests (stats and currencies), and only while `allow_packet_requests` is on. It does not contact the internet.
- It never writes or reads `site\`, other addons' folders, or any file it does not own. It creates `notes\` empty but never writes in it. It deletes only its own `.tmp` / `.old` siblings.
- It never exports passwords, account data, server id, the character's entity id, linkshell, party or friends. The character name is the only identity.

Private caches, which the site never reads, live under the addon's `data\_cache\`. If a cache is lost, travel blocks and weapon-skill samples are rebuilt from the addon's own `travel.json` / `weaponskills.json`.

## Upgrading the addon

With the automatic sync above, starting the new site is enough: the start script copies the new addon files into Windower and tells you to run `//lua reload characterinfo` if you are in game. You can still do it by hand: unload the addon, replace `<Windower>\addons\characterinfo\` with the new copy from the zip, keep the existing `data\` folder if you have changed settings, and load it again. Details are in [[Updating]]. What changed in each version: [[Addon-Changelog]].
