# Architecture — DATABASE.Favorites

## What is here
`display.json` (id `Scanalyzer_Favorites`, group `Scanalyzer`, sub-group `3 · Inspect`, stage `10`) and documentation. No code.

## How it is opened
`app` = `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/favorites`.
- `#/favorites` is in the Scanalyzer's `TAB_IDS` (`SCANALYZER.Like.audio/Web_Front/src/App.tsx:33`), so the route opens the Favorites tab.
- `?solo=1` (`SCANALYZER.Like.audio/Web_Front/src/soloWindow.ts`) hides the Scanalyzer's header and tab strip; the OS window carries the title.

Two readers see this manifest: the Softapps walker (`walk_project()` in `WEB.OsApi/SRC/server.py` — reads `entry`, `name`, `icon`, `description`, `stage`, `role`, `feeds`, `group`; no `entry` here, so it lists as a folder app) and `list_displays()`, which walks `OS/` only — there the twin `OS/Scanalyzer Favorites/display.json` is what appears.

## What the screen does
The Examiner over the current (scoped, filtered) rows intersected with the starred set. Stars are `path → favorited_unix`; saved debounced 500 ms to `favorites.json` beside `sample_cloud_manifest.json` (Tauri: `write_root_text`; browser: File System Access handle with a read-write grant), mirrored to `localStorage`.

## Files
| File | Role |
|---|---|
| `display.json` | launcher manifest |
| `README.md` | front door |
| `Documentation/` | this wiki |
