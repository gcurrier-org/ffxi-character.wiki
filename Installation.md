# Installation

These steps install a **Windows x64 release** of FFXI Character Info. You do not need Python. For a source checkout, see [[Building-from-Source]].

## What you need

- Windows 10 or 11, 64-bit.
- Windower 4, if you want the CharacterInfo addon to capture live character data.
- A current browser (Edge, Chrome or Firefox).

## Folder layout

The addon's `output_root` is relative to the Windower4 folder, so the default `../FFXI-Character` means a folder beside Windower4. An absolute path also works. Extract the site into a `site\` folder inside that output folder:

```
<somewhere>\
  Windower4\
    addons\characterinfo\            the addon (copied from addon\characterinfo\ in the zip)
  FFXI-Character\                    the addon's default output folder (sibling of Windower4)
    characters.json                  character index spool written by the addon
    <Name>-data\                     one folder per character (see [[Characters-and-Data-Folders]])
      <Name>.db                      per-character SQLite database created and updated by the site (v1.1.0+)
      logs\                          chat/battle .log files (archived into logs\archive\ after import)
      notes\                         your notes (plain files outside SQLite, managed by the site)
    site\                            extract the release zip here
      ffxi-character-info.exe        the local server (127.0.0.1 only)
      _internal\                     runtime files the exe needs — keep next to the exe
      start-site.bat                 starts the exe
      start-site.ps1                 starts the exe from PowerShell
      sync-characterinfo.ps1         run by both start scripts: updates the Windower copy of the addon (see [[Addon-Installation]])
      web\                           pages, scripts, and read-only web\ref\ (ref.db, merit_points.json, travel\, lineups\)
      server\config.default.json     shipped settings (used until you create server\config.json)
      logs\                          empty in the zip; the site creates site-requests.log on first start
      examples\                      optional fictional Testchar data (format reference or demo)
      addon\characterinfo\           the addon, including data\settings.xml, to copy into Windower
      docs\  licenses\  LICENSE.txt  NOTICE.txt  BUILDINFO.txt  SHA256SUMS.txt
```

If the addon writes somewhere else (its `output_root` setting, see [[Addon-Configuration]]), either extract the zip into a `site\` folder inside that output folder, or set `dataRoot` in [[Configuration]].

## First install

1. Download `FFXI-Character-Info-v<version>-win64.zip` and the `SHA256SUMS.txt` that sits next to it on the [Releases](https://github.com/gcurrier-org/ffxi-character/releases) page. That file lists the zip itself (and is what step 2 checks). A second `SHA256SUMS.txt`, inside the zip, lists every extracted file; use that one after extract.
2. Verify the zip (PowerShell, in the download folder):

   ```powershell
   (Get-FileHash .\FFXI-Character-Info-v<version>-win64.zip -Algorithm SHA256).Hash.ToLower()
   ```

   The result must equal the line for the zip in the Releases-page `SHA256SUMS.txt`. If it does not match, do not run the file.
3. Right-click the zip -> Properties -> tick **Unblock** if shown -> OK. Extract into `<FFXI-Character>\site\`.
4. Install the addon once: see [[Addon-Installation]]. In game, `//lua load characterinfo`. When a character logs in, the addon writes `characters.json` and a `<Name>-data\` folder into `FFXI-Character` and pushes live updates to `http://127.0.0.1:8765` when the site is running. If you are already in game, run `//ci update`, or zone once, or `//lua reload characterinfo`.
5. Start the site with `site\start-site.bat`, or from PowerShell with `site\start-site.ps1`. On startup, the server imports each character's spool files into `<Name>-data\<Name>.db` (or migrates a legacy `character_data.db` automatically) and opens the browser once ready. Close the window to stop it.

   Before the server starts, the script checks Windower's copy of the addon against `addon\characterinfo\` and updates it when they differ (see [[Addon-Installation]]); it prints what it did in the same window, and the site starts either way. To use a Windower folder in another place, set the environment variable `FFXI_CHARACTERINFO_DIR` or put the path in `characterinfo-path.txt` next to `start-site.bat`.

   Downloaded scripts may be blocked. If PowerShell refuses to run `start-site.ps1`, unblock it or bypass the execution policy for that one run:

   ```powershell
   Unblock-File .\start-site.ps1
   .\start-site.ps1
   ```

   or:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\start-site.ps1
   ```

Optional: `examples\` is a fictional sample character (Testchar), included as a format reference or demo. To browse it instead of a live character, start the exe with `--data-root examples` (see [[Characters-and-Data-Folders]]).

**Upgrading from an older build that had `ffxi-character-site.exe`:** the exe is now `ffxi-character-info.exe`. Stop the old site, extract the new zip over the old `site\` folder, then delete `ffxi-character-site.exe`. The new start scripts run only the new name. Your notes, `server\config.json` and character data are not in the zip and stay as they are.

## Windows or antivirus warnings (unsigned releases)

Releases are currently unsigned; signing is pending acceptance by SignPath Foundation (see [[Code-Signing]]).

Windows SmartScreen may show "Windows protected your PC". An unsigned file has no reputation, and every new version starts again at zero. After you have checked the SHA256 in step 2, choose **More info -> Run anyway**.

AVG and Avast CyberCapture hold rare, unrecognized executables the first time they are run or downloaded, upload them to the vendor's Threat Labs, and keep them until a verdict arrives, normally within a few hours. A newly published exe can be held again after each release. Wait for the verdict, or add the `site\` folder to the product's exclusions if you trust the download you verified. The server listens on `127.0.0.1` only, and its only optional outbound request is the PlayOnline campaign feed (which `campaignTicker: false` disables).

## What the zip does not contain

The zip does not contain your `characters.json`, your `<Name>-data\` folders, your per-character SQLite databases (`<Name>.db`), your notes, your `server\config.json`, or your log files. It does contain `examples\` (an optional fictional Testchar, as a format reference or demo) and the reference file `web\ref\lineups\weights.json`. If you have edited those weights, copy your file aside before you extract an upgrade — see [[Updating]].
