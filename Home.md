# FFXI Character Info

A local-only website plus a Windower 4 addon that let you browse your Final Fantasy XI characters' stats, inventories, crafting recipes, trusts, missions, travel registrations, battle stats from your chat log (CharacterInfo can save it with `//ci log on`) and your own notes in a browser. The **CharacterInfo** addon writes JSON files and pushes snapshots and log lines to the local site server, which stores them in one SQLite database per character (`<Name>-data/<Name>.db`, since site 1.1.0). The site reads character data only from that database and runs on `127.0.0.1` only. Nothing on the network can reach it. The only thing it fetches from the internet is the public campaign list for the campaign bar (about once an hour, nothing about you sent); `campaignTicker: false` turns that off.

Fan-made tool. Not affiliated with, endorsed or sponsored by the owner of Final Fantasy XI.

**Download:** the Windows x64 zip is on the [Releases](https://github.com/gcurrier-org/ffxi-character/releases) page. No Python is needed to run a release.

## Guides

* [[Installation]] — first install from a release zip
* [[Updating]] — upgrade or uninstall
* [[Addon-Installation]] and [[Addon-Configuration]] — CharacterInfo for Windower 4
* [[Site-Usage]] — starting the site and using each page
* [[Characters-and-Data-Folders]] — `characters.json` and `<Name>-data` folders
* [[Configuration]] — `config.json` and command-line options
* [[Troubleshooting]]
* [[Scoring-Weights]] — how trust lineup suggestions are scored
* [[Site-Changelog]] and [[Addon-Changelog]] — what changed in each version
* [[Building-from-Source]] — running or building from a source checkout
* [[Code-Signing]] and [[Licensing]]

Source: [gcurrier-org/ffxi-character](https://github.com/gcurrier-org/ffxi-character). Licensed [GPL-3.0-only](https://github.com/gcurrier-org/ffxi-character/blob/main/LICENSE).
