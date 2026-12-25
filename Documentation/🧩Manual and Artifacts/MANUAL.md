# 3D Point Cloud manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

The 3D Point Cloud window places each scanned sound in space by three measured values. You fly through the cloud.

This repository holds no program. It marks the place of the **3D Point Cloud** tile. The screen is part of SCANALYZER.

## Before you start

- The operating system shell must run.
- SCANALYZER must have a sample collection.

## Start the window

1. Open the operating system shell.
2. Open the Launch Pad.
3. Press the **3D Point Cloud** tile.

## The screen

![The screen that the 3D Point Cloud tile opens, with no data](../%F0%9F%93%B8Shots/3d-point-cloud-screen.png)

The picture shows the window with no samples and no host data. The bottom row is the Scanalyzer footer.

## Operate the window

1. Scan or load a sample collection in Scanalyzer.
2. Open the **3D Point Cloud** tile.
3. Select the X, Y and Z fields in the top bar.
4. Select colour, size and shape fields, if you want them.
5. Move the view with the mouse.
6. Click a point to hear or inspect that sample.

The app keeps your selections. The cloud opens as you left it.

## Troubleshooting

| Problem | Cause | Action |
| --- | --- | --- |
| "The data sent has no records." | No samples are loaded or selected | Scan a folder, or widen the scope |
| The tile is missing | The Launch Pad snapshot is old | Run `python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py` |
| The window shows no viewer | The viewer files are not served | Check VISUALIZER.Like.audio `dist/` |

## Limits

- The window shows only the samples that SCANALYZER sends to it.
- To change the tile, edit the display file of the operating system, not this repository.
