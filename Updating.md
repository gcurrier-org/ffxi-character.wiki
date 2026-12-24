# Updating and uninstalling

The **site** and the **CharacterInfo addon** version independently (for example, site **1.1.0** pairs with CharacterInfo **0.5.0**). A site-only release does not change the addon, so no in-game addon reload is needed if you are already running the matching addon version.

## Upgrade

1. Close the site's black window (the old server must not be running).
2. If you have changed `web\ref\lineups\weights.json`, copy it aside. The zip includes that reference file, so extracting replaces it. Your `<Name>-data\` folders (including `<Name>.db`, notes, and logs), `characters.json`, any legacy `character_data.db`, and `server\config.json` are outside the files the zip replaces: they sit next to `site\` or are not in the zip.
3. Extract the new zip into the same `site\` folder and allow it to replace files.
4. Optional check that every shipped file arrived intact (PowerShell, inside `site\`):

   ```powershell
   Get-Content .\SHA256SUMS.txt | ForEach-Object { $h,$p = $_ -split '  ',2
     if ((Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash.ToLower() -ne $h) { "CHANGED $p" } }
   ```

   This uses the `SHA256SUMS.txt` inside the extracted `site\` folder, which lists the shipped files rather than the zip. No output means all files match. From a source checkout you can also run `packaging\verify-sha256.ps1`.
5. Start `start-site.bat` or `start-site.ps1`, then press Ctrl+F5 once in the browser so it loads the new pages.
   - **Automatic database migration (1.0.0 -> 1.1.0):** If a legacy shared `character_data.db` exists in your data root and `<Name>-data\<Name>.db` does not yet exist, the server migrates each character's rows into `<Name>-data\<Name>.db` automatically on startup with row-count verification, leaving `character_data.db` untouched as a backup.
   - **Addon sync:** The start script compares Windower's copy of `characterinfo` with `addon\characterinfo\` and copies any changed addon files automatically (never touching `data\settings.xml`; see [[Addon-Installation]]).
   - **When to reload in game:** If the start script printed `CharacterInfo up to date (<version>)` (for example, upgrading site `1.0.0 -> 1.1.0` while already on addon `0.5.0`), **no addon reload is needed**. Only if it printed `CharacterInfo updated to <version>` — or you are upgrading from an addon older than `0.5.0` — run `//lua reload characterinfo` in game and capture once (`//ci update`, or the next login or zone change).
6. If you saved `weights.json` in step 2, copy it back.

## Uninstall

1. Close the site's window.
2. Delete the `site\` folder.
3. Optional: remove `<Windower>\addons\characterinfo\` (and remove `lua load characterinfo` from `<Windower>\scripts\init.txt` if you added it).
4. Optional: delete `characters.json`, `<Name>-data\` (including `<Name>.db`, `logs\`, and `notes\`), and any legacy `character_data.db` if you no longer want your saved data or notes.

The program writes nothing to the Windows registry, nothing to AppData, and installs no background service.
