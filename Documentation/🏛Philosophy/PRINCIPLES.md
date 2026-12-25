# Principles, VISUALIZER.3D-PointCloud

1. **One source per window.** `PODS/POD.THIN/OS/Scanalyzer 3D/display.json` is the only description of `Scanalyzer_3D`; this folder holds no copy. A copy with the same id and topic drifted, so it was removed.
2. **The tile stays where people look.** The folder is kept and the display names it with `"launcher"` (`launcher_mirrors()`, `WEB.OsApi/SRC/osapi/apps.py:235`).
3. **A pointer points by route.** The generated tile carries `"route": "#/scanalyzer-3d"`, and the Launch Pad opens that window.
4. **The view is a viewer, the meaning is the host.** The drawing is VISUALIZER.Like.audio `3d.html`; SCANALYZER decides what each sample means (`components/CloudTab/CloudTab.tsx:92`).
