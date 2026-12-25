# Architecture, VISUALIZER.3D-PointCloud

| Piece | Where |
| --- | --- |
| The window | `PODS/POD.THIN/OS/Scanalyzer 3D/display.json`, id `Scanalyzer_3D` |
| What it opens | `SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/cloud` |
| The host tab | `SCANALYZER.Like.audio/Web_Front/src/components/CloudTab/CloudTab.tsx:92` |
| The viewer | VISUALIZER.Like.audio `dist/3d.html`, found by `Web_Front/src/vizBase.ts` |
| This folder's tile | generated from the display's `"launcher"` by `launcher_mirrors()` in `WEB.OsApi/SRC/osapi/apps.py` |
| Snapshot | `PODS/POD.THIN/OS/system/project-apps.json`, written by `WEB.OsApi/SRC/build_os_manifests.py` |

```
Launch Pad tile (this folder) -> route -> OS window -> SCANALYZER tab CloudTab
        -> frame 3d.html <- records over viz.like.audio/host@1
```

`vizBase.ts` tries the relative path to the viewers, then the published copy on apk.audio.
