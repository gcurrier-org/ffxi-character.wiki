# Building from source

A normal install uses the Windows x64 zip from [Releases](https://github.com/gcurrier-org/ffxi-character/releases) and does not need Python. This page is for people working on the source.

The published exe is built by GitHub Actions (`.github/workflows/release.yml`) on GitHub-hosted `windows-latest` runners (CPython 3.14.10, hash-pinned dependencies). It is not built on a personal PC. To try a build before a tag, run the workflow manually (Actions → release → Run workflow). Tick **test_build** to upload the artifact as `test-build`. A manual run does not create a GitHub Release. A tag `v*` builds the release and opens a draft. Signing runs only when SignPath is set up (see [[Code-Signing]]).

## Developer run without the exe (Windows)

From a checkout of the repository:

```
py -3.14 -m venv site\.venv
site\.venv\Scripts\python -m pip install -r site\server\requirements.txt
site\start-site.bat --data-root <live-FFXI-Character-folder>
```

In a checkout, `start-site.bat` runs `ffxi-character-info.exe` if present, otherwise `site\.venv\Scripts\python server\server.py`. The release zip ships a launcher that only runs the exe. Both kinds run `packaging\sync-characterinfo.ps1` first (see [[Addon-Installation]]). A checkout's default `dataRoot` is the repository root, which has no `characters.json`; pass `--data-root` (the live `FFXI-Character` folder, or `site\tests\fixtures\data` for the synthetic Testchar) or set `dataRoot` in a config.

You can also start the server directly:

```
site\.venv\Scripts\python site\server\server.py --port 8766 --no-browser --data-root <live-FFXI-Character-folder>
```

Path rules are the same as in [[Configuration]]: the config file is `--config`, else `FFXI_SITE_CONFIG`, else `server\config.json`, else `server\config.default.json`. When frozen, the exe's folder is treated as `site\`, and `server\` is `<folder of the exe>\server\`.

## Repository layout

```
site/            the web app: server/ (server.py, char_db.py, battle_stats.py, refdb.py, campaigns.py), web/ (pages, JS/CSS, read-only ref/), tools/ (reference-data builders, not in the release zip), tests/, start-site.bat
characterinfo/   the CharacterInfo 0.5.0 Windower 4 addon (Lua, incl. ci_ingest.lua and ci_logger.lua). The release zip places a copy at addon/characterinfo/
tools/           developer tools, not in the release zip: tools/datnames (rebuilds quest/mission names from game DATs) and tools/addon-tests/ (Lua unit tests)
packaging/       PyInstaller spec, hash-pinned requirements, license collector, release assembler, checksums, scrub_check.py, release start scripts, and sync-characterinfo.ps1
.github/         release workflow (Windows x64 build, optional SignPath signing, draft GitHub Release)
docs/            user documentation in the repository (the guides themselves live on this wiki)
```

`site\tools\` (reference-data builders), `site\tests\`, the loose `server\server.py` and `server\requirements.txt`, and the lineup builder / validation scripts under `web\ref\lineups\` stay in the repository. They are not in the release zip and are not used when the site runs from the exe.

## What the release zip includes

Included: the exe and `_internal\`, `web\` (including `web\ref\lineups\weights.json` and the lineup JSON the site reads), `server\config.default.json`, user `start-site.bat` and `start-site.ps1` that run the exe (after `sync-characterinfo.ps1`, also in the zip root, has updated the Windower copy of the addon), an empty `logs\` directory, optional `examples\` (fictional Testchar data as a format reference or demo), `docs\`, licences (`LICENSE.txt`, `NOTICE.txt`, `licenses\`), `BUILDINFO.txt`, `SHA256SUMS.txt`, and `addon\characterinfo\` taken from the repository's `characterinfo\` folder, including `data\settings.xml` and `ci_name_overrides.lua`.

Not included: `site\tools\`, the lineup builder and validation files under `web\ref\lineups\`, `server\server.py`, `server\requirements.txt`, `server\config.json` (so an upgrade does not replace yours), `.venv`, `__pycache__`, `*.pyc`, `*.log`, `*.part`, and `site\tests`.

A later release may fold the pages and the read-only reference files into the exe so they cannot be edited on disk. Settings, saved scoring weights, logs, the addon and the examples would stay as loose files.

## Building the exe locally (developers only)

This is not how releases are published. Requirements: Windows 10/11 x64 and CPython **3.14.10** x64, the same version as the workflow's `PYTHON_VERSION`. The build uses its own venv and does not touch `site\.venv`.

```powershell
py -3.14 -m venv build\venv
build\venv\Scripts\python -m pip install --require-hashes --no-deps -r packaging\requirements-build.txt
build\venv\Scripts\python packaging\make_version_info.py
build\venv\Scripts\pyinstaller --noconfirm --clean --distpath build\dist --workpath build\work packaging\ffxi-character-info.spec
build\venv\Scripts\python packaging\collect_licenses.py --out build\legal
build\venv\Scripts\python packaging\make_release.py --dist build\dist\ffxi-character-info --legal build\legal --out build\release
```

`make_release.py` also builds the recipe database `web\ref\ref.db` into the staged folder from the committed sources in `site\tools\refdb-sources\` (local files only, Python's built-in `sqlite3`); the exe never builds it itself.

Result: `build\release\FFXI-Character-Info-v<ver>-win64.zip`, `build\release\SHA256SUMS.txt` and the staged folder. Check a folder against its list: `powershell -ExecutionPolicy Bypass -File packaging\verify-sha256.ps1 -Folder <dir>`.

Pins: `requirements-*.in` hold the exact versions. `requirements-*.txt` are generated with hashes by `lock-requirements.sh` (uv, targeting x86_64-pc-windows-msvc / CPython 3.14.10). Do not edit the `.txt` files by hand.

Until releases are signed, expect SmartScreen and antivirus warnings on a PyInstaller exe. They are about reputation, not about this program. A local PyInstaller build on a PC with AVG or Avast CyberCapture has been seen to freeze the machine, which is why the release exe is built in CI. If you build locally for development, use a clean VM or a folder your antivirus is set to ignore, on a machine you own, and do not run the exe from a build folder while it is being analysed. See [[Installation]] for the SmartScreen and CyberCapture notes.

More detail lives in `packaging/BUILD.md` in the repository.

## Reference-data builders

- **Recipe database (`web\ref\ref.db`):** built from `site\tools\refdb-sources\` via `python site\tools\build_refdb.py` (or `--if-stale`). In a source checkout, `server.py` builds it automatically on startup if missing or stale; `ref.db` is not committed to git.
- **Merit Points reference (`site\web\ref\merit_points.json`):** 296 merit records across 8 categories generated offline from Windower's `res\merit_points.lua` via `python site\tools\build_merit_points_ref.py` (verified by `site\tests\test_merit_points_ref.py`).

## Tests

```powershell
python site\tests\fixtures\make_fixtures.py --check
python -m unittest discover -s packaging -p "test_*.py"
cd site
python tools\build_refdb.py --if-stale
python -m unittest discover -s tests -p "test_*.py"
cd tests
node --test
```

Key test suites:

- **Python unit tests (`site/tests/test_*.py`):** `test_server.py`, `test_char_db.py` (per-character SQLite DB, WAL, migration, ingest & archive safety), `test_battle_stats.py`, `test_merit_points_ref.py`, `test_refdb_endpoints.py`, `test_build_ref.py`, `test_build_refdb.py`, `test_weights.py`, `test_refresh.py`, `test_campaigns.py`, and Python wrappers for the Lua addon tests (`test_addon_p062.py`, `test_addon_aep.py`, `test_addon_bags.py`, `test_addon_jobhistory.py`, `test_addon_logger.py`, `test_addon_ingest.py`).
- **Lua addon tests (`tools/addon-tests/`):** `test_p062.lua`, `test_aep_celestite.lua`, `test_bag_readiness.lua`, `test_job_history.lua`, `test_logger.lua`, `test_ingest.lua`.
- **Node tests (`site/tests/*.test.mjs`):** data loading, joins, routing engine, lineup scoring, partial refresh, ticker, missions, recipes, stats, and spells.
- **Packaging & scrub tests (`packaging/`):** `test_packaging.py`, `test_sync_characterinfo.py`, and `scrub_check.py`.
- **Playwright E2E tests (`site/tests/e2e_*.py`):** `e2e_v110.py` (asserts zero `/data/*` requests, active character radar chart, 6-tab Stats remodel), `e2e_stats_skills.py`, `e2e_battle_stats.py`, `e2e_ascension.py`, `e2e_browser.py`, `e2e_lineups.py`, `e2e_recipes.py`, `e2e_notes_tree.py`, `e2e_autorefresh.py`, `e2e_partial_refresh.py`, `e2e_changes.py`, `e2e_ticker.py`.

On Linux/macOS/Git Bash, `site/tests/run_all.sh` runs the full sequence (ref.db check, fixtures, packaging, Python unittest, `node --test`, and Playwright E2E if Playwright is installed). The tests use a synthetic character (`Testchar`) generated by `site/tests/fixtures/make_fixtures.py` (`--check` fails if the fixtures and generator diverge). `test_build_ref.py` needs a Windower `res\` folder via `FFXI_RES_DIR` or skips those tests.
