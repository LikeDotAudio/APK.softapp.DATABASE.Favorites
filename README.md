# ⭐ Favorites (`DATABASE.Favorites`)

> **Type**: Softapp launcher place — this README and its wiki, no manifest and no code.
> **The window**: OS display `Scanalyzer_Favorites` — [`PODS/POD.THIN/OS/Scanalyzer Favorites/display.json`](../../../OS/Scanalyzer%20Favorites/display.json)

The Launch Pad shows a **Favorites** tile in this folder. The tile is **generated from the OS display**, not described here: `PODS/POD.THIN/OS/Scanalyzer Favorites/display.json` says `"launcher": "APK:Softapps/DATABASE/DATABASE.Favorites"`, and the walker (`launcher_mirrors()` / `walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`) takes that display's name, icon, description, group and stage as this folder's manifest, with `"route": "#/scanalyzer-favorites"`. Opening the tile opens the OS window (`OS/Window Manager/launch-app`), which frames the page `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/favorites`.

Until 2026-10-30 this folder carried its own `display.json`, a copy of the OS display with the same id and topic; the two drifted, so the copy went (LOOSE-softapps-12-softapp-folders). It and the README that described it are at commit `e1f1f04`.

## Change it

Edit `PODS/POD.THIN/OS/Scanalyzer Favorites/display.json` — the one source — then regenerate the Launch Pad snapshot (`python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`). Moving this folder means changing that display's `launcher`.

**Remote repository**: `https://github.com/LikeDotAudio/APK.softapp.DATABASE.Favorites.git` — a submodule of the monorepo.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 2/2 since 2026-11-12 00:15 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).

## Manual, contracts, character, ideas

- [Manual](Documentation/🧩Manual%20and%20Artifacts/MANUAL.md) (Simplified Technical English)
- [Contracts](Documentation/🤝Standards%20and%20Protocols/CONTRACTS.md)
- [Character](Documentation/🏛Philosophy/CHARACTER.md)
- [Development ideas](Documentation/💡Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)
