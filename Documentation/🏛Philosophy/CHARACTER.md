# VISUALIZER.3D-PointCloud character

**What it cares about:** one description of each window. This folder is deliberately empty of code.

## Voice

The README says plainly what the folder is: "Softapp launcher place — this README and its wiki, no manifest and no code."

From the host code for this window: "A missing number is sent as null, not 0: the viewer puts it at the centre of its axis rather than at the bottom (absent is not \"lowest\")." (`CloudTab/cloudRecords.ts`).

## Odd choices

- A repository that exists so that a tile has a home.
- The tile is generated from a display file in the operating system, not from this folder.

## Scars

This folder once had its own `display.json`, a copy of the operating system display. The two drifted, so the copy was removed (commit `6e32b09` holds it). The cloud used to be drawn inside Scanalyzer. ROAD-3571 made it a generic viewer that Scanalyzer frames and feeds.
