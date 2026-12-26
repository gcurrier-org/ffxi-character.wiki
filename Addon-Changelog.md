# Addon changelog

CharacterInfo versions, newest first. Install and upgrade steps: [[Addon-Installation]] and [[Updating]].

After an addon update, the site shows the new addon version only once the addon has been reloaded in game (`//lua reload characterinfo`) and a new capture has run (`//ci update`, or the next login or zone change). Site versions: [[Site-Changelog]].

## 0.6.0

- **Porter Moogle Storage Slip decoding (`storage_slips.json`).** Uses Windower 4's built-in `libs/slips.lua` (`slips.get_player_items()`) to decode **Storage Slips 01–33** locally from bag item `extdata` with **zero extra network packets**. Exports owned slips (including owned-but-empty slips) with bag location, slot, item count, and sorted stored item names/IDs, writing `storage_slips.json` and pushing snapshots to `POST /api/ingest/snapshot`. Wrapped in `pcall(require, 'slips')` so a missing library never crashes the addon. Also adds `//ci update slips` (aliases: `slip`, `porter`).
- **Upgrading:** After updating the addon, run `//lua reload characterinfo` in game and capture once (`//ci update`, or the next login or zone change) so the site reflects `0.6.0` and populates Porter Moogle Storage Slip contents.

## 0.5.0

- **Built-in localhost HTTP push (`ci_ingest.lua`).** Uses Windower 4's bundled LuaSocket (`socket.http` + `ltn12`) to push section/bag snapshots to `POST /api/ingest/snapshot` and batched base64-encoded log lines to `POST /api/ingest/log-batch` at `ingest_url` (`http://127.0.0.1:8765` by default; configurable in `settings.xml` along with `ingest_enabled` and `ingest_timeout`).
- **Game-thread stall protection.** Enforces a `0.2 s` socket timeout, batches log pushes (`50` lines or `5 s` instead of one request per line), and trips a `30 s` circuit-breaker backoff whenever the site is unreachable or returns an error. Atomic disk files (`*.json` and `logs\*.log`) remain the durable spool fallback.
- **Zone markers in chat/battle logs.** While `//ci log on` is active, emits `[HH:MM:SS] [CharacterInfo] zone: <Zone Name> (<id>)` when logging turns on and on every `zone change`.
- **Upgrading:** After updating the addon, run `//lua reload characterinfo` in game and capture once (`//ci update`, or the next login or zone change) so the Characters page reflects `0.5.0`.

## 0.4.0

- **Built-in chat/battle log (`//ci log on`).** CharacterInfo can now save the game's chat log itself, so you no longer need to set up Windower's Logger plugin for the site's **Battle Stats** page. Type `//ci log on` once in game (`//ci log off` stops it, `//ci log status` shows the state). It is **off until you switch it on**, and the choice is remembered (setting `chat_log`, see [[Addon-Configuration]]). Each line goes to `<Name>-data\logs\<Name>_YYYY.MM.DD.log` as `[HH:MM:SS] <text>`, with colour and auto-translate codes removed. It follows whichever character is logged in, starts a new file at midnight, skips blocked and empty lines, and does not log in the first `login_delay` seconds after login. It only reads the text the game already shows and sends nothing. The `logs` folder is created the first time a line is written. The log holds chat as shown (tells and linkshell talk too), so keep the folder private; files are only appended to and never deleted by the addon.
- **Job history (`job_history.json`).** The addon now appends your main and sub job (abbreviation, id and level) with the local time to `<Name>-data\job_history.json`: once when the login window ends (`login`) and whenever you change job (`job_change`). The site's **Battle Stats** page uses it to credit each past fight to the job you were on at that time. See [[Site-Changelog]] (site 0.10.0).
- **No duplicate noise.** The first entry of a new or empty file is always written. After that, an entry is added only when the main or sub job changed, so logging in with the same jobs, or levelling up, adds nothing. Entries are only ever appended; earlier entries are kept as they are, and a file the addon cannot read is left untouched.
- **Read-only.** The history comes from Windower's own player data and the `job change` event; nothing is sent to the game. It is written with the same atomic writer as the other files and is not listed in `manifest.json`.
- **Includes 0.3.1.** 0.4.0 ships together with the 0.3.1 login bag-readiness fix, so upgrading from 0.3.0 or 0.3.1 needs nothing else: use the release zip (or let the start script sync the addon files).
- **To get the history:** `//lua reload characterinfo`, then run a capture (`//ci update`, or just zone once). The history starts at that first entry; fights logged before it use the main job from `status.json`.

## 0.3.1

