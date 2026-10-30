# Principles — DATABASE.Favorites

This repository is a launcher manifest; the code it opens lives in the Scanalyzer (`PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src`). Anchors below are in that tree. Ecosystem rules: the APK.audio root's `Documentation/🏛Philosophy/`.

| Principle | Kept by |
|---|---|
| **A folder says what it is by dropping a `display.json` in.** This repository is only that. | `display.json`; read by `walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/server.py` |
| **User data is not cache.** Stars live in their own `favorites.json` at the library root, never inside the rebuildable scan manifest. | `favorites.ts:6` `FAVORITES_FILE` |
| **Identity is the path, not the name** (every drum folder has a `Kick.wav`). | `favorites.ts:16` `favoriteKeyOf()` |
| **One writer, whole file.** `App.tsx` owns the map and rewrites the file, debounced. | `App.tsx:175` `persistFavorites()` |
| **Degrade, and say so.** No writable root → stars live in `localStorage` (`scanalyzer_favorites_v1`) and the failed write is logged "favorites live in this session only". | `favorites.ts:11`, `App.tsx:193` |

## Where it falls short
- `favorites_version` is written (`favorites.ts:7`) but `parseFavorites()` (`favorites.ts:43`) does not check it.
- The manifest's `description` says "local sidecars"; the code writes one file per library root.
- `dataChannels` names `apkos/scanalyzer/handoff`, which nothing publishes or subscribes to; the hand-off is `postMessage`.
- The same id `Scanalyzer_Favorites` is also declared by `PODS/POD.THIN/OS/Scanalyzer Favorites/display.json`, which is the copy the OS display list carries.
