# Site changelog

FFXI Character Info site versions, newest first. Addon versions: [[Addon-Changelog]]. Upgrade steps: [[Updating]].

After an addon update, the site shows the new addon version only once the addon has been reloaded in game (`//lua reload characterinfo`) and a new capture has run (`//ci update`, or the next login or zone change).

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
