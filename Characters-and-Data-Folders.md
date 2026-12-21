# Characters and data folders

The CharacterInfo addon creates `characters.json` and a `<Name>-data\` folder (with `bags\` and an empty `notes\`) under its `output_root`. That setting is relative to the Windower4 folder, so the default `../FFXI-Character` means a folder beside Windower4. An absolute path also works.

The site only reads those files from `dataRoot`. With the shipped defaults, `dataRoot` is the folder that contains `site\`, which is the same folder the addon writes to if you extract the zip into `FFXI-Character\site`. You do not create or edit a setup list by hand for a normal install: install the addon once, play, then start the site.

## What the addon writes

`characters.json` is an index of characters. Each entry names a character and points at that character's `<Name>-data\` folder sitting next to the file (`dataDir` is the folder name). The addon updates the file on a write; other characters' entries are kept. You can also edit it by hand, or rebuild it with `//ci reindex` from the files already on disk.

A typical entry looks like this (job fields and timestamps are filled in by the addon):

```json
{
  "characters": [
    {
      "name": "Yourchar",
      "key": "yourchar",
      "dataDir": "Yourchar-data",
      "manifest": "Yourchar-data/manifest.json"
    }
  ],
  "schemaVersion": "0.2",
  "section": "characters"
}
```

The data folder is keyed by name; a rename is not detected automatically.

Writes happen when:

- a character logs in (if `auto_update_login` is on, after `login_delay`, 15 seconds)
- you zone (if `auto_update_zone` is on)
- you run `//ci update`
- you reload the addon with `//lua r` (if already logged in and `auto_update_login` is on)

If the addon is already loaded and the character is already logged in, login and load will not fire again until you use `//ci update`, zone, or `//lua r`.

## `<Name>-data\`

The addon writes section JSON files and `bags\`, plus `job_history.json` (since 0.4.0: your main and sub job with the time, appended on login and job change), and creates `notes\` empty; only the site writes in it (see [[Site-Usage]]). The addon's `manifest.json` lists the section files it owns (`job_history.json` is a separate append-only file and is not listed); the site serves only those files, plus your notes. `logs\` holds the `.log` files for the **Battle Stats** page. They get there from `//ci log on` (the addon appends to `<Name>_YYYY.MM.DD.log`, only while that setting is on), from Windower Logger files you copy in, or from the page's upload button. The addon only ever appends to its own day files; it never reads, rewrites or deletes any other file there.

## Optional example character (in the zip)

`examples\` in the release zip is a fictional character, Testchar: `examples\characters.json`, `examples\Testchar-data\`, and `examples\Testchar-data\notes\welcome.md`. It is a format reference or demo, not a live character, and nothing in that folder is from a real player. To look at Testchar instead of your own list:

```
ffxi-character-info.exe --data-root "%~dp0examples"
```

Or pass the same `--data-root` through `start-site.bat` or `start-site.ps1`. Your own character files are not modified.
