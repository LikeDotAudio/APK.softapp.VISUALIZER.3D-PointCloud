# 3D Point Cloud Visualizer (`VISUALIZER.3D-PointCloud`)

> **Type**: `visualizer` Softapp Launcher Manifest Entry  
> **Target App Route**: `APK:Softapps/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/cloud`

---

## 📌 Architectural Purpose & Role

This directory serves as a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher.

### Why this directory contains no standalone executable source code:
- **UI & Frontend Implementation**: Built directly within the consolidated Single-Page Application (SPA) frontend in [`Scanalyzer.Like.audio`](../SCANALYZER.Like.audio/Web_Front) and loaded via deep-link routes (e.g. `APK:Softapps/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/cloud`).
- **Backend / DSP Engine**: Feature extraction and data processing are handled by high-performance Rust WASM engines in `oaRustCore` or centralized Python MQTT storage services.
- **Manifest Definition**: This folder registers `3D Point Cloud Visualizer` on the WebPortal launch grid via `display.json`.

---

## ⚙️ Manifest Metadata

- **Description**: EXECUTION: DEVICE UNDER TEST — Interactive 3D spatial point cloud. Every scanned sample placed in 3D space by measured acoustic features.
- **Arrays In**: `['spatial_3d_coords', 'group_color_palette']`
- **Data Out**: `['selected_point', 'orbit_camera_state']`
- **Data Channels**: `['APK.audio/Gui/Display/Scanalyzer_3D', 'apkos/scanalyzer/handoff']`
