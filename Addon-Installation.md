# Addon installation

**CharacterInfo** is a Windower 4 addon (current version **0.5.0**, data format `schemaVersion "0.2"`) that captures one character's live data for the FFXI Character Info site, writes durable local JSON and optional chat/battle log spool files, and pushes snapshots and batched log lines directly to the local site server on `http://127.0.0.1:8765`. Commands: `//ci` (long form `//characterinfo`).

Third-party addons are not made or supported by the game's publisher.

## Install

1. From the release zip, copy `addon\characterinfo\` into `<Windower>\addons\`.
   In a source checkout the same folder is `characterinfo\` at the repository root.
2. The folder includes `data\settings.xml` with the default settings:
   - `output_root` defaults to `../FFXI-Character` (relative to `Windower4`, so a sibling folder; an absolute path also works).
   - `ingest_enabled` defaults to `true`, pushing to `http://127.0.0.1:8765` with a `0.2`-second socket timeout, `50`-line / `5`-second log batching, and a `30`-second circuit-breaker backoff if the site is not running (falling back seamlessly to disk files so the game never stalls and zero data is lost).
   - `chat_log` defaults to `false` (enable in game with `//ci log on` if you want Battle Stats logging).
   - Packet requests are allowed and every section is enabled. Change settings only if needed; see [[Addon-Configuration]].
3. In game: `//lua load characterinfo`. To unload: `//lua unload characterinfo`.
4. Optional autoload: add `lua load characterinfo` to `<Windower>\scripts\init.txt`.
5. When a character logs in, the addon waits `login_delay` (15 seconds), then writes `characters.json` and `<Name>-data\` under `output_root` and pushes snapshots to the site if it is running. The first time a character's folders are created, a console window flashes briefly (see [[Addon-Configuration]]). If you are already in game when you load it, the same happens 15 seconds after load; you can also run `//ci update` after that, or zone once. Then start the site as in [[Installation]].

## Automatic sync at start

After the first install you do not have to copy the addon again. Each time you run `start-site.bat` (or `start-site.ps1`), the start script first runs `sync-characterinfo.ps1` to keep Windower's copy of the addon in step with `addon\characterinfo\`.

- **What it compares:** The addon's code files (`.lua` files, plus `README.md` when present). It hashes each file with SHA-256 and compares the overall fingerprint against the installed copy. A missing file counts as different.
- **When they match:** Prints `CharacterInfo up to date (<version>)` and writes nothing. For site-only upgrades (such as site `1.0.0 -> 1.1.0` while already on CharacterInfo `0.5.0`), **no in-game reload is needed**.
- **When they differ:** Copies only the shipped code files over the installed ones and prints `CharacterInfo updated to <version>. If you're in game, run //lua reload characterinfo.` The addon in game keeps running its old code until you reload it (`//lua reload characterinfo`) and run a capture (`//ci update`, or the next login or zone change).
- **What it never touches:** `data\settings.xml`, anything else in `data\`, and anything the addon writes. It makes no backup and deletes nothing.
- **When it cannot work:** If the Windower addons folder is missing or has no `characterinfo` folder yet, it prints a single status line and skips. The site starts in every case.

**Where Windower is.** The script looks, in this order, at:

1. the environment variable `FFXI_CHARACTERINFO_DIR`, set to the full path of the installed `characterinfo` folder (for example `D:\Games\Windower4\addons\characterinfo`);
2. the first non-empty, non-`#` line in `characterinfo-path.txt` next to `start-site.bat`, holding that same path;
3. the default: `Windower4\addons\characterinfo` next to the `FFXI-Character` folder, matching the layout in [[Installation]].

## Upgrading manually

If you do not use the automatic sync, copy the new `.lua` files from `addon\characterinfo\` over `<Windower>\addons\characterinfo\`, keeping your existing `data\settings.xml`, then run `//lua reload characterinfo` in game.

## Read-only guarantee

- Does not automate gameplay, movement, combat, or input.
- Writes only local spool files under `output_root` and pushes snapshots/log lines only to `127.0.0.1` (loopback).
- With `allow_packet_requests` enabled (default), sends only the same passive status/currency info requests the client sends when opening those menus (0x061, 0x10F, 0x115), and with `auto_checkparam` enabled, runs the standard `/checkparam <me>` text command after login/job change.
