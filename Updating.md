# Updating and uninstalling

## Upgrade

1. Close the site's black window (the old server must not be running).
2. If you have changed `web\ref\lineups\weights.json`, copy it aside. The zip includes that reference file, so extracting replaces it. Your `characters.json`, `<Name>-data\` folders (including notes), `server\config.json` and log files are outside the files the zip replaces: they sit next to `site\` or are not in the zip.
3. Extract the new zip into the same `site\` folder and allow it to replace files.
4. Optional check that every shipped file arrived intact (PowerShell, inside `site\`):

   ```powershell
   Get-Content .\SHA256SUMS.txt | ForEach-Object { $h,$p = $_ -split '  ',2
     if ((Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash.ToLower() -ne $h) { "CHANGED $p" } }
   ```

   This uses the `SHA256SUMS.txt` inside the extracted `site\` folder, which lists the shipped files rather than the zip. No output means all files match. From a source checkout you can also run `packaging\verify-sha256.ps1`.
5. Start `start-site.bat` or `start-site.ps1`, then press Ctrl+F5 once in the browser so it loads the new pages.
6. If the addon changed, the start script in step 5 has already copied the new addon files into `Windower4\addons\characterinfo\` (it prints `CharacterInfo updated to <version>`). It leaves `data\settings.xml` and everything else in `data\` alone. In game, run `//lua reload characterinfo`, then `//ci update` (or zone once): the site shows the new addon version only once the addon has been reloaded and a new capture has run. If it printed that it skipped (Windower not found), see [[Addon-Installation]] for how to point it at your Windower folder, or update by hand: unload the addon (`//lua unload characterinfo`), replace `Windower4\addons\characterinfo\` with the new copy, **keep the existing `data\` folder** if you have changed settings, and load the addon again. A first install can use the `data\settings.xml` from the zip.

## Uninstall

- **Site:** close its window and delete `<FFXI-Character>\site\`. Your character data and notes are outside it.
- **Addon:** `//lua unload characterinfo`, remove the line from `scripts\init.txt` if you added it, and delete `Windower4\addons\characterinfo\`. Its `data\` subfolder holds its settings.
- **Character data:** delete `<FFXI-Character>\characters.json` and the `<Name>-data\` folders only if you no longer want them (this also deletes your notes).

The site installs no service, writes nothing to the registry and creates no shortcuts.
