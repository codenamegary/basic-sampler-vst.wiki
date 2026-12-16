# Sidechain setup: REAPER

> Unverified: this page was drafted from vendor documentation. Not tested in REAPER with this plugin.

## Goal

Route an audio track to the Sampler's `Sidechain In` aux input bus.

## Steps

1. Insert the Sampler on a track. This is the destination track.
2. Open the destination track's `Route` window. Set `Track channels` to `4`.
3. Open the Sampler FX window. Click the pin connector button (`I/O` or `2 in 2 out`), or right-click the plugin and choose `FX pin connector`.
4. Route track channels `3` and `4` to the plugin's second stereo input bus (`Sidechain In`). Keep track channels `1` and `2` on the first input bus if needed.
5. On the source track, open `Route` and add a send to the Sampler track. Set the send destination channels to `3/4`.
6. Arm the pads, press and hold a pad, play the source track, then release the pad.

If the pin connector does not label buses, the second stereo input pair is the aux bus.

## Check

- The `SIDECHAIN` LED is green.
- [Recording samples with sidechain](Recording-Samples-with-Sidechain) covers recording and troubleshooting.