- **Mog Case no longer saved empty at login.** At login the game sends each bag's contents shortly after the character appears. Before 0.3.1 an `Everywhere` bag (Mog Case, Sack, Satchel, Wardrobes) could be read before it had arrived and `bags/case.json` was overwritten with `used: 0` and no items until a later capture.
- The addon now reads the game's incoming **Inventory Finish** packet (`0x01D`, read only; nothing is sent) and writes a bag only once the game reports it finished loading. Until then the existing file stays as it is, and the bag is written automatically as soon as it finishes; there is no need to open the inventory menu.
- A bag that has finished loading and really is empty is still written as empty (`used: 0, items: []`). Every bag and slot is still written literally. A manual `//ci update` writes a not-yet-confirmed bag only when it holds items. The Mog House rule (Safe, Storage, Locker etc. read empty outside the Mog House keep their file) is unchanged.
- **To get the fix:** `//lua reload characterinfo`. No site update needed (site 0.9.0).

## 0.3.0

- **Alter Ego Points (`alter_ego_points.json`).** Passively decodes incoming zoning packet `0x08E` (104 bytes, read-only) into unspent points (`/ 1000` cap), total spent, and all 11 upgrade levels (Max HP, Max MP, STR, DEX, VIT, AGI, INT, MND, CHR, Combat Skills, Magic Skills) with bonuses and next-level costs. Checks key item `3361` (Cipher Bracelet) for unlock state.
- **Celestite equipment (`celestite.json`).** Passively decodes incoming zoning packet `0x08F` (176 bytes, read-only) into registered/owned Celestite items and the 6 combat-type equipment sets (Tank, Melee Fighter, Ranged Fighter, Offensive Caster, Healer, Support) with slot levels and equipped Celestite. Checks key item `3375` (Celestite Case) for unlock state.
- **Read-only & safe stale handling.** The addon never sends or injects any outgoing packet for these sections. Last captured values are preserved across reloads and marked stale until a fresh `0x08E`/`0x08F` arrives on login or zone change; if never captured yet, a clean status message is written.
- **To get the new sections:** `//lua reload characterinfo`, then zone once.

## 0.2.4

- **Craft ranks.** The addon now reads the game's incoming skills packet (0x062) for each craft's rank and whether skill-ups have stopped until the rank test. `skills.json` gains `rank`, `rankName` and `capped` on the crafting skills and a `craftRanks` line saying where they came from. Read only: the addon never sends or asks for this packet.
- The fields are left out (not zero) until the packet has been seen, and the last good values are kept across reloads. The Recipes page (site 0.8.2) shows the rank and the rank cap; a `skills.json` from 0.2.3 still works and simply shows no rank.
- **To get the new fields:** `//lua reload characterinfo`, then a fresh capture (`//ci update`, login or zone change). The fields appear once the client has received a 0x062 packet; the addon also takes the last one the client already holds when it loads.

## 0.2.3

- **Waiting for the game's answer.** `//ci update` now waits until the stats and currency answers have arrived (at most `request_timeout_seconds`, default 6) instead of a fixed 2 seconds. Slow answers no longer trigger a warning.
- **Plain wording when there is no answer.** The old `not fully updated - currencies: no reply from server (last known values used)` is replaced by `currencies: kept values from 4 Dec 23:39 (no reply this time)`. The date is when the kept values were last received. See [[Addon-Configuration#when-the-game-does-not-answer]].
- **`stale` in the manifest.** A `currencies` or `profile_stats` section whose request was not answered is written with status `stale` (not `ok`), and `currencies.json` `updatedAt` is the last-received time. It becomes `ok` again when the answer arrives.
- **Capture times.** Packets taken from Windower's last-received list when the addon loads keep their saved capture time when the bytes are unchanged.
- New setting `request_timeout_seconds`. `request_wait_seconds` now applies to automatic updates only.

## 0.2.2

- **Completed missions for every storyline.** Chains of Promathia, A Crystalline Prophecy, A Moogle Kupo d'Etat, A Shantotto Ascension, Seekers of Adoulin and Rhapsodies of Vana'diel now get `completed[]` entries in `missions.json`, worked out from the current mission in the game's own story order (`source: "derived-from-current"`). Entries from the game's completed lists are marked `source: "packet-0x056"`. Bastok and Windurst stay empty when the game's list is empty. See [[Addon-Configuration#completed-missions]].
- **Visited zones.** `travel.json` `visitedZones.zoneIds` now lists the zone ids. An all-zero table is reported as not received. The `visited_zones_verified` setting is no longer used. See [[Addon-Configuration#visited-zones]].
- **Job point ranks.** A write that sees spent job points but all ranks at 0 no longer wipes the ranks already saved for that job (`categoriesStatus`), and `job_points.json` is written again when the ranks arrive. See [[Addon-Configuration#job-point-ranks]].
- New file `ci_mission_order.lua` (generated by `tools/datnames` with the names).

## 0.2.1

- Quest and mission names come from the game's own title tables (`tools/datnames`).
- Spell list: a list whose first entry is an unlearned spell is no longer read as empty, and an empty or much smaller spell list does not overwrite the saved one.
