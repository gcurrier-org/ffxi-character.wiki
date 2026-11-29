# Characters and data folders

The site reads `characters.json` from `dataRoot` (by default the folder that contains `site\`, which is where the addon writes). Each entry registers one character and points at that character's `<Name>-data\` folder sitting next to the file.

## `characters.json`

Set `name` and `key` to the character's name, and set `dataDir` to the folder name (for example `Yourchar-data`). Add one object per character. The addon updates this file when you run `//ci update` or `//ci reindex` in game; you can also edit it by hand. Other characters' entries are kept when the addon rewrites the file.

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

The `characters.json` at the root of the [source repository](https://github.com/gcurrier-org/ffxi-character) is a setup example of that file. The checked-in example registers Scratcht and points at her `Scratcht-data\` folder. Copy or edit that example for your own character(s). The data folder is keyed by name; a rename is not detected automatically.

## `<Name>-data\`

The addon writes section JSON files and `bags\`. The site creates `notes\` on first upload (see [[Site-Usage]]). The addon's `manifest.json` lists the files it owns; the site serves only those files, plus your notes.

## Example character (in the zip)

`examples\` in the release zip holds a fictional character, Testchar: `examples\characters.json`, `examples\Testchar-data\`, and `examples\Testchar-data\notes\welcome.md`. Nothing in that folder is from a real player. To look at Testchar instead of your own list:

```
ffxi-character-site.exe --data-root "%~dp0examples" --no-browser
```

Or pass the same `--data-root` through `start-site.bat`. Your own character files are not modified.
