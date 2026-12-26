# Site changelog

FFXI Character Info site versions, newest first. Addon versions: [[Addon-Changelog]]. Upgrade steps: [[Updating]].

After an addon update, the site shows the new addon version only once the addon has been reloaded in game (`//lua reload characterinfo`) and a new capture has run (`//ci update`, or the next login or zone change).

## 1.5.0

- **Paired with CharacterInfo `0.6.0`.** Reload the addon in game (`//lua reload characterinfo`) and run a capture (`//ci update`) to populate Porter Moogle Storage Slips; older `0.5.0` databases continue working cleanly with a reload notice.
- **NPC Storage Reference (Stats -> Currencies):** Added an offline reference section beneath the three currency columns (`site/web/ref/npc_storage.json`) listing 14 retail Final Fantasy XI storage NPC entries with **Who**, **Where** (zone, in-game region from Windower `res/regions.lua`, and grid coordinate), **What they store**, and **What they do with it**: Shami, Ephemeral Moogles, Monisette, Sagheera (noting regular Beastcoins have no storage NPC), Divainy-Gamainy, Oseem, Records of Eminence NPCs (Copper A.M.A.N. Vouchers), Greyson (Silver A.M.A.N. Vouchers), Voidwatch Officers, Joachim, Lola, Lorissa, Porter Moogles (Storage Slips 01–33), and a Nomad Moogle remote Mog House access clarification. Where `CharacterInfo` tracks stored counts in `currencies.json`, the character's current stored totals appear directly alongside each entry.
- **Viewport-fitted Currencies layout:** On desktop viewports (`>= 960px`), **Stats -> Currencies** fits within the browser window without outer window vertical scrolling; each of the three currency columns and the NPC Storage Reference table scroll independently inside their own containers with sticky column headers. Switching to any other Stats tab restores standard tab layout cleanly.
- **Porter Moogle Storage Slips (Stats -> Currencies & Inventories):** Displays live stored counts and a searchable expandable item list in the Porter Moogle row on **Stats -> Currencies**, and adds a **Porter Slips** tab plus cross-bag global search over all stored slip items on **Inventories** (backed by `GET /api/character/<key>/storage_slips`).
- **Battle Stats DB-first controls (site 1.5.0):** Removed the log-file picker and the manual **Upload .log file** and **Import pending logs** buttons, because battle logs are already ingested into SQLite. Optional **From** / **To** date filters (inclusive local log dates, empty by default for all stored fights) narrow the summary, Q1, Q2 and encounter list together, and **Clear dates** appears when either date is set. **Clear archived logs** remains as storage maintenance; archived `.log` files are no longer read once ingested, so clearing them frees disk space without losing Battle Stats data.
- **Trust Lineup Save-as-Script filename fix:** Entering an already-prefixed name (such as `scratcht-rdm-htm2`, `scratcht-rdm-htm2.txt`, or `SCRATCHT-RDM-htm2`) in the Custom Lineup Builder slug field no longer double-prepends `<char>-<job>-`; both client preview and `POST /api/scripts/save` normalize it to `scratcht-rdm-htm2.txt` and display the exact resolved filename on save.

## 1.4.1

