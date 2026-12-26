# Using the site

**Start:** `start-site.bat`, `start-site.ps1`, or `ffxi-character-info.exe`. The browser opens once the server is ready, at `http://127.0.0.1:8765/`. On startup, the server imports each character's spool files from the folder that contains `site\` (or migrates a legacy `character_data.db` automatically) into one SQLite database per character (`<Name>-data\<Name>.db`). Every web page reads character data strictly from SQLite via `/api/*` (zero `/data/*` requests). If no character data exists yet, the site still starts and fills in as soon as CharacterInfo captures data.

If the addon is already loaded and you are already logged in, a write does not happen by itself. Run `//ci update`, or zone once, or `//lua r`, then start (or refresh) the site. A fresh login also writes after a short delay.

**CharacterInfo sync.** Before the server starts, the start script compares Windower's copy of the CharacterInfo addon with the one that came with the site, and copies the addon files over if they differ. It prints one line: `CharacterInfo up to date (<version>)`, or `CharacterInfo updated to <version>. If you're in game, run //lua reload characterinfo.`, or a plain note that it skipped (for example, that the Windower addons folder was not found). The site starts either way. How it finds Windower, and what it never touches, is in [[Addon-Installation]]. The site shows the new addon version only once the addon has been reloaded in game and a new capture has run (`//ci update`, or the next login or zone change).

**Stop:** close the window or press Ctrl+C in it.

Only one copy can run per port. A second start says "Port 8765 is already in use" and exits. In that case, just open `http://127.0.0.1:8765/`. Arguments given to `start-site.bat` or `start-site.ps1` are passed on to the exe; see [[Configuration]]. Optional: `--data-root examples` browses the fictional Testchar sample in the zip as a format reference or demo, and does not touch your live character files.

Downloaded scripts may be blocked. If PowerShell refuses to run `start-site.ps1`, unblock it or bypass the execution policy for that one run:

```powershell
Unblock-File .\start-site.ps1
.\start-site.ps1
```

or:

```powershell
powershell -ExecutionPolicy Bypass -File .\start-site.ps1
```

Registering characters and pointing at `<Name>-data` folders is covered in [[Characters-and-Data-Folders]]. Settings, logs and security details are in [[Configuration]].

Data that the addon has not captured yet is shown as "not captured yet" or "unknown", never as zero or "none".

Pages with distinct categories use a tab strip (arrow keys, Home/End). The last tab is remembered per page and character, and a link like `stats.html?c=Name#currencies` opens a tab directly. Long tables scroll inside their panel with sticky headers. The Characters, Notes and Changes pages have no tabs. The footer shows the site version (currently **1.3.2**); since 1.1.1 it reads "local SQLite database view of CharacterInfo data".

