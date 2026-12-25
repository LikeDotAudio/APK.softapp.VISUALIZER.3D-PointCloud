# VISUALIZER.3D-PointCloud contracts

This repository has no code. The contracts below are kept elsewhere and name this folder.

## Launcher contract

`PODS/POD.THIN/OS/Scanalyzer 3D/display.json` says `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.3D-PointCloud"`. `launcher_mirrors()` and `walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235`, `:270`) then take the display's name, icon, description, group and stage as this folder's manifest.

## Window

| Item | Value |
| --- | --- |
| Display id | `Scanalyzer_3D` |
| Topic | `APK.audio/Gui/Display/Scanalyzer_3D` |
| Route | `#/scanalyzer-3d` |
| Group | Data Process / 2 · Views, stage 10 |
| App | `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/cloud` |

## Viewer contract

The window frames VISUALIZER.Like.audio `3d.html` over `viz.like.audio/host@1` (`SCANALYZER.Like.audio/Web_Front/src/components/CloudTab/CloudTab.tsx:92`). See that repository's CONTRACTS.

Each sample is one flat record with the fields of `CLOUD_FEATURES` (`components/CloudTab/cloudRecords.ts`); a missing number is `null`. `Depth` shows a group and its subgroups on one axis.