- **Site only.** The CharacterInfo addon stays **0.5.0**. If the addon is already `0.5.0`, no addon reload is needed.
- **Battle Stats mid-battlefield grouping for ★One to Be Feared.** When chat logging is turned on after the party has already entered ★One to Be Feared, the `Entering the battlefield for ...` line is missing. Omega and Ultima were then stored as two separate named-enemy fights, even though the log still ends with `Battlefield clear time:`. When a `Battlefield clear time:` line arrives and no battlefield name is known, the zone is Sealion's Den or was not recorded, both fights share that zone, neither fight has a battlefield name, and the last two fights are an Omega-only fight followed by an Ultima-only fight, they are now grouped as one ★One to Be Feared battlefield fight. This fixes the runs of 2026-12-22 and 2026-12-25 where logging began after entering. Runs that logged the entry banner, runs without a clear time, runs in the reversed order, other zones and other enemies are unchanged. (★One to Be Feared is fought in Sealion's Den against Omega and Ultima: [★One to be Feared on FFXIclopedia](https://ffxiclopedia.fandom.com/wiki/%E2%98%85One_to_be_Feared).)
- **Automatic fight rebuild.** The first Battle Stats read after each server start rebuilds the derived fights of every stored log once, so runs already saved by an earlier site version are regrouped. The raw stored log lines (`log_events`) are not changed, and no re-import is needed.
- **Log lines from 2026-12-25.** The raw `log_events` table keeps both the live-pushed copy and the file-imported copy of these lines. Battle Stats reads the canonical sequence, which keeps each of those lines once and keeps the game's three `Battlefield clear time:` lines. No deduplication change was needed.
- **Documentation:** Updated the root `README.md`, [[Site-Usage]] (Battle Stats section), [[Home]], [[Final-Fantasy-XI-Character-Info]] and this changelog for 1.4.1. No new screenshot was needed because the page layout did not change. `characterinfo/README.md` needed no change.

## 1.4.0

- **Site only.** The CharacterInfo addon stays **0.5.0**. If the addon is already `0.5.0`, no addon reload is needed.
- **Custom Lineup Builder (Trusts -> Lineups).** A new panel lets you build, preview, save, edit, delete and export your own 5-trust lineups. The party list mirrors the in-game party order: a pinned **You** slot at the top (Party slot 1, which never uses a trust slot) with a **Your role** selector offering all 6 combat roles (`Tank`, `Melee`, `Ranged`, `Offensive Caster / Magic`, `Healer`, `Support`), followed by 5 trust slots in summon order (`1st` first called to `5th` last called). Each slot has a role-grouped dropdown of your learned trusts; a trust already chosen in another slot is shown as `(already picked)` and cannot be chosen again. Up/Down buttons move a trust earlier or later in the summon order.
- **Live radar and compare overlay.** The builder shows the same 6-axis radar, **Synergy** badge and optional **Show Ascension / Celestite** teal layer as the lineup cards, redrawn as you change slots or your role. **Compare overlay** draws any filtered Windower script, generated lineup or saved custom lineup as a dashed outline on the builder's radar.
- **Saved drafts in SQLite.** **Save draft** (or **Update draft** when editing) stores the lineup in the character's database (`custom_lineups` table). Existing databases are migrated to schema version 2 automatically; nothing else in them changes. Saved lineups are listed under **Saved custom lineups**, each with **Edit**, **Overlay** and **Delete**.
- **Save as script.** **Save as script** writes `<character>-<job>-<slug>.txt` to the saved Windower scripts folder in the usual format (`input /ma "<Trust>" <me>` lines with `wait 6` between them, no trailing `wait 6`, UTF-8 without BOM, LF line endings). The file is written atomically. The character, job (one of the 22 three-letter job abbreviations), slug and the 5 distinct trusts are validated, and paths outside the folder are refused. If the file already exists, the site asks `Overwrite it?` in the page before replacing it. **Copy script** copies the same text to the clipboard.
- **Battle Stats Q2 reframed as lineup results.** Q2 is now **Lineup results vs. `<mob>`**, placed under Q1's Enemy selector and following that enemy. It reports recorded results only: fights, kills, median and average seconds per kill, damage taken per kill, deaths, and a collapsible **Who did what** table per lineup. It uses timestamped fights only and shows how many fights without timestamps were skipped; only when none of the enemy's fights has timestamps does it fall back to battle events per kill. With one recorded lineup it says `Only 1 lineup recorded against this enemy — nothing to compare yet.`; with two or more it compares them strictly as history (for example `In your logs, X had a median kill time 8s faster than Y across N fights`). A link opens the Trusts page for theoretical lineup planning.
- **Battle Stats Q1 x-axis labels.** The synced timeline now spaces its tick labels at a uniform stride, so evenly spaced labels such as `0:20` on 5s bins are no longer skipped (`0:00, 0:10, 0:20, 0:30, 0:40, 0:50, 1:00, 1:10`).
- **Documentation:** Updated the root `README.md`, [[Site-Usage]] (Lineups and Battle Stats sections, with three new screenshots) and this changelog for 1.4.0. `characterinfo/README.md` needed no change.

## 1.3.2

- **Site only.** The CharacterInfo addon stays **0.5.0**. If the addon is already `0.5.0`, no addon reload is needed.
- **Battle Stats log deduplication.** CharacterInfo pushes each log line live (`POST /api/ingest/log-batch`) and also writes it to `<Name>-data/logs/<Name>_YYYY.MM.DD.log`. Battle Stats reads import a pending log file without archiving it, so the same lines were stored a second time under different line numbers. Ordering by line number then interleaved the two copies: timestamps went backwards, several kills were merged into one long fight, and stray one-event fragments appeared. Battle Stats now reads each log once, in log order, by aligning the live-pushed copy with the file-imported copy. Lines only one copy has are kept, and identical repeated lines inside one copy (same-second multi-hits, repeated NPC lines) stay repeated.
- **Automatic repair.** Databases that already contain the doubled lines are repaired automatically the first time Battle Stats reads them: the derived fights are rebuilt and the stored line count is corrected. The raw stored lines are left in place, and no re-import is needed.
- **Archive metadata.** When a day's log is archived and the addon starts a new file with the same name (archived as `<name> (2).log`), the recorded size no longer drops to the size of that small later file, and the recorded archive name stays the first archived file.
- **Encounter filter note.** Logs that never recorded a zone (for example a log started mid-session, before any `=== Area: ... ===` or `[CharacterInfo] zone:` line) are listed as "Zone not recorded in the log". Choosing an area therefore leaves those fights out; choose **All** encounters to include them.
- **Documentation:** Updated the root `README.md`, [[Site-Usage]] (Battle Stats section) and this changelog for 1.3.2. No new screenshot was needed for this data fix. `characterinfo/README.md` needed no change.

## 1.3.1

- **Site only.** The CharacterInfo addon stays **0.5.0**. If the addon is already `0.5.0`, no addon reload is needed.
- **Compare script picker filter.** **Compare script** on **Trusts -> Lineups** now lists only the active character's trust scripts, named `<character>-<job>-<situation>[-n].txt` in lowercase, where `<character>` is the active character and `<job>` is one of the 22 three-letter FFXI job abbreviations (`war`, `mnk`, `whm`, `blm`, `rdm`, `thf`, `pld`, `drk`, `bst`, `brd`, `rng`, `sam`, `nin`, `drg`, `smn`, `blu`, `cor`, `pup`, `dnc`, `sch`, `geo`, `run`). Scripts for every job of that character stay selectable, whatever the current main job. Other characters' scripts are not listed.
- **Trust-summon content check.** A file whose name matches but that contains no `input /ma "<Trust>" <me>` trust-summon line (for example an equipset script saved under a trust-style name) is not listed, and `/api/scripts/file` refuses it. The folder itself is not changed.
- **Ignored note.** The note beside the list now reads `N files ignored (not a trust script for this character)`. It counts non-standard names, other characters' scripts, and matching names without a trust-summon line. If the script chosen for comparison is no longer listed, the Compare script card and the overlay are cleared.
- **Documentation:** Updated the root `README.md`, [[Site-Usage]] (Lineups section) and this changelog for 1.3.1. The Trusts Lineups screenshots from 1.3.0 are unchanged. `characterinfo/README.md` needed no change.

## 1.3.0

- **Site only.** The CharacterInfo addon stays **0.5.0**. If the addon is already `0.5.0`, no addon reload is needed.
- **Lineup radar charts.** Every generated trust lineup card on **Trusts -> Lineups** now shows a shared `0–100` 6-axis radar: **Survival**, **Healing**, **Buffs** (duplicate buffs such as a second Haste II are not counted twice), **Physical**, **Magic / MB** and **Utility**. Swapping a trust in a lineup, or undoing a swap, redraws that card's radar at once.
- **Synergy badge.** Each lineup card and the Compare script card shows a **Synergy** badge listing documented trust pairs, skillchain-to-magic-burst (SC→MB) chains and job reactions.
- **Ascension / Celestite layer.** The **Show Ascension / Celestite layer** toggle (on when Ascension data is captured) adds a teal layer showing the relative progress of the lineup's Alter Ego Point and Celestite boosts, as a share of the maximum possible boost for the lineup's roles. Boosts are mapped to the axis they affect: a Healer's `Celestite (M. Def.)` counts toward Survival, `Combat Skills +0` adds `0`, and non-combat `Special` trusts such as Star Sibyl get no Celestite. `Fervor` and `Conceal` appear only as badges. When Ascension data is missing or locked, the radar shows the base layer only.
- **Windower scripts folder and Compare script card.** Enter the folder that holds your Windower trust scripts and choose **Save folder**; the folder is stored as `scriptsDir` in `config.json`. Only files named `<character>-<mainjob>-<situation>[-n].txt` (lowercase letters, digits and hyphens) are listed in **Compare script**; other `.txt` files are counted as ignored. The chosen script's `input /ma "<Trust>" <me>` lines are scored with the same radar as the generated lineups, and unrecognized or unlearned trusts are flagged. The endpoints are local-only (`127.0.0.1`), reject paths outside the folder and symbolic links, and read files up to `64 KB`.
- **Overlay script on lineups.** This toggle draws the selected script as a dashed blue outline on every lineup card's radar, so a saved script can be compared with the suggestions at a glance.
- **Documentation:** Updated the root `README.md`, [[Site-Usage]] (Lineups section and two Trusts Lineups screenshots) and this changelog for 1.3.0. `characterinfo/README.md` needed no change.

## 1.2.0

- **Site only.** The CharacterInfo addon stays **0.5.0**. If the addon is already `0.5.0`, no addon reload is needed.
- **Battle Stats Q1: per-mob synced fight timeline.** Q1 now aligns every timestamped fight against the selected enemy to elapsed fight time, starting at `t = 0:00` from the first combat event involving that enemy. Multi-enemy battlefields are split per enemy. Fights without timestamps are skipped and counted.
- **Adaptive bins averaged by active fights.** Bin widths adapt to the longest included fight (`5s` up to `2m`, `15s` for `2–5m`, `20s` for `5–10m`, `30s` over `10m`). Each bin is averaged by `active_fights(t)`, shown as a dashed **Active fights n(t)** curve.
- **Damage layers and markers.** Party damage is stacked as **Physical**, **Magical**, **Additional Effect** and **Skillchain** above a mirrored **Enemy damage dealt** series. Cyan diamonds mark **Magic Burst** events and lavender circles mark **Skillchain** events. Summary chips and a hover readout give the fight counts, durations and bin values.
- **Aligned DoT uptime strip.** Shows, per tracked DoT and bin, the share of active fights in which the DoT was up, from the cast or infliction line to the wear-off, disappears or defeat line. Periodic tick damage is never made up.
- **Exclude short kills.** A filter leaves out fights shorter than `10s`, `15s`, `20s`, `30s` or `60s`.
- **Magic Burst target fix.** `classify_log_line()` strips the `"Magic Burst! "` and `"The "` prefixes from spell targets, so Magic Burst lines are credited to the correct enemy and flagged as Magic Bursts. Existing SQLite rows are normalized when they are read; the database is not changed.
- **Scope.** Q3–Q5 of Battle Stats remain absent.
- **Documentation:** Updated the root `README.md`, [[Site-Usage]] (Battle Stats section and two Battle Stats Q1 screenshots) and this changelog for 1.2.0. `characterinfo/README.md` needed no change.

## 1.1.1

- **Site only.** The CharacterInfo addon stays **0.5.0**. If the addon is already `0.5.0`, no addon reload is needed.
- **3-layer attribute breakdown.** In the game's profile packet (`0x061`), the points from attribute merits are included in `attributes.<stat>.base`. The Characters page Attribute radar chart and the Stats -> Character Stats Attributes stacked column chart now split each attribute into **Job base** (`base - merit`), **Merits** (attribute merit points) and **Gear / effects** (`added`). Job base + Merits + Gear / effects always equals the displayed total; if the merits section is missing, the merit layer is 0.
- **Characters page.** The Attribute radar chart draws three overlaid polygons (inner to outer: Job base, Job base + Merits, total with Gear / effects) in 50-point rings. The page checks `GET /api/character/<key>/sections` before reading `GET /api/character/<key>/merits`, so a character without a merits snapshot causes no 404.
- **Stats -> Character Stats.** The Attributes stacked column chart shows Job base, Merits and Gear / effects as three stacked segments, with the breakdown under each bar.
- **Wording cleanup.** The page footer now says "local SQLite database view of CharacterInfo data"; the `char_db.py` module docstring and the `--data-root` / `--char-db` `--help` texts describe the per-character databases.
- **Documentation:** Updated the root `README.md` for 1.1.1. `characterinfo/README.md` needed no change.

## 1.1.0

- **Site only.** The CharacterInfo addon stays **0.5.0**. If the addon is already `0.5.0`, no addon reload is needed. Only when upgrading the addon from a version older than `0.5.0`, reload it in game (`//lua reload characterinfo`) and run a capture.
- **One SQLite database per character (`<Name>-data/<Name>.db`).** Replaces the shared `character_data.db` from 1.0.0. Each character's snapshots, history, ingested logs and battle stats live in its own database (WAL mode, `foreign_keys=ON`). On first startup, a legacy `character_data.db` is migrated into the per-character databases with row-count verification and left untouched as a backup.
- **The site reads character data only from the database.** Every page reads through `GET /api/characters`, `GET /api/character/<key>/sections` and `GET /api/character/<key>/<section>`, and live refresh polls database revisions through `GET /api/version/<key>`. The JSON files and addon pushes are only imported into the database. Notes stay plain files under `<Name>-data/notes/`, served through `/api/notes/<key>/...`. Static game reference data stays read-only under `site/web/ref/`.
- **Characters page.** Shows the active (most recently updated) character beside a 7-axis inline SVG Attribute radar chart (`STR`, `DEX`, `VIT`, `AGI`, `INT`, `MND`, `CHR`) with job base and base + gear/effects overlaid, in 50-point rings. A compact character switcher appears only when more than one character database exists.
- **Stats page, new tab order:** Character Stats, Trust Ascension, Spells, Equipment, Merits & JP, Currencies.
  - **Character Stats** merges the old Attributes & combat and Skills tabs: the Status strip plus a 2x2 grid of vertical SVG column charts (Attributes stacked base + gear/effects, Combat Skills `0-600`, Magic Skills `0-450`, Crafting Skills `0-110`). The Combat / `/checkparam` card and the compact Alter Ego Points card are no longer shown (the data stays in the database). The dashed cap lines on the Skills charts have no floating value label; each chart's subtitle names its cap, and hovering the dashed line shows the same text.
  - **Trust Ascension** moved from the Trusts page to its own Stats tab: an 11-bar Alter Ego Points column chart (`0-60`), summary figures, the upgrade detail table, and Registered Celestite with the six combat-type sets.
  - **Merits & JP:** a category-grouped, color-coded Merit Points column chart (`0-15`), with Job Group 1 and 2 filtered to the current main job and an `Invested only` / `Show all` toggle, plus the current main job's 10-category Job Points column chart (`0-20`). Merit categories come from the new static `site/web/ref/merit_points.json` (296 records generated offline by `site/tools/build_merit_points_ref.py`).
  - **Spells, Equipment and Currencies** are unchanged.
- **Documentation:** Updated both root `README.md` and `characterinfo/README.md` for the 1.1.0 architecture and UI.

## 1.0.0

- **Shared SQLite character database (`character_data.db`).** Separate from the static read-only recipe/reference database (`web/ref/ref.db`). Stores character registry, current snapshots + append-only history for all 19 sections and 18 `bag:<name>` bags, **every** chat/battle log line (`log_events`, never dropping non-battle lines), and deterministically rebuildable combat tables (`fights`, `fight_participants`, `fight_enemies`). Runs in WAL mode with versioned migrations (`schema_version`).
- **Localhost HTTP ingest & log archiving (`127.0.0.1` only).**
  - New endpoints: `POST /api/ingest/snapshot`, `POST /api/ingest/log-batch` (UTF-8 and base64 Shift-JIS safe, idempotent dedup), and `POST /api/ingest/import-logs` (also runs automatically on startup).
  - Existing `<Name>-data/*.json` and `logs/*.log` files import idempotently into SQLite. Successfully committed `.log` files move to `<Name>-data/logs/archive/` (never overwritten, never auto-deleted).
  - Added `GET /api/logs/archive` and `Clear archived logs` (`POST /api/logs/archive/clear` / `DELETE /api/logs/archive`), which deletes only `.log` files strictly inside `logs/archive/` after explicit inline confirmation while preserving all database records.
- **Battle Stats redesign & parser fixes.**
  - Focused on **Q1** (fight intensity curve) and **Q2** (trust lineup synergy); Q3, Q4, and Q5 removed from display.
  - Added an **Archived logs** strip showing archived file count and total size with **Import pending logs** and **Clear archived logs**.
  - Fixed DoT defeat lines (`"<target> falls to the ground."`), pet-despawn chain-kill separation (e.g. `Eschan Il'aern's Spirit`), contiguous-session trust lineup continuity across short consecutive kills, trust vs. player job separation in by-job rollups, and `[CharacterInfo] zone: <Zone Name> (<id>)` marker support.
- **Stats → Skills column bar graphs.** Replaced the 3-column skill tables with stacked full-width vertical SVG column bar graphs for **Combat**, **Magic**, and **Crafting (Synthesis)** skills. Includes numeric value labels above every bar, angled readable X-axis labels, tooltips, clean baseline rendering for zero-level skills, and BG-Wiki verified Y-axis reference caps (`424` Lv 99 A+ base cap for Combat/Magic, auto-extended for iLvl 119 gear/merits; `110` Expert cap with `70` sub-craft cap reference line for Crafting). Zero external CDNs.
- **Ships with CharacterInfo 0.5.0.** See [[Addon-Changelog]] for addon updates. After updating, reload in game (`//lua reload characterinfo`) and run a capture (`//ci update`, login, or zone change) so the Characters page reflects `0.5.0`.
## 0.10.1

- **Battle Stats trust and enemy-damage fixes.** Site only; the CharacterInfo addon stays **0.4.0** (no reload needed).
  - **Combat-log trust names.** Recognises trusts whose combat-log name differs from the Trust spell name (`AAEV`/`ArkEV`, `AAHM`/`ArkHM`, `AATT`/`ArkTT`, `AAMR`/`ArkMR`, `AAGK`/`ArkGK`, `I. Shield (UC)`/`InvincibleShld`, `Jakoh (UC)`/`JakohWahcondalo`), plus the 13 `II`, `[S]` and `(UC)` trusts printed under their base name (resolved from the summon line when present). Damage enemies deal to those trusts—including every target of an area attack—is now counted as damage taken instead of dropping them or misclassifying them as enemies.
  - **Ranged and ability-only trusts.** Prescan now collects actors and targets from ranged attacks, `uses` / `uses-miss` abilities, casts, readies, crits, parries, counters, spikes and follow-up lines, so trusts that only shoot or use abilities stay in the party instead of appearing as enemies.
  - **Leading arrow stripped.** Spell results printed with a leading arrow (`→Lumber Jill resists the spell.`) no longer create a stray arrow-prefixed enemy entry.
  - **No regression on earlier logs.** Re-checked cleanly against existing Battle Stats logs and 8 new synthetic regression tests.

## 0.10.0

- **New Battle Stats page.** A **Battle Stats** tab reads your chat/battle `.log` files and answers five questions, each with a plain-English conclusion first, then charts and drill-down tables. See [[Site-Usage#battle-stats]].
- **Logs come from CharacterInfo itself.** `//ci log on` (CharacterInfo 0.4.0, see [[Addon-Changelog]]) saves a timestamped log to `<Name>-data\logs\`, which the page reads with no extra addon. Windower Logger `.log` files and the **Upload .log file** button work as before. The empty-state guide and the "no timestamps" hint now point to `//ci log on` first.
  1. **When did the fight heat up?** Party damage against enemy damage over time, with enemy danger spikes and the windows where weapon skills, skillchains and magic bursts landed together. Uses real clock time when the log has timestamps, else battle-event steps (with a hint to type `//ci log on` in game, or to turn on `<AddTimestamp>true</AddTimestamp>` in the Logger settings).
  2. **Which trust lineup works best for your job?** Fastest lineups per content type (Field/CP, NM, Battlefield/BCNM) and per enemy, with each trust's contribution.
  3. **Which job does each kind of damage best?** Melee, crits, ranged, weapon skills, nukes/magic, enspell/additional effect, skillchains and DoTs, ranked by job.
  4. **Who is taking the hits, and can healing keep up?** Share of damage taken, avoidance, healer workload, status removals, heaviest hits and knock-outs.
  5. **Which debuffs actually stick?** Land versus resist per spell and per enemy tier.
- **Logs and controls.** Pick one or more logs, a date range, an encounter (battlefield, area or enemy) or a single fight. **Upload .log file** adds a log to `<Name>-data\logs\`; nothing is sent anywhere. A new character with no logs shows a short guide.
- **Your job is worked out per fight.** The log does not say which job you played, so the site uses `job_history.json` (new in CharacterInfo 0.4.0): each fight is credited to the latest job entry at or before the fight's time, so a job swap in the middle of a session splits your damage between the two jobs. With no history, no entry yet, or a log without timestamps, it uses the main job in `status.json`. Trust jobs come from the site's trust data; anyone else stays Unknown.
- Needs **CharacterInfo 0.4.0** only for the job history; everything else works with older data. After an addon update, reload it in game with `//lua reload characterinfo` and run a capture.

## 0.9.0

- **Trust Ascension on the Trusts page.** New **Trust Ascension** section with two panels powered by CharacterInfo 0.3.0's read-only `alter_ego_points.json` (`0x08E`) and `celestite.json` (`0x08F`) files. See [[Site-Usage#trusts]].
  - **Alter Ego Points:** shows unspent points (`X / 1,000`), total spent (`X / 2,310`), maxed upgrade count, and all 11 upgrades (Max HP, Max MP, STR, DEX, VIT, AGI, INT, MND, CHR, Combat Skills, Magic Skills) with level/max, total bonus, next-level cost, spent points, and a progress bar.
  - **Celestite:** shows all registered Celestite items and a 6×4 table of the 6 combat types (Tank, Melee Fighter, Ranged Fighter, Offensive Caster, Healer, Support) across slots #1–#4, showing slot level (`Lv1`–`Lv3` or locked) and equipped Celestite.
- **Compact Alter Ego Points summary on Stats.** The Overview tab on the Stats page now includes a compact Alter Ego Points card (unspent, total spent, maxed count, and a direct jump link to **Trusts → Trust Ascension**).
- **Live refresh & Changes tracking.** Both `alter_ego_points.json` and `celestite.json` update in place without reloading the page and are tracked on the **Changes** tab.
- **Backwards compatible.** Characters whose data predates CharacterInfo 0.3.0 continue to load cleanly and show a brief note explaining how to capture the new sections (`//lua reload characterinfo` and zone once).

## 0.8.3

- **Ingredient tree.** Every ingredient that has its own recipe opens into it, up to 6 levels deep; a recipe already being made further up is not expanded again. Each line shows what you hold, and each sub-recipe its craft, level, tier for your skill and what one synth makes. An ingredient with several recipes offers them in a menu, and the tree and shopping list follow your pick. See [[Site-Usage#recipes]].
- **Shopping list.** Enter a number of synths and get what to buy or gather after your bags, crystals included (a cluster counts as 12). *Whole tree* crafts the sub-recipes too, rounding each up by what one synth makes; bag items are counted once over the whole list.
- **Where to get the materials.** NPC vendors and guild shops (with their shop price as plain data), gathering points (harvesting, excavation, logging, mining, chocobo digging, Mog Garden), fishing and monster drops for every ingredient and crystal. BG-Wiki entries are shown as confirmed and credited with their page revision; entries only LandSandBoat has are grouped under *LandSandBoat (private-server emulator data)* and marked unconfirmed.
- **Key items.** A recipe that needs a crafting key item says whether you have it, from `key_items.json` (or that key items are not captured yet); a key item only LandSandBoat gives is marked unconfirmed.
- **HQ results** HQ1–HQ3 with quantities, cross-checked between LandSandBoat and BG-Wiki (tiers BG-Wiki does not list are unconfirmed), with the HQ item's stats when it is equipment.
- **Desynthesis.** Results that can be desynthesized carry a badge, and the recipe lists the desynthesis results; results only LandSandBoat gives are unconfirmed, and success and HQ rates are not in the sources, so none are shown.
- Next to `//craft make`: "Requires the Windower Craft addon." The delay note stays.
- Everything is in `web\ref\ref.db` (now about 11 MB); the page still looks nothing up online. No auction-house data and no price advice.

## 0.8.2

- **Tolerance tiers on the Recipes page.** Each craft line gets a tier from d = recipe level − your skill (without image support): Easy (−11 or lower), Capped skill-up (−10 to 0), Skill-up range (+1 to +5), Risky (+6 to +9), Too far (+10 to +27) and Can't attempt (+28 or more), with what each means for skill-ups. Skill-ups stop when your skill is more than 10 above the recipe (official, May 2015). See [[Site-Usage#recipes]].
- **Success and HQ estimates**, labelled as estimates (BG-Wiki figures). For 1–3 levels below a recipe the retail values are unconfirmed (LandSandBoat is gentler), and the page says so. Recipes with several crafts add the break rates, show the tier per craft, take HQ from the lowest craft and need every craft within 27 levels.
- **Image support** choice (None, Regular +1, Advanced +3), remembered per character. It moves only the estimates, never the tier or the skill-ups.
- **Have materials** replaces *Craftable now*: every ingredient and the crystal in your bags (clusters count as 12); skill no longer factors in.
- **In skill-up range** view per craft tab: recipes from 10 below to 5 above your skill, +1 to +5 first, with the recipes you have materials for at the top.
- **Rank cap** (needs CharacterInfo 0.2.4): the header shows each craft's rank, and a craft at its cap says "Skill-ups stop at <cap> until the rank test (available from <cap − 2>)" instead of a skill-up tier. Older `skills.json` files show no rank.
- Under the craft command: the Craft addon waits 24 s between synths by default (minimum 11), `//craft delay N`, and goes back to 24 when it reloads.
- The sources of the tiers, estimates and rank caps are listed on the page and in `ref.db`. Everything stays offline; no prices.

## 0.8.1

- **Recipes grouped by level.** Each craft tab now lists its recipes by level, lowest first, with a small header per level and names A–Z inside each group. This is the new default. Multi-Discipline groups by the recipe's highest craft level; Special and every recipe whose level is unconfirmed sit in an "Unconfirmed level" group at the end. The tab filter and the search still work, and empty groups are hidden. The sort menu keeps a flat Name A–Z list and the level orders as alternatives. See [[Site-Usage#recipes]].
- **Equipment stats.** When a recipe makes a weapon or armor, its details show the item's level, item level (when it has one), jobs, slot, races and, for weapons, the skill, plus the stat text from Windower's res files. All offline; no auction-house or price data.
- **Recipe database.** Recipes and items now come from a local SQLite file, `web\ref\ref.db`, shipped in the release zip and read through small read-only lookups on 127.0.0.1 (`ref\recipes.json` is gone). The page still works fully offline. If it says the recipe database is missing, extract the zip again.
- Live updates keep the picked recipe and the list's scroll position.
- CI: the Ubuntu test run in the release workflow is disabled (no Linux-to-Windows game link planned); checks run on Windows.

## 0.8.0

- **Recipes page.** A new top-level page lists every synthesis recipe the Windower Craft addon knows: a tab per craft plus Multi-Discipline and Special (sphere synths), the list on the left and the recipe on the right. See [[Site-Usage#recipes]].
- **Your skill against the level**, for example `Alchemy 9 / needs 12`, from the character's `skills.json`, and how many of each ingredient and crystal you hold (clusters count as 12 crystals of their element).
- **Search** across recipe, ingredient and crystal names with the matches marked, a **crystal** filter, **sort** by name or level, and an optional **Craftable now** filter (off by default).
- **Copy** `//craft make "<name>"` for the Craft addon, with a line that says the copy worked.
- **Sources.** The recipe list is the Craft addon's; craft and level are LandSandBoat's, and for the recipes it does not settle they were checked once on FFXIclopedia, BG-Wiki and FFXIAH during development. Values no source gives as a number are shown as unconfirmed with the reason. The page needs no internet connection and looks nothing up online.
- Live updates: a new `skills.json` or bag file redraws the skill marks and counts in place.

## 0.7.9

- **Live updates without a reload.** When the addon writes new data, the open page updates in place instead of reloading. Only the parts drawn from files whose content changed are redrawn; a tab you are not looking at is brought up to date when you open it. See [[Site-Usage#auto-refresh]].
- **Your selections stay.** Picking a trust lineup (job, situation, farming mode, Unity tick, trusts marked not available, swaps) or a route (From, To, options) is no longer interrupted. Filter and search text, ticked boxes, open sections, scroll position and the focused field with its cursor stay too. A pick stays while the new data still offers it.
- **Per page.** Trusts: a new `trusts.json` redraws the lists and counts; a new `status.json` rescores Lineups only when your job levels changed. Travel: the Route tab is never rebuilt; a trip already worked out is worked out again and redrawn only if the answer changed; the other tabs redraw only when what they show changed. Stats: only the tabs drawn from a changed file. Inventories: only the changed bags. Missions, Characters and Changes are drawn again without a reload, state kept.
- **No redraw under your mouse.** An update waits while a button is held, while a drop-down is open (up to 20 seconds) and for 1.5 seconds after your last click, key or pick.
- **Plain status line.** `Updated 23:44: trust lists, lineups`, or `Data checked 23:44: nothing on this page changed`.

## 0.7.8

- Trust notes for every trust (all Trust spells, not only the Trust Guide's), each compiled only from its FFXIclopedia or BG-Wiki lines; anything no source states is listed as unconfirmed with the reason. Role unconfirmed tab on the Trusts page. Lineup data covers every trust.

## 0.7.7

- Released with CharacterInfo 0.2.3: `//ci update` waits for the game's answer, and an unanswered request keeps the old values with a calm note and a `stale` status. See [[Addon-Changelog]].

## 0.7.6

- Campaign bar: current and upcoming campaigns from the official PlayOnline topics feed, fetched in the background about once an hour.

## 0.7.5

- Changes moved to its own tab; Notes scrolling fixed.
