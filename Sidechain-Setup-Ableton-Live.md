# Sidechain setup: Ableton Live

> Unverified: this page was drafted from vendor documentation. Not tested in Ableton Live with this plugin.

## Goal

Route an audio track to the Sampler's `Sidechain In` aux input bus.

## Steps

1. Load the Sampler VST3 on a MIDI track.
2. Create or select an audio track with the audio you want to record.
3. In the source track's routing, set `Output Type` to the Sampler track.
4. Set `Output Channel` to the Sampler's sidechain input (`Sidechain In`).
5. Open the Sampler and hold `Ctrl` (macOS: `Cmd`).
6. Press and hold a pad, play the source track, then release the pad.

If `Sidechain In` is not listed, check that Live is using the VST3 version of the Sampler and that the plugin is loaded on a MIDI track.

## Check

- The `SIDECHAIN` LED is green.
- [Recording samples with sidechain](Recording-Samples-with-Sidechain) covers recording and troubleshooting.

## Reference

Ableton Live manual, routing and I/O: https://www.ableton.com/en/live-manual/12/routing-and-i-o/
