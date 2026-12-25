# DATABASE.Favorites contracts

## The launcher pointer

| Contract | Kept at |
|---|---|
| The OS display names this folder: `"launcher": "APK:Softapps/DATABASE/DATABASE.Favorites"` | `PODS/POD.THIN/OS/Scanalyzer Favorites/display.json` |
| The walker reads that display as this folder's manifest | `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235` `launcher_mirrors()`, `:262` `launcher_mirror()`, `:270` `walk_project()` |
| Fields copied: `name, icon, description, group, subGroup, stage, role, feeds, requires` | `apps.py:231-232` `LAUNCHER_FIELDS`, `:254` |
| Route added: `"#/scanalyzer-favorites"` (the display id, lowercased, non-alphanumerics to `-`) | `apps.py:255-257`; `OS/core/route/route.js:79` `OS.routeSlug` |
| The path matches as a suffix, so a checkout and an image find the same folder | `apps.py:262-267` |
| A `display.json` in this folder would win over the OS display | `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:270` |

## What the window shows

`APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/favorites`. `favorites` is one of `TAB_IDS` (`Web_Front/src/App.tsx:42`). The OS display declares the topic `APK.audio/Gui/Display/Scanalyzer_Favorites`.

## Audit coverage

This repository holds no source, config or script file: only `README.md` and `Documentation/`. The OS display `Scanalyzer Favorites/display.json` and `apps.py:231-285` were read to check the entries. `README.md` and the other documentation pages were not audited.
