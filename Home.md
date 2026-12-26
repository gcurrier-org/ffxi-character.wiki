# FFXI Character Info

A local-only website (**v1.5.0**) plus a Windower 4 addon (**CharacterInfo 0.6.0**) that let you browse your Final Fantasy XI characters' stats, inventories, crafting recipes, trusts, missions, travel registrations, battle stats from your chat log (CharacterInfo can save it with `//ci log on`) and your own notes in a browser. Since site 1.5.0, Battle Stats reads only the character database and filters fights with optional From / To dates instead of a log-file picker.

The data pipeline follows a clean **Source -> Storage -> Display** flow: the **CharacterInfo** addon writes JSON files and chat/battle logs as a durable local spool and pushes snapshots and batched log lines to the local server (`127.0.0.1:8765`). The server stores each character's data in its own SQLite database (`<Name>-data/<Name>.db`, since site 1.1.0), and the site reads character data strictly from those databases. Notes stay plain files under `<Name>-data/notes/`, and static game reference data stays read-only under `site/web/ref/`.

The site listens on `127.0.0.1` only. Nothing on the network can reach it. The only thing it fetches from the internet is the public campaign list for the campaign bar (about once an hour, nothing about you sent); `campaignTicker: false` turns that off.

Fan-made tool. Not affiliated with, endorsed or sponsored by the owner of Final Fantasy XI.

**Download:** the Windows x64 zip is on the [Releases](https://github.com/gcurrier-org/ffxi-character/releases) page. No Python is needed to run a release.

## Guides

* [[Installation]] — first install from a release zip
* [[Updating]] — upgrade or uninstall (site and addon version independently)
* [[Addon-Installation]] and [[Addon-Configuration]] — CharacterInfo 0.6.0 for Windower 4
* [[Site-Usage]] — starting the site and using each page
* [[Characters-and-Data-Folders]] — per-character SQLite databases (`<Name>-data/<Name>.db`), spool files, logs and notes
* [[Configuration]] — `config.json`, command-line options and localhost API endpoints
* [[Troubleshooting]]
* [[Scoring-Weights]] — how trust lineup suggestions are scored
* [[Site-Changelog]] and [[Addon-Changelog]] — what changed in each version
* [[Building-from-Source]] — running, testing or building from a source checkout
* [[Code-Signing]] and [[Licensing]]

Source: [gcurrier-org/ffxi-character](https://github.com/gcurrier-org/ffxi-character). Licensed [GPL-3.0-only](https://github.com/gcurrier-org/ffxi-character/blob/main/LICENSE).