Pages update themselves in place when the addon writes new data, keeping your selections; see [Auto-refresh](#auto-refresh).

The [Changes](#changes) tab lists what changed in a character's data since you last looked at it in this browser.

A slim [campaign bar](#campaign-ticker) under the page title lists the current and upcoming game campaigns.

Screenshots on this page are from the bundled example character, Testchar (fictional data), except the Characters page and Stats -> Character Stats screenshots, which are from site 1.1.1, the Battle Stats screenshots, which are from site 1.2.0, and the Trusts Lineups radar screenshots, which are from site 1.3.0. Screenshots of Scratcht's data are used as working examples. The campaign bar in them shows the real campaign list from the day the pictures were taken.

## Characters (`index.html`)

Because Final Fantasy XI runs one character at a time, the Characters page displays the **active (most recently updated) character** prominently as a hero card alongside a **7-axis inline SVG Attribute radar chart** (`STR`, `DEX`, `VIT`, `AGI`, `INT`, `MND`, `CHR`) pulled from `GET /api/character/<key>/profile_stats`:

- **Three overlaid layers** (since 1.1.1, inner to outer): **Job base**, **Job base + Merits**, and the total with **Gear / effects**. In the game's profile packet (`0x061`), attribute merit points are included in `base`, so Job base is `base` minus the attribute merits, Merits is the merit points, and Gear / effects is `added`. The chart is auto-scaled in 50-point rings, with vertex labels showing the breakdown (`total (job base+merits+gear / effects)`), a legend, and hover tooltips listing each layer. The page checks `GET /api/character/<key>/sections` before reading the `merits` section, so a character without merits causes no 404; if merits are missing, the merit layer is 0.
- **Character switcher:** a compact character switcher appears only when more than one per-character SQLite database exists.
- **Summary tiles:** show character count, site version, and the addon version that wrote the latest capture.

![The Characters page in site 1.1.1: the active character beside the 7-axis Attribute radar chart with three layers, inner to outer: Job base, Job base + Merits, and the total with Gear / effects. Axis labels show total (job base+merits+gear / effects), with the legend below.](images/characters.png)

## Stats

The Stats page (`stats.html`) is organized into **6 tabs** in this order (links to `#skills` redirect to **Character Stats**):

1. **Character Stats** — Status summary strip (main/sub job, item level, Superior/Master level, nation rank, zone, HP/MP, job levels) followed by a responsive **2x2 grid of vertical SVG column bar charts**:
   - **Attributes:** stacked vertical bars showing **Job base**, **Merits** and **Gear / effects** (`STR` through `CHR`, since 1.1.1), with the breakdown under each bar and hover tooltips listing each layer.
   - **Combat Skills:** vertical column chart scaled `0–600` with a dashed reference line at the `424` Lv 99 A+ base cap.
   - **Magic Skills:** vertical column chart scaled `0–450` with a dashed reference line at the `424` Lv 99 A+ base cap.
   - **Crafting Skills:** vertical column chart scaled `0–110` with a dashed reference line at the `70` sub-craft cap.
   - Each Skills chart names its scale and cap in the chart subtitle (`dashed 424 Lv99 A+ base cap`, `dashed 70 sub-craft cap`), and hovering the dashed cap line shows a tooltip with the same text; there is no floating right-edge label that could overlap bar values. The legacy Combat / `/checkparam` card and compact Alter Ego Points card were removed from this tab in 1.1.0 (their raw fields remain stored in SQLite).
2. **Trust Ascension** (`stats.html#trust-ascension`, moved off the Trusts page in 1.1.0) — displays **Alter Ego Points** (`alter_ego_points`, from passive incoming zoning packet `0x08E`) and **Registered Celestite** (`celestite`, from passive incoming zoning packet `0x08F`):
   - **Alter Ego Points column chart:** 11 vertical bars (`Max HP`, `Max MP`, `STR`–`CHR`, `Combat Skills`, `Magic Skills`) on a `0–60` Y-axis with level labels on top and tooltips showing bonus, points spent, and next-level cost.
   - **Summary & upgrade table:** `Unspent` (`/ 1,000` cap), `Total spent`, maxed upgrade count, and the full 11-row upgrade detail table.
   - **Registered Celestite:** owned Celestite list plus a 6-row table across all 6 combat-type equipment sets (`Tank`, `Melee Fighter`, `Ranged Fighter`, `Offensive Caster`, `Healer`, `Support`) showing each slot's level and equipped Celestite.
3. **Spells** — one sub-tab per spell category (**White Magic**, **Black Magic**, **Bard Songs**, **Ninjutsu**, **Summoner Pacts**, **Blue Magic**, **Geomancy**, each with learned count), plus **Unlearned by job** (grouped by job and sorted by learn level, with spells at or below the character's current job level highlighted in gold). Trusts are listed on the [Trusts](#trusts) page.
4. **Equipment** — current equipped items by slot.
5. **Merits & JP** — two vertical column charts:
   - **Merit Points:** one wide, category-grouped, color-coded vertical column chart (`0–15` Y-axis) backed by static `site/web/ref/merit_points.json` (296 records across 8 categories: HP/MP, Attributes, Combat Skills, Magic Skills, Others, Weapon Skills, and Job Group 1 & 2). Job Group 1 and 2 filter dynamically to `status.mainJob`. Includes `Invested only` / `Show all` toggle, category legend, hover tooltips (`rank / cap`), and `unspent / max` + `limitPoints` summary.
   - **Job Points:** vertical color-coded column chart (`0–20` Y-axis) for the current main job's 10 JP categories with `spent`, `unspent` (held cap 500), and `capacityPoints` (`30,000 CP = 1 JP`) summary, plus a collapsible table for other jobs that have JP or CP.
6. **Currencies** — gil, sparks, accolades, bayld, login points, hallmarks, gallantry and other tracked currencies across three independently scrollable columns, plus an offline **NPC Storage Reference** table beneath them (`site/web/ref/npc_storage.json`) listing retail FFXI safekeeping NPCs (Shami, Ephemeral Moogles, Monisette, Sagheera, Divainy-Gamainy, Oseem, RoE NPCs, Greyson, Voidwatch Officers, Joachim, Lola, Lorissa, Porter Moogles, and Nomad Moogles) with live stored counts where tracked. On desktop viewports, the entire Currencies tab fits within the browser window so each section scrolls inside its own container without outer window vertical scrolling.

![Stats -> Currencies in site 1.5.0: three currency columns above the offline NPC Storage Reference table (with live stored counts for Scratcht), fitted cleanly to the viewport with internal scrolling.](images/stats-currencies-npc-storage-v1.5.0.png)

![Stats -> Character Stats in site 1.1.1: the status strip above the 2x2 chart grid. The Attributes stacked column chart shows Job base, Merits and Gear / effects, with the breakdown under each bar (for example 81+8+158, or 85+59 where there are no attribute merits).](images/stats-attributes-3layer-v1.1.1.png)

## Battle Stats

The **Battle Stats** page (`battle_stats.html`) analyzes your character's chat/battle `.log` files stored in `<Name>-data\<Name>.db` (`log_events`, `fights`, `fight_participants`, `fight_enemies`) and answers two core questions (**Q1** and **Q2**; legacy Q3–Q5 were removed from display in v1.0.0 to keep the page focused). Every log line is preserved in `log_events`, while only battle lines are used for fight charts and tables.

**Getting logs in:**

- **Built-in addon logger (recommended):** Type `//ci log on` once in game (CharacterInfo 0.4.0+; `//ci log off` stops it, `//ci log status` shows status). CharacterInfo 0.5.0 writes `[HH:MM:SS]`-stamped lines to `<Name>-data\logs\<Name>_YYYY.MM.DD.log`, emits `[HH:MM:SS] [CharacterInfo] zone: <Zone Name> (<id>)` on log start and every zone change, and pushes batched lines directly to `POST /api/ingest/log-batch` when the site is running.
- **Windower Logger plugin files:** Copy `.log` files into `<Name>-data\logs\`. The site ingests pending logs into SQLite automatically; Battle Stats has no manual **Upload** or **Import** button (since 1.5.0). For standalone Logger files, enable `<AddTimestamp>true</AddTimestamp>` and set `<TimestampFormat>[%H:%M:%S] </TimestampFormat>` so timestamps use square brackets.

**Archiving and disk cleanup:**

- Once a `.log` file is imported and committed into `<Name>.db`, the server moves it from `<Name>-data\logs\` to `<Name>-data\logs\archive\` (when `archiveImportedLogs` is `true`).
- The **Archived logs** strip shows archived file count and total size on disk, with a **Clear archived logs** button and an explicit inline confirmation bar. Confirming deletes only `.log` files strictly inside `<Name>-data\logs\archive\` and leaves all fight data in `<Name>.db` intact. Archived `.log` files are no longer read once they have been ingested into SQLite, so clearing them frees disk space without losing any Battle Stats data.
- **Duplicate log lines (since 1.3.2):** lines pushed live by the addon and lines imported from the same pending log file are read once, in log order, so fights are no longer merged or split into fragments and Skillchain and Magic Burst markers are no longer doubled. Databases that already hold doubled lines are repaired automatically the first time Battle Stats reads them; no re-import is needed.
- **Mid-battlefield ★One to Be Feared runs (since 1.4.1):** if chat logging starts after the party has already entered ★One to Be Feared, the `Entering the battlefield for ...` line is missing, and Omega and Ultima used to appear as two separate named-enemy fights. When the log ends the run with `Battlefield clear time:`, no battlefield name is known, the zone is Sealion's Den or was not recorded, and the last two fights are an Omega-only fight followed by an Ultima-only fight, they are grouped as one ★One to Be Feared battlefield fight. Runs that logged the entry banner are unchanged. The first Battle Stats read after each server start rebuilds the stored fights once, so runs saved by an earlier site version are regrouped without a re-import; raw stored log lines are not changed. ([★One to be Feared on FFXIclopedia](https://ffxiclopedia.fandom.com/wiki/%E2%98%85One_to_be_Feared))

**Controls & sections:**

![Battle Stats in site 1.5.0: From and To date filters, Clear dates, and Clear archived logs, with no log-file picker and no Upload or Import buttons.](images/05-battle-stats-date-filters-v1.5.0.png)

- **Controls (since 1.5.0):** optional *From* / *To* dates (inclusive local log dates; both start empty, which shows every fight stored in the database), a **Clear dates** button that appears when either date is set, and *Encounter* (all fights, one battlefield, one area or one enemy). The old log-file picker is gone: every view reads the ingested database, and the date range narrows the summary, Q1, Q2 and encounter list together. *Fight* selector remains under Q1. Summary tiles show fights, kills, party damage dealt, and enemy damage taken.
- **Logs without a zone:** logs that never recorded a zone (for example a log started mid-session, before any `=== Area: ... ===` or `[CharacterInfo] zone:` line) are listed as "Zone not recorded in the log". Choosing an area in *Encounter* leaves those fights out; choose **All** encounters to include them.
- **1. Per-mob synced fight timeline (Q1, since 1.2.0):** Every timestamped fight against the selected enemy is aligned to elapsed fight time, starting at `t = 0:00` from the first combat event involving that enemy. Multi-enemy battlefields are split per enemy.
  - **Enemy selector:** lists each enemy with its timed fight count and the number of fights skipped because they have no timestamps (for example `Eschan Il'aern (40 timed fights · 29 skipped)`).
  - **Time bins:** adaptive widths (`5s` for fights up to `2m`, `15s` for `2–5m`, `20s` for `5–10m`, `30s` over `10m`). Each bin is averaged by `active_fights(t)`, the number of fights still running at that elapsed time. A dashed **Active fights n(t)** curve, read on the right axis, shows that count.
  - **Damage layers:** party damage per active fight is stacked above the zero line as **Physical (melee / ranged / WS)**, **Magical (spells)**, **Additional effect** and **Skillchain**. **Enemy damage dealt** per active fight is mirrored below the zero line on its own scale.
  - **Markers:** cyan diamonds mark **Magic Burst** events and lavender circles mark **Skillchain** events.
  - **DoT uptime strip:** under the timeline, one row per tracked DoT (such as `Dia`, `Bio` or `Poison`) shows the share of active fights in which the DoT was up in each bin, with the overall uptime at the right. Uptime runs from the cast or infliction line to the wear-off, disappears or defeat line; periodic tick damage is never made up.
  - **Summary chips:** fights included, fights skipped (no timestamps), median and average duration, duration range, bin width, and Magic Burst and Skillchain counts with their average damage.
  - **Exclude short kills:** a checkbox with a threshold of `< 10s`, `< 15s`, `< 20s`, `< 30s` or `< 60s` leaves brief outlier kills out of the timeline.
  - **Hover readout:** pointing at a bin shows its time range, active fight count, party damage split by layer, enemy damage, and the Magic Bursts and Skillchains in that bin.
  - **No timestamps:** if none of the selected enemy's fights has timestamps, the section shows an empty state with the skipped count.
  - **Magic Burst targets:** since 1.2.0, spell lines that start with `Magic Burst!` are credited to the correct enemy and counted as Magic Bursts. Existing databases are corrected when they are read; nothing is rewritten.
  - **X-axis labels (since 1.4.0):** tick labels are spaced at a uniform stride, so evenly spaced labels such as `0:20` on 5s bins are shown (`0:00, 0:10, 0:20, 0:30, 0:40, 0:50, 1:00, 1:10`).
- **2. Lineup results vs. `<mob>` (Q2, reframed in 1.4.0):** Sits directly under Q1 and follows the enemy chosen in Q1's **Enemy** selector. It reports the trust lineup results recorded in your logs for that enemy, as history only, and does not recommend a lineup.
  - **Timestamped fights only:** fights without timestamps are left out and counted (for example `29 without timestamps skipped`). Only when none of that enemy's fights has timestamps does the table fall back to battle events per kill.
  - **Per lineup:** fights, kills, median and average seconds per kill, damage taken per kill and deaths, plus a collapsible **Who did what** table per lineup (each member's job, trust type, what it leads the lineup in, damage and share, damage taken, attacks avoided, HP healed, buffs and debuffs cast, weapon skills and skillchains).
  - **Comparison wording:** with one recorded lineup the section says `Only 1 lineup recorded against this enemy — nothing to compare yet.` With two or more it compares them strictly as history, for example `In your logs, X had a median kill time 8s faster than Y across N fights`.
  - **Trusts page link:** `Plan and compare theoretical lineups on the Trusts page →` opens **Trusts -> Lineups** for the same character.

![Battle Stats Q1 in site 1.2.0: the per-mob synced fight timeline for Eschan Il'aern across 40 timed fights in 5s bins. Party damage is stacked as Physical, Magical, Additional effect and Skillchain above the mirrored Enemy damage dealt, with the dashed Active fights curve, Magic Burst and Skillchain markers, and the DoT uptime strip for Dia (Dia III) and Poison (Poison II).](images/battle-stats-q1-eschan-v1.2.0.png)

![Battle Stats Q1 in site 1.4.0: the per-mob synced fight timeline for Eschan Il'aern across 72 timed fights in 5s bins, with every evenly spaced x-axis label shown (0:00, 0:10, 0:20, 0:30, 0:40, 0:50, 1:00, 1:10).](images/battle-stats-q1-020-tick-v1.4.0.png)

![Battle Stats Q2 in site 1.4.0: Lineup results vs. Eschan Il'aern, with 72 timestamped fights included and 29 without timestamps skipped, the note "Only 1 lineup recorded against this enemy — nothing to compare yet.", the per-lineup results table and the expanded Who did what table.](images/battle-stats-q2-lineup-results-v1.4.0.png)

![Battle Stats Q1 in site 1.2.0: the per-mob synced fight timeline for Omega across 2 timed fights in 15s bins, with Magic Burst and Skillchain markers and the DoT uptime strip for Dia (Dia III) and Bio (Bio III).](images/battle-stats-q1-omega-v1.2.0.png)
## Inventories

*Since site 1.5.0 + CharacterInfo 0.6.0:* Includes a **Porter Slips** tab listing items stored on Porter Moogle Storage Slips 01–33 (plus owned empty slips), and the top **Where is…** search bar searches both bags and Porter Slips together.

![Inventories in site 1.5.0 showing global search matching Porter Moogle Storage Slip items and the Porter Slips tab.](images/inventories-porter-slips-v1.5.0.png)

One tab per bag (used / max, sortable and filterable tables, "last seen" for Mog House bags, charge badges). A "where is…" search across all bags shows its results above the tabs.

![The Inventory bag, with search across all bags above the tabs.](images/inventories-inventory.png)

![The Wardrobe bag.](images/inventories-wardrobe.png)

![The Safe, with a last-seen time for a Mog House bag.](images/inventories-safe.png)

## Recipes

Every synthesis recipe the Windower Craft addon knows, with one tab per craft (Woodworking, Smithing, Goldsmithing, Clothcraft, Leathercraft, Bonecraft, Alchemy, Cooking), a Multi-Discipline tab for recipes that need more than one craft, and a Special tab for sphere synths. The recipe list is on the left and the chosen recipe on the right; each side scrolls on its own. A filter above each list narrows that tab.

* **Your skill against the level.** Each craft line shows your skill from `skills.json` beside the recipe's level and the gap, for example `Alchemy 7 / needs 4 (−3)`, with a tier badge. Until the addon has captured skills, the page says so instead of guessing.
* **Tolerance tiers** (since 0.8.2). The tier comes from d = recipe level − your skill without image support or gear:

  | Tier | d | Success estimate | Skill-ups |
  |---|---|---|---|
  | Easy | −11 or lower | 95% | none |
  | Capped skill-up | −10 to 0 | 95% | at a lower rate |
  | Skill-up range | +1 to +5 | 95 − 10×d % | possible, also on a break |
  | Risky | +6 to +9 | 95 − 10×d % | on success only |
  | Too far | +10 to +27 | about 0% | unlikely |
  | Can't attempt | +28 or more | — | — |

  Skill-ups stop once your skill is more than 10 above the recipe (the official limit from the May 2015 update). The success figure is an **estimate** from BG-Wiki; for 1–3 levels below the recipe the retail values are unconfirmed (LandSandBoat's server code is gentler: 90/85/80%), and the page says so under the estimate. The list shows each craft's badge in its tier colour and the success estimate.
* **HQ estimate** (since 0.8.2), from your skill minus the level: below 0 no HQ; 0–10 about 1–3% (HQ1); 11–30 about 5–7% (up to HQ2); 31–50 about 25% (up to HQ3); above 50 about 50% (up to HQ3).
* **Several crafts** (Multi-Discipline): the break rates add up, the tier is shown per craft, HQ follows the lowest craft, and every craft must be within 27 levels or the recipe is *Can't attempt*.
* **Image support** (since 0.8.2): *None*, *Regular +1* or *Advanced +3* in the toolbar. It moves only the success and HQ estimates, never the tier or the skill-ups. The choice is remembered per character in the browser.
* **Rank cap** (since 0.8.2, with CharacterInfo 0.2.4). The header shows each craft's rank (for example `Cooking 10 (Amateur)`). When a craft is at its rank cap, its lines say *Rank cap* instead of a skill-up tier and add "Skill-ups stop at 10 until the rank test (available from 8)". The caps are Amateur 10, Recruit 20, Initiate 30, Novice 40, Apprentice 50, Journeyman 60, Craftsman 70, Artisan 80, Adept 90, Veteran 100, Expert 110. A `skills.json` from addon 0.2.3, or one written before the game sent the rank packet, has no rank: the header then says *rank not captured yet* and no craft counts as capped.
* **Ingredients.** Repeated ingredients are shown once with a count, beside how many you hold across your bags. The crystal row also counts clusters of the same element (one cluster makes 12 crystals); clusters are not counted for the special crystals that have no cluster.
* **Copy the craft command.** `//craft make "<name>"` with a Copy button. Beside it: "Requires the Windower Craft addon." The line beside it says `Copied: …`, or that the copy failed and the command can be selected by hand. Under it: "Craft addon waits 24 s between synths by default (minimum 11): //craft delay N. It resets to 24 when the addon reloads." (Craft addon v1.1.3.)
* **Key items** (since 0.8.3). A recipe that needs a crafting key item (for example Trituration) says *you have it* or *not in your key items*, from `key_items.json`; until the addon has captured key items it says so. A key item only LandSandBoat gives is marked unconfirmed.
* **HQ results** (since 0.8.3): HQ1, HQ2 and HQ3 with their quantities, for example `HQ1: Soft-boiled Egg ×1`. A tier BG-Wiki does not list is marked unconfirmed. When the HQ item is equipment, its stats are shown as for the normal result.
* **Desynthesis** (since 0.8.3). A result that can be desynthesized carries a *can be desynthesized* badge in the list, and the recipe lists the desynthesis results (NQ and HQ1–HQ3). Results only LandSandBoat gives are unconfirmed; the success and HQ rates are in neither source, so the page shows none.
* **Ingredient tree** (since 0.8.3). Each ingredient that has its own recipe opens into it, up to 6 levels; a recipe already being made further up its branch is not expanded again. Lines show what you hold, and each sub-recipe shows its craft, level, tier for your skill and what one synth makes. When an ingredient has several recipes, a menu picks one; the shopping list follows the pick. The recipe name is a link that opens it.
* **Shopping list** (since 0.8.3). Enter how many synths you want: the list shows what you need, what your bags cover and what to get, crystals included (a cluster gives 12). Tick *Whole tree* to craft the sub-recipes too: each is rounded up by what one synth makes (for example 4 synths of Distilled Water, 3 each), and bag items are counted once over the whole list.
* **Where to get the materials** (since 0.8.3), under the shopping list: NPC vendors and guild shops (with the shop price as plain data, opening hours and stock notes), gathering points (harvesting, excavation, logging, mining, chocobo digging, Mog Garden), fishing spots and monster drops, per material. Lines from BG-Wiki are confirmed and name their page; lines only LandSandBoat has are folded under *LandSandBoat (private-server emulator data)* and marked unconfirmed, because LandSandBoat is a private-server emulator, not the retail game. A few gaps remain: zones or rates a source does not give are left out, never guessed.
* **Grouped by level** (the default view, since 0.8.1). Each craft tab lists its recipes by level, lowest first, with a small header per level showing how many recipes it holds; names are A–Z inside each group. Multi-Discipline groups a recipe by its highest craft level (Smithing 89 + Clothcraft 38 sits under Level 89). Special, and any recipe whose level is unconfirmed, are in an **Unconfirmed level** group at the end. The tab filter and the search work in this view too; a level with nothing left after filtering is hidden.
* **Search** above the tabs looks through every recipe's name, ingredients and crystal, and marks what matched. A result opens its tab with the recipe picked.
* **Crystal** narrows every tab to one crystal. **Sort** offers *Grouped by level* (default), *Name A–Z* as one flat list, and *Level, low first* or *high first* (unconfirmed levels last). **Have materials** (off by default; it replaces *Craftable now* since 0.8.2) keeps only recipes whose ingredients and crystal are all in your bags, clusters counting as 12; skill does not factor in, the tier shows that. A recipe with everything in your bags carries a *materials* badge in the list.
* **In skill-up range** (since 0.8.2) turns each craft tab into a skill-up list: recipes from 10 below to 5 above your skill in that craft (any craft on Multi-Discipline), *+1 to +5* first and then *−10 to 0*, with the recipes you have materials for at the top of each. A craft at its rank cap has no skill-up list.
* **Equipment stats** (since 0.8.1). When a recipe makes a weapon or armor, its details show the item's level, item level and superior level where it has them, the jobs that can use it ("All jobs" when every job can), its slot, the races ("All races") and, for weapons, the skill, followed by the item's stat text as Windower's res files give it (for example `DMG:6 Delay:231`, or `DEF:47 STR+5 DEX+5 …`). There are no auction-house prices or other online data.
* **Unconfirmed values.** Craft and level come from LandSandBoat's recipe table. Where it does not settle a recipe, the craft and level were checked once on FFXIclopedia, BG-Wiki and FFXIAH while the page was built. A level that no source gives as a number (for example `??`, a range like 115–120, or sphere synths, whose skill level BG-Wiki states is unknown) is shown as unconfirmed with the reason. Where sources differ, the recipe says so. Each recipe names its sources.

The page works offline: recipes and items come from the site's own database, `web\ref\ref.db`, which ships in the release zip and which the site reads through small read-only lookups on 127.0.0.1, and from your character files. It updates in place when your skills or bags change, keeping the recipe you picked and where you had scrolled the list. If the page says the recipe database is missing, see [[Troubleshooting]]. Under the tabs, *Tiers, estimates and rank caps: sources* lists where the numbers come from (BG-Wiki, the Square Enix forum, LandSandBoat, BlueGartr, the Craft addon).

![The Alchemy tab of the example character, grouped by level: the Level 4 group on the left and Black Ink on the right, marked Capped skill-up with Alchemy 7 / needs 4 (−3), Success ~95% (estimate) and HQ ~1–3% (HQ1), the ingredients held and the craft command.](images/recipes-alchemy.png)

![Muting Potion picked in the Alchemy tab: Skill-up range, Alchemy 7 / needs 8 (+1), Success ~85% (estimate), no HQ, and the note that retail values at 1–3 levels below are unconfirmed.](images/recipes-tiers.png)

![In skill-up range ticked: the Alchemy tab lists the +1 to +5 recipes first; the Cooking tab count is 0 because Cooking is at its rank cap.](images/recipes-skillup.png)

![The Cooking tab of the example character at the Amateur cap: Rank cap, Cooking 10 / needs 1 (−9), "Skill-ups stop at 10 until the rank test (available from 8)", and, under the craft command, "Requires the Windower Craft addon." with the Craft addon delay note.](images/recipes-rankcap.png)

![A search for distilled water across all recipes, with the matches marked, above the Alchemy tab grouped by level (Level 1 first).](images/recipes-search.png)

![The Smithing tab with Bronze Sword picked: under the craft command, its weapon stats from res (Level 1, the jobs, Main and Sub, all races, Sword skill, DMG:6 Delay:231).](images/recipes-equipment.png)

![Enchanted Ink picked in the Alchemy tab: its ingredient tree, with Black Ink opened into its recipe (Alchemy 4, makes 2, Capped skill-up, a menu of 10 recipes) and Distilled Water nested one level down.](images/recipes-tree.png)

![The shopping list for 12 synths of Black Ink with Whole tree ticked: Dark and Lightning crystals (or one cluster each), Win. Tea Leaves, Nebimonite and Tahrongi Cactus to get, and Distilled Water crafted along the way (4 synths, 3 each).](images/recipes-shopping.png)

![Where to get the materials for Black Ink: Win. Tea Leaves sold by NPC vendors with their shop price and BG-Wiki credit, Nebimonite from fishing, and the LandSandBoat (private-server emulator data) lines folded away and marked unconfirmed.](images/recipes-sources.png)

![Aspis picked in the Smithing tab: HQ1 Aspis +1 confirmed, HQ2 and HQ3 unconfirmed (LandSandBoat only), the armor stats of Aspis +1, and the start of its desynthesis results.](images/recipes-hq-desynth.png)

## Trusts

Tabs are the Trust Guide roles (learned trusts only), plus **Not learned** (names only). Search and a situation filter sit above the tabs. Lineup suggestions for a chosen situation use the weights described in [[Scoring-Weights]].

Every trust in the game has notes, so every learned trust gets a card (the Ark Angels and other trusts outside the Trust Guide included). Each card links the pages it was read from (FFXIclopedia first, then BG-Wiki) and the date they were read.

- **Trust Guide trusts** keep the guide's notes, checked line by line against the wikis.
- **Other trusts** have notes compiled only from the wiki pages' own lines (spells, abilities, weapon skills, traits). Nothing is filled in.
- **Unconfirmed.** When no source states something, the card says so in an **Unconfirmed** list with the reason (for example, no role). Lines a wiki itself marks *(unverified)* keep that mark and are listed there too.
- **Role unconfirmed.** A learned trust whose role no source states is filed under this tab (only shown when there is one). **No notes** appears only if a learned trust has no notes at all.

![Learned tank trusts: Trust Guide notes (Mnejing) and notes compiled from the wiki pages (Rahal).](images/trusts-roles.png)

![Trusts not yet learned, names only.](images/trusts-not-learned.png)

![A trust whose role no source states, filed under Role unconfirmed, with the Unconfirmed list and its reasons.](images/trusts-role-unconfirmed.png)

### Lineups

Pick a **Main job** and a **Situation**; the tab shows three lineups of five learned trusts, each pick with a short reason, and a Windower script to copy or save.

- **Job levels.** The line under the pickers says which levels were used (for example `Scored for RDM99 / WHM49`). They come from your character data: your own Refresh counts in full from your main job once it reaches the level the job learns Refresh, and at a share from your support job. See [[Scoring-Weights#your-own-refresh]].
- **Farming mode.** *Situation default*, *Mass farming (AoE helps)* or *Linking camps / dungeons (AoE hurts)*. It only changes open-field situations; in battlefields and other closed content the box is greyed out. See [[Scoring-Weights#farming-modes]].
- **Swap.** Under each lineup, choose a trust to swap out, then a learned trust of the same kind (tank, healer, support, damage) to swap in. The score is recalculated at once, the old suggested score stays beside it, and a line says what changed and why (for example `+1.5 (synergy +1.5)` and each trust's reasons). The script and file follow the swap. **Undo swaps** returns to the suggestion. Trusts you marked not available, or Unity Concord trusts while those are switched off, are labelled in the list.
- **How Refresh and the farming mode count** (at the bottom) explains the Refresh rule, the BG-Wiki learn levels and Ulmia's Ballad at about 50% MP, which is a player observation rather than a documented value.
- **Lineup radar (since 1.3.0).** Each lineup card shows a `0–100` 6-axis radar: **Survival**, **Healing**, **Buffs**, **Physical**, **Magic / MB** and **Utility**. The amber shape is the base lineup. A **Synergy** badge under the lineup score lists documented trust pairs, skillchain-to-magic-burst (SC→MB) chains and job reactions. Swapping a trust, or choosing **Undo swaps**, redraws that card's radar at once.
  - **Show Ascension / Celestite layer:** adds a teal shape for the relative progress of the lineup's Alter Ego Point and Celestite boosts (on when Ascension data is captured). The line under each radar gives the raw boosts, for example `Ascension: AEP +250 HP · Tank: +50 Def · Healer: +10 MDB`. A Healer's `Celestite (M. Def.)` counts toward Survival, `Combat Skills +0` adds `0`, and non-combat `Special` trusts get no Celestite. If Ascension data is missing or locked, the box is greyed out and only the base shape is shown.
- **Windower scripts folder (since 1.3.0; filter tightened in 1.3.1).** Type the path of your Windower scripts folder (for example `Windower4\\scripts`) and choose **Save folder**. The folder is remembered in `config.json` (`scriptsDir`). **Compare script** then lists only the active character's trust scripts, named `<character>-<job>-<situation>[-n].txt` in lowercase, where `<job>` is one of the 22 three-letter FFXI job abbreviations, such as `scratcht-rdm-escha-zitah.txt`. Scripts for every job of that character stay selectable. A file whose name matches but that contains no `input /ma "<Trust>" <me>` trust-summon line (for example an equipset script) is not listed. A note beside the list counts the ignored files, for example `12 files ignored (not a trust script for this character)`: non-standard names, other characters' scripts, and matching names without a trust-summon line. Older names such as `trust-default.txt` are ignored until they are renamed.
- **Compare script (since 1.3.0).** Choosing a script shows a **Compare script** card above the lineups with its trusts, its radar and its Synergy badge, scored the same way as the generated lineups. Trusts in the script that are not recognized, or that your character has not learned, are flagged on the card. **Clear** closes the card.
- **Overlay script on lineups (since 1.3.0).** With a script chosen, tick **Overlay script on lineups** to draw that script as a dashed blue outline on each lineup card's radar.

![Trusts, Lineups tab in site 1.3.0: Scratcht as Red Mage in Ambuscade (Very Easy), with three lineup cards each showing a 6-axis radar (amber base lineup, teal Ascension / Celestite layer) and a Synergy badge, and the Windower scripts folder and Compare script controls above.](images/trusts-lineup-radars-v1.3.0.png)

![Trusts, Lineups tab in site 1.3.0: the Compare script card for scratcht-rdm-escha-zitah.txt with its radar and Synergy badge, and Overlay script on lineups ticked so the script appears as a dashed blue outline on all three lineup radars.](images/trusts-compare-script-v1.3.0.png)

- **Custom Lineup Builder (since 1.4.0).** Below the generated lineups, build your own 5-trust party.
  - **You (party slot 1):** pinned at the top and never uses a trust slot. **Your role** offers all 6 combat roles: `Tank`, `Melee`, `Ranged`, `Offensive Caster / Magic`, `Healer` and `Support`.
  - **Trust slots 1–5 in summon order:** `1st` is the first trust called, `5th` the last. Each slot's dropdown lists your learned trusts grouped by role. A trust already chosen in another slot is shown as `(already picked)` and cannot be chosen again. The **Up** and **Down** buttons beside each slot move that trust earlier or later in the summon order.
  - **Lineup name, Job, Filename slug and Notes (optional):** the slug is filled from the name and can be edited. The file preview shows the script name, `<character>-<job>-<slug>.txt`.
  - **Live radar:** the builder's radar is the same 6-axis radar, **Synergy** badge and **Show Ascension / Celestite** teal layer as the lineup cards, and it updates as you change slots or your role. **Compare overlay** draws a dashed outline of any filtered Windower script, generated lineup or saved custom lineup on it.
  - **Script preview:** shows the Windower script text (`input /ma "<Trust>" <me>` with `wait 6` between trusts).
  - **Save draft:** stores the lineup in your character's database (`custom_lineups`). When you edit a saved lineup the button reads **Update draft**. Saved lineups appear under **Saved custom lineups** with **Edit**, **Overlay** and **Delete**.
  - **Save as script:** writes the script to the saved Windower scripts folder (UTF-8 without BOM, LF line endings, no trailing `wait 6`). If a file with that name already exists, the page asks `<file> already exists in your scripts folder. Overwrite it?` before replacing it, and the Compare script list refreshes afterwards. **Copy script** copies the text instead.

![Trusts, Lineups tab in site 1.4.0: the Custom Lineup Builder editing the saved lineup "Escha Ru'Aun Solo" for Scratcht as Red Mage, with the pinned You slot (Your role: Support), five trust slots in summon order, the live radar with the dashed overlay of scratcht-rdm-escha-zitah.txt, the Windower script preview, and the saved lineup listed under Saved custom lineups.](images/trusts-custom-lineup-builder-v1.4.0.png)

Situations added in this version, each citing its source in `situations.json`:

| Situation | Status | Sources |
|---|---|---|
| SKCNM (Macrocosmic / Microcosmic Orb battlefields) | confirmed | [FFXIclopedia: Alter Egos](https://ffxiclopedia.fandom.com/wiki/Alter_Egos), [BG-Wiki: Category:Trust](https://www.bg-wiki.com/ffxi/Category:Trust), [Macrocosmic Orb](https://www.bg-wiki.com/ffxi/Macrocosmic_Orb), [Microcosmic Orb](https://www.bg-wiki.com/ffxi/Microcosmic_Orb) |
| Delve (field NMs and fracture) | confirmed | [BG-Wiki: Category:Trust](https://www.bg-wiki.com/ffxi/Category:Trust), [FFXIclopedia: Alter Egos](https://ffxiclopedia.fandom.com/wiki/Alter_Egos), [BG-Wiki: Category:Delve](https://www.bg-wiki.com/ffxi/Category:Delve) |
| Incursion | confirmed | [BG-Wiki: Category:Trust](https://www.bg-wiki.com/ffxi/Category:Trust), [FFXIclopedia: Alter Egos](https://ffxiclopedia.fandom.com/wiki/Alter_Egos) |
| Legion | confirmed | [BG-Wiki: Category:Legion](https://www.bg-wiki.com/ffxi/Category:Legion), [FFXIclopedia: Alter Egos](https://ffxiclopedia.fandom.com/wiki/Alter_Egos) |
| Walk of Echoes | confirmed | [BG-Wiki: Category:Trust](https://www.bg-wiki.com/ffxi/Category:Trust), [BG-Wiki: Walk of Echoes](https://www.bg-wiki.com/ffxi/Walk_of_Echoes) |
| Campaign battle | confirmed | [BG-Wiki: Category:Trust](https://www.bg-wiki.com/ffxi/Category:Trust), [FFXIclopedia: Alter Egos](https://ffxiclopedia.fandom.com/wiki/Alter_Egos) |
| Open-field NM camping | unconfirmed (general open-field rule only) | [FFXIclopedia: Alter Egos](https://ffxiclopedia.fandom.com/wiki/Alter_Egos) |
| Dungeon / linking camp (open field) | unconfirmed (general open-field rule only) | [FFXIclopedia: Alter Egos](https://ffxiclopedia.fandom.com/wiki/Alter_Egos), [FFXIclopedia: Link](https://ffxiclopedia.fandom.com/wiki/Link) |

Ordinary orb battlefields (BCNM, KSNM, KCNM, HKCNM) and ENMs do not allow trusts ([BG-Wiki: Category:Battlefields](https://www.bg-wiki.com/ffxi/Category:Battlefields), [FFXIclopedia: Category:ENM](https://ffxiclopedia.fandom.com/wiki/Category:ENM)), so they are listed as excluded rather than offered.

![Lineup suggestions for Black Mage in Ambuscade (Very Easy), with the job levels used and a Swap row under each lineup.](images/trusts-lineups.png)

![Black Mage at an EXP camp in Mass farming mode, with one trust swapped: the new score, the suggested score and what changed.](images/trusts-lineups-swap.png)

*Note:* **Trust Ascension** (Alter Ego Points and Registered Celestite) moved from this page to **Stats -> Trust Ascension** (`stats.html#trust-ascension`) in site 1.1.0.
## Scoring

The weights behind lineup suggestions. **Save** writes `web\ref\lineups\weights.json`. **Reset** restores the defaults from `scoring_weights.json` (that file is never overwritten by the page). See [[Scoring-Weights]]. If you have saved custom weights, copy `weights.json` aside before extracting an upgrade.

![The Scoring weights editor, with Save and Reset.](images/scoring-weights.png)

![Situation trait and need weights, which are read-only here.](images/scoring-situations.png)

The Situations tab also shows each situation's AoE **pull risk** (community practice); a dash means the farming mode does not apply there.

## Missions

From `missions.json` and `quests.json` (packet 0x056; names come with the data). The addon's names come from the game's own files, so they match the in-game wording; see [[Addon-Configuration]].

- Missions: one tab per `completed[]` storyline (including empty ones such as Bastok and Windurst), plus **Current only** for lines where the file only has the current mission (earlier missions are implied, never listed or guessed). From CharacterInfo 0.2.2 the addon works out the completed missions of Chains of Promathia, A Crystalline Prophecy, A Moogle Kupo d'Etat, A Shantotto Ascension, Seekers of Adoulin and Rhapsodies of Vana'diel from the current mission and the game's own story order, so those lines get their own tabs with a completed list. **Current only** now holds only the lines the addon could not derive (for example, The Voracious Resurgence while its current value is not a known mission id). A line with a note from the addon (for example that the current mission sits inside the Road Forks of Chains of Promathia, so only the missions before it are listed) shows that note above the list. Older files, without these entries, still show those lines under **Current only**. Join is by `chapterKey` when present, with suffix-stripping of `storylineKey` only as a fallback for older files.
- Quests: one tab per log with entries.
- Null names show as "Mission #id" / "Quest #id"; unmapped current missions show as "unknown mission #id".
- A partial or missing file shows "not captured yet — zone once in game".

![Completed Bastok missions of the example character, with the current mission above the list.](images/missions-missions.png)

![Current and completed San d'Oria quests.](images/missions-quests.png)

## Travel

Tabs:

- **Route** — planner over the bundled travel datasets, primary routes plus "Paid shortcuts". Routes that use unconfirmed data or uncaptured requirements are labelled.
- **Home Points**
- **Survival Guides**
- **Waypoints** — joined from `travel.json` `registeredOffsets` to the waypoint catalog by `lsbOffset`, not the `wp:<n>` id. A missing list, a status other than ok, or `registeredOffsets: null` means unknown (open a Waypoint list in game) — never "none learned". Auction House offsets 4 and 20 are ignored. Enigmatic devices 128–131 are noted when captured and are not used as routes. Lower Jeuno has no offset and is always available.
- **Maws** — past-side ids and Abyssea ids are separate lists (`openedZoneIds` vs `abysseaOpenedIds`). Opened = (list ∪ manual add) − manual remove, joined on `maw:<zone>` or `maw:abyssea:<zone>`. A null or missing `abysseaOpenedIds` leaves every Abyssea maw unknown, never closed. Manual add/remove comes from the addon's `//ci maw` commands.
- **Other** travel data.

Travel reference files live at `web\ref\travel\` and are served read-only. An optional `travelRefDir` in [[Configuration]] can point elsewhere. The site never writes or deletes them.

![A planned route from Bastok Markets to Southern San d'Oria, with paid shortcuts.](images/travel-route.png)

![Registered Home Points.](images/travel-home-points.png)

![Registered Survival Guides.](images/travel-survival-guides.png)

![Learned Waypoints.](images/travel-waypoints.png)

![Opened Cavernous Maws. Abyssea maws are unknown until that list is captured.](images/travel-maws.png)

![Other travel data, including the current Home Point.](images/travel-other.png)

## Notes

Your own files, stored in `<Name>-data\notes\` next to the addon data. Drag in files or a folder, or use the buttons. Accepted types: md, txt, pdf, png, jpg, jpeg, gif, webp, up to 25 MB (see `maxUploadBytes` and `allowedNoteExtensions` in [[Configuration]]). PDFs open in the browser's own viewer.

- Files are never overwritten: a second `plan.md` becomes `plan (2).md`.
- **New folder** creates a subfolder (Windows-safe names only).
- Tick boxes and **Delete selected**. One confirmation lists what will go, then the site deletes those files or folders. The notes root itself cannot be deleted.

The site is otherwise read-only with respect to the addon's data.

![The Notes page, with a markdown note open beside the file tree.](images/notes.png)

## Campaign ticker

A slim bar under the page title lists the game's current and upcoming campaigns (the monthly Adventurer Campaigns and the Login Campaigns) with the time each one ends, in your computer's own time zone.

![The campaign bar on the Stats page of the example character: one campaign phase and when it ends, a Pause button, the date of the list and its source.](images/campaign-ticker.png)

- **Where it shows.** On Characters, Stats, Inventories, Trusts, Missions and Travel. It is not on Notes (that page keeps its fixed panes and scrolling), nor on Scoring or Changes.
- **What each entry says.** The campaign name, which links to its official post on PlayOnline (opens in a new tab). Then the phase, for example "Phase 2", and `ends Wed 9 Dec, 15:59 CET`. An upcoming phase says `starts ... · ends ...`. A finished phase is removed at the second its end time passes. The bar scrolls slowly when the entries do not fit, and shows them still when they do.
- **Source.** The official PlayOnline "Topics" feed for Europe (`https://www.playonline.com/pcd2/topics/ff11eu/topics.xml`), read as written. The bar says `Campaigns as of <date> · Source: PlayOnline` and links to PlayOnline. Set `campaignRegion` to `us` for the North American feed ([[Configuration]]); it lists the same campaigns with times stated in Pacific time. The times are converted exactly from the time zone the post names (GMT or BST in the European feed, PST or PDT in the North American one), so a Berlin, London or Los Angeles viewer sees the correct local time. If a post's dates cannot be read exactly, the entry is shown with "end time not stated" and no time is guessed.
- **When it fetches.** The site server asks for the feed once when it starts, then about once an hour, in the background. It sends a normal request with a descriptive User-Agent and nothing about you or your characters. The page re-reads the server's saved copy every 12 minutes without reloading.
- **Saved copy and offline use.** The last good list is saved in `site\logs\campaigns-cache.json` (it is not part of a release and you can delete it). If the fetch fails or you are offline, the saved list and its date stay on screen. With no saved list the bar says "No campaign info yet". If the list holds nothing active or upcoming it says so.
- **Separate from auto-refresh.** The bar never reloads the page, never changes a character's data version, and is never started by [Auto-refresh](#auto-refresh) polling. A slow or failed fetch does not delay the pages, the data refresh or the start of the site.
- **Moving and pausing.** The bar pauses while the pointer is over the list or a link has keyboard focus, and has a Pause button. If your system asks for reduced motion, nothing scrolls: the entries change one at a time instead (with the same Pause button).
- **Switching it off.** Set `campaignTicker` to `false` in `site\server\config.json`. The bar is then not shown and the site makes no internet request at all. See [[Configuration]].

The bar is information only; it makes no suggestion about what to do with in-game items or currency.

## Auto-refresh

A page updates itself when the selected character's SQLite database (`<Name>.db`) updates, so you do not have to press F5 after a `//ci update`, a zone or a job change. It updates **in place**: the page is never reloaded for new data, and only the parts drawn from sections whose database snapshot changed are redrawn.

**What triggers it**

- The site polls `GET /api/version/<key>` for the selected character's database revision every 3 seconds. The check is a small request that answers "not modified" when nothing changed. The page updates only when the version differs from the one it was drawn from. It never updates on a timer alone.
- The version is a hash of the contents of the character's `<Name>-data` files: the section files (`status.json`, `spells.json`, `currencies.json` and so on), `manifest.json` and the files in `bags\`. A file that is rewritten with the same contents, or only touched, does not change it.
- The version moves only after the files have stayed unchanged for a short settle time (1.5 seconds by default, `refreshSettleSeconds` in [[Configuration]]). The addon writes a whole update as a burst of files, with `manifest.json` written near the end of each burst. Because the site waits for quiet, it does not depend on the order of the writes and never draws a half-written update. The addon's temporary `.tmp` and `.old` files are not part of the version.
- The Characters page watches `characters.json` instead. Another character's data, and anything in `notes\`, does not touch the page.
- The Notes and Scoring pages never update by themselves: Notes has its own upload flow, and Scoring may hold weights you have not saved.
- Polling pauses while the browser tab is hidden and checks again when you return to it.

**What is redrawn**

When the version moves, the page reads again only the files it shows and compares them with what it was drawn from. A file whose content did not change is left alone, and so is everything drawn from it.

| Page | What a new file redraws |
|---|---|
| Trusts | A new `trusts.json` redraws the trust lists, counts and the figures above them; the search box and Situation pick are not touched. A new `status.json` matters only to **Lineups**, and only when your job levels in it changed: the lineups are rescored in place. A zone change alone redraws nothing. |
| Travel | The **Route** tab is never rebuilt: From, To and the option ticks stay as you set them. From follows your current zone only while it still shows the zone it was given (not once you picked one yourself). A trip you already worked out is worked out again with the new data and redrawn only if the answer changed (a note under the pickers says so). Home Points, Survival Guides, Waypoints, Maws and Other travel data are redrawn only when what they show changed. |
| Stats | Only the tabs drawn from a changed file: a new `currencies.json` redraws Currencies, a new `spells.json` redraws Spells, and so on. |
| Inventories | Only the bags whose file changed (and the totals column where a total moved). The search box above the tabs keeps its text and shows the new results. |
| Missions, Characters, Changes | The page body is drawn again, still without a reload and with the things listed under What stays kept. After **Mark as seen** or **Hide for now**, the Changes tab stays as you left it. |

A tab you are not looking at is brought up to date when you next open it. A bag appearing, a new role tab on the Trusts page and similar changes in what the page is made of draw the whole page body again, without a reload.

**What stays**

Your selections (Lineups job, situation, farming mode, Unity tick, trusts marked not available and the swaps you made in a lineup; Route From, To and options), the tab and sub-tab, search and filter boxes with their text, ticked boxes, open details, scroll positions, and the field you are typing in with its cursor position all stay. A pick stays as long as the new data still offers it. A swap in a lineup is kept while that lineup's suggestion is unchanged; when the rescored suggestion is different, the new suggestion is shown.

**It waits while you are busy**

A redraw does not happen under your mouse: it waits while a mouse button is held, while a drop-down list you just opened is still open (up to 20 seconds), and for a moment (1.5 seconds) after your last click, key or pick. Then it runs.

**What the status shows**

The line in the page header says what happened, in plain words (times are your computer's local time):

- After an update that redrew something: `Updated 23:44: trust lists, lineups`. A tab that will be redrawn when you open it is shown as, for example, `Spells (when opened)`.
- After new data that changed nothing on the page you are looking at: `Data checked 23:44: nothing on this page changed`.
- Next to it, the data age and section health notice are drawn again from `GET /api/character/<key>/sections` (backed by `<Name>.db`), so they are current after every update. Updates to `alter_ego_points` or `celestite` redraw only the **Trust Ascension** tab.
- If the site server stops: `Auto-refresh paused: the site server is not reachable`. Start the site again and reload the page.
- With no characters yet, or no data for the selected character, the page fills in as soon as data appears in `<Name>.db`. A missing `spells` section shows "Spells have not been captured yet." and fills in when the snapshot arrives.

**After an addon update**

The site shows the new addon version only once the addon has been reloaded in game (`//lua reload characterinfo`) and a new capture has run (`//ci update`, or the next login or zone change). Until then it shows the version recorded by the last capture.

## Changes

The **Changes** tab, the last one in the nav (after Notes), lists what has changed in a character's data since you last looked at that character in this browser. It works on the selected character, like the Stats and Inventories pages. The page header and the other pages carry no changes panel; they show at most a small number on the **Changes** tab itself.

**The first visit**

The first time this browser opens a character, the tab only saves a snapshot of the current data and says so:

> **Snapshot saved.** This is the first time this browser has opened *Name*. A snapshot of the current data was saved just now, and nothing is compared yet. Changes will show here after CharacterInfo writes new data that differs from the snapshot.

![The Changes tab on a first visit: a note says a snapshot was saved and nothing is compared yet.](images/changes-tab-first-visit.png)

Nothing appears until the game has written something new. That is normal: the snapshot is the baseline that later visits are compared against, and CharacterInfo writes new data when you log in, change jobs, zone and so on (see [[Characters-and-Data-Folders]]). Opening any page for a character saves its first snapshot, not only this tab.

**When there are changes**

Once CharacterInfo has written data that differs from the snapshot, the tab shows a panel with the list. The **Changes** link in the nav then carries a small count, on every page of that character.

![The Changes tab, from the bundled example character, after some of its files were updated. The nav count, the list of changes, and the Mark as seen and Hide for now buttons are visible.](images/changes-tab.png)

The list is a data comparison only. It covers jobs (main and support, and other job levels when both snapshots have them), item level, nation rank, spells, trusts, gil and other currencies (gil first), bag item totals, key items, skills, weapon skills, merits and job points. It does not cover equipment, missions, quests, travel or vitals. Ids that have disappeared are listed as "no longer listed". Long groups show the first 25 entries and a count of the rest.

The sentence at the top of the panel tells you which snapshot is being compared, and that a page refresh does not change that snapshot until you mark these as seen.

**Mark as seen and Hide for now**

- **Mark as seen** saves the current data as the new baseline. The tab says so and the nav count goes away. Later visits are compared against that new snapshot.
- **Hide for now** hides the list and the nav count for this view only. The baseline is not changed, so the list comes back the next time you open the tab.

**Auto-refresh and this browser**

Auto-refresh updates the page when CharacterInfo writes new data (without a reload), but it does not move the baseline. New differences keep appearing in the tab until you mark them as seen.

Snapshots live in this browser only (`localStorage`). Another browser, or a different device, starts fresh: its first visit only saves a snapshot and shows nothing.
