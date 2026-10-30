# VISUALIZER.3D-PointCloud architecture

## Using it

Open the Scanalyzer "3D Point Cloud Visualizer" screen from the OS desktop window **Scanalyzer 3D**, or browse to

```
APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/cloud
```

on a host serving the built Scanalyzer. Without `?solo=1` the full app opens on the same tab, with
its own header and tab strip.

## Files

| File | Role |
|---|---|
| `display.json` | The manifest: `id` `Scanalyzer_3D`, `group` Scanalyzer, `subGroup` 2 · Views, `stage` 10, `kind` `visualizer`, `app` (the deep link), `topic` `APK.audio/Gui/Display/Scanalyzer_3D` |
| `README.md` | Front door |

The Scanalyzer's hub folder `SCANALYZER.Like.audio/08_VISUALIZERS/` links back to this folder with a
symlink.

## How the screen is reached

```
OS desktop window "Scanalyzer 3D"
  └─ iframe APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html
        ?solo=1        → soloWindow.ts: hide header/tabs, hand-offs go to the shell
        #/cloud         → App.tsx tabFromHash() → CloudTab/CloudTab.tsx
Launcher (project-apps.json) → this folder, as a `folder` app (no `entry`)
```

The screen's code, data and tests live in `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front`; see that repository's own wiki.
