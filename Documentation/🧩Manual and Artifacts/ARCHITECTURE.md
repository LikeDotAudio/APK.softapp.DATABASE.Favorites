# Architecture — DATABASE.Favorites

| Piece | Where |
|---|---|
| The window | `PODS/POD.THIN/OS/Scanalyzer Favorites/display.json` — id `Scanalyzer_Favorites`, topic `APK.audio/Gui/Display/Scanalyzer_Favorites` |
| What it opens | the page `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/favorites` |
| This folder's tile | generated: that display's `"launcher": "APK:Softapps/DATABASE/DATABASE.Favorites"`, read by `launcher_mirrors()` and used by `walk_project()` as the manifest of a folder with no `display.json` of its own (`PODS/POD.THIN/WEB.OsApi/SRC/server.py`) |
| Snapshot | `PODS/POD.THIN/OS/system/project-apps.json`, written by `PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/build_os_manifests.py` |

The match is on the portal path as a suffix of the walked path, so the same `launcher` finds this folder in a checkout (`PODS/POD.THIN/Softapps/DATABASE/DATABASE.Favorites`) and in the image (`Softapps/DATABASE/DATABASE.Favorites`).
