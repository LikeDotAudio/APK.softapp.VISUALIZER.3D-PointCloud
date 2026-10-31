# 🔍 Architecture audit — VISUALIZER.3D-PointCloud (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A launcher place only: this README and its wiki, no manifest and no code. The tile is generated from the OS display `POD.THIN/OS/Scanalyzer 3D/display.json` (`"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.3D-PointCloud"`), which frames the Scanalyzer's `#/cloud` screen. Whole repo read.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| OS display `Scanalyzer_3D` | names this folder in its `launcher` key; `launcher_mirrors()` in WEB.OsApi turns it into this folder's manifest | Customer (the OS display is the single source) |
| SCANALYZER.Like.audio | the screen itself; its `SUITE/suite.json` lists this folder by portal path (the old `08_VISUALIZERS` symlink is gone, `1dc4f43`) | Supplier of the screen |
| MQTT bus | none | — |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | Holds nothing another repo must read; its position is referenced by one key in the OS display. |
| Boundary Integrity | 3 | No interface of its own. |
| Duplication Control | 3 | Its copy of the OS display was removed on 2026-10-30 because the two drifted (README; old copy at commit `6e32b09`). |
| Testing & Contracts | 3 | Nothing executable; `build_os_manifests.py --check` verifies the generated snapshot. |
| Change management | 3 | README says exactly where to change the tile and what moving the folder requires. |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Meets the standard.** One source (the OS display), a generated tile, and a README that points at it. VISUALIZER.5D-MultiVector followed this pattern on 2026-10-30.
2. **Note:** the Scanalyzer's `08_VISUALIZERS/` symlink to this folder was replaced by a `SUITE/suite.json` entry (`1dc4f43`); no file reference remains.
