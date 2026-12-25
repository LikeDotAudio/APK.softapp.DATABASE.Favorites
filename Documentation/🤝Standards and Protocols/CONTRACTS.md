# DATABASE.Favorites contracts

## The launcher pointer

| Contract | Kept at |
|---|---|
| The OS display names this folder: `"launcher": "APK:Softapps/DATABASE/DATABASE.Favorites"` | `PODS/POD.THIN/OS/Scanalyzer Favorites/display.json` |
| The walker reads that display as this folder's manifest | `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235` `launcher_mirrors()`, `:270` `walk_project()` |
| Fields copied: `name, icon, description, group, subGroup, stage, role, feeds, requires` | `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py` `LAUNCHER_FIELDS` |
| Route added: `"#/scanalyzer-favorites"` (the display id, lowercased, non-alphanumerics to `-`) | `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235`; `OS/core/route/route.js:79` `OS.routeSlug` |
| The path matches as a suffix, so a checkout and an image find the same folder | `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py` `launcher_mirror()` |
| A `display.json` in this folder would win over the OS display | `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:270` |

## What the window shows

`APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/favorites`. `favorites` is one of `TAB_IDS` (`Web_Front/src/App.tsx:42`). The OS display declares the topic `APK.audio/Gui/Display/Scanalyzer_Favorites`.
