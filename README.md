# Favorites (`DATABASE.Favorites`)

> **Type**: `web` Softapp Launcher Manifest Entry — a `display.json` and this README, no code
> **Target App Route**: `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/favorites`

---

## 🧩 Architectural Role
* **Family**: Softapps · `DATABASE`
* **Category**: `Scanalyzer` group, sub-group `3 · Inspect` (`display.json`)
* **Pipeline Stage**: `10` — Device Under Test (`display.json` `"stage": "10"`)

---

## 📌 What this folder is

A manifest that points at the **Favorites** tab of the Scanalyzer web app (`PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front`). There is no source here; everything below lives in that app. `?solo=1` hides the Scanalyzer's own header and tab strip so the tab can be one OS window (`Web_Front/src/soloWindow.ts`).

### What the Favorites tab does (`Web_Front/src/App.tsx`, `Web_Front/src/favorites.ts`)
* `favorites` is in the app's `TAB_IDS`, so this route really opens it. The tab is the Examiner over the current (scoped, filtered) rows **intersected with the starred set**.
* A favourite is keyed by the sample's **relative path**, never its bare name (every drum folder has a `Kick.wav`), and stored in memory as `path → favorited_unix`.
* Saves are debounced 500 ms and written as **`favorites.json` at the library root, beside `sample_cloud_manifest.json`, never inside it** — re-scans regenerate the manifest and must not lose stars. The desktop (Tauri) build writes it with `write_root_text`; the browser writes it through the File System Access handle when it holds a read-write grant.
* Every save also goes to `localStorage` under `scanalyzer_favorites_v1`, the fallback for the demo pack, dropped `.PEAK`s or a refused grant.
* The file carries `favorites_version: 1`, but `parseFavorites()` does not check it: any document with a `favorites` array is read, and unreadable text gives an empty set.

### How the OS sees this folder
* The OS launcher entry is **`PODS/POD.THIN/OS/Scanalyzer Favorites/display.json`**, which carries the same id `Scanalyzer_Favorites` and the same route; it is that copy that appears in `OS/system/displays.json`.
* The Softapps walker (`PODS/POD.THIN/WEB.OsApi/SRC/server.py`, `walk_project()`) reads `entry`, `tech`, `name`, `icon`, `description`, `stage`, `role`, `feeds`; this `display.json` has no `entry` and the folder no page, so it would list as a **folder** app. `app`, `kind`, `arraysIn`, `dataOut`, `dataChannels` are read by neither reader. The generated `OS/system/project-apps.json` (2026-10-26) does not list it.

---

## ⚙️ Manifest Metadata (as declared)

- **Description**: EXECUTION: DEVICE UNDER TEST — Starred sample inspector and crate-digging favorite manager. Star lists are saved directly to local sidecars. *(In the code it is one `favorites.json` per library root plus a `localStorage` mirror, not per-file sidecars.)*
- **Arrays In**: `['starred_sample_list']`
- **Data Out**: `['favorites_manifest']`
- **Data Channels**: `['APK.audio/Gui/Display/Scanalyzer_Favorites', 'apkos/scanalyzer/handoff']` — nothing in the tree publishes or subscribes to `apkos/scanalyzer/handoff` (searched `.ts .tsx .js .py .rs`, 2026-10-30); the hand-off is `postMessage` of `{ apkos: 'scanalyzer', … }` to the parent frame.

---

## 🚀 Usage & Integration
* **Run / build / test**: nothing to run here. Build the Scanalyzer `Web_Front` to get `dist/index.html`.
* **Remote Repository**: `https://github.com/LikeDotAudio/APK.softapp.DATABASE.Favorites.git`

---

## 🏛 Philosophy
What the Favorites code it points at does:

* **User data is not cache.** Stars live in their own file with their own lifecycle, never inside the rebuildable scan manifest (`favorites.ts` header).
* **Identity is the path, not the name** (`favoriteKeyOf()` in `favorites.ts`).
* **One writer.** The favourites map is owned by `App.tsx` alone and the whole file is rewritten, last write wins.
* **Degrade, and say so.** With no writable root the stars still live in `localStorage`, and a failed disk write is logged as "favorites live in this session only" (`persistFavorites()` in `App.tsx`).
* **A folder says what it is by dropping a `display.json` in** — this repository is only that, and its manifest is duplicated by the OS's own `Scanalyzer Favorites/display.json`.

## 🛣 Plans
Plans live only in `Documentation/🛣Roadmap/roadmap.htm` at the APK.audio root.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).
