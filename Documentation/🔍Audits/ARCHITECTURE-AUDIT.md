# 🔍 Architecture audit — DATABASE.Favorites (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A launcher place for the Scanalyzer Favorites screen: only `README.md` and its wiki, no manifest and no code. The tile is generated from the OS display `PODS/POD.THIN/OS/Scanalyzer Favorites/display.json` via its `"launcher"` field. Everything was read.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| POD.THIN/OS `Scanalyzer Favorites` display | that display's `"launcher": "APK:Softapps/DATABASE/DATABASE.Favorites"`, read by `launcher_mirrors()` / `walk_project()` in WEB.OsApi | Conformist (the OS display is the one source) |
| SCANALYZER.Like.audio | the window frames `…/Web_Front/dist/index.html?solo=1#/favorites`; Scanalyzer links here via `02_DATABASES/DATABASE.Favorites` | Customer (coupling is the parent's) |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | no file reference out; the OS display points here, not the reverse |
| Boundary Integrity | 3 | nothing to adapt |
| Duplication Control | 3 | the duplicate `display.json` was removed (commit `dde5f69`) |
| Testing & Contracts | 3 | smoke 1/1; nothing executable to test |
| Change management | 3 | the removal names the commit holding the old copy (`e1f1f04`) and how to move the folder |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Meets the standard.** The drifting copy of the OS display was deleted (LOOSE-softapps-12-softapp-folders, commit `dde5f69`); one manifest, owned by the OS, generates the tile.
2. **Change path documented.** `README.md` "Change it" names the one file to edit and the snapshot to regenerate (`build_os_manifests.py`), and says that moving this folder means changing the display's `launcher`.
3. The architecture page's suffix-match note (checkout vs image path) is the only thing that would break silently on a rename; it is written down.
