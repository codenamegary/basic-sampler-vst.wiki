# Sidechain setup: Studio One

> Unverified: this page was drafted from vendor documentation. Not tested in Studio One with this plugin.

## Goal

Route an audio track to the Sampler's `Sidechain In` aux input bus.

## Steps

1. Load the Sampler on its track.
2. Open the Sampler plugin window. Click `Sidechain` in the plugin header or control area to enable sidechain input.
3. Choose the Sampler's `Sidechain In` input if a chooser appears.
4. Select the source track in the Mixer. Add a send to the Sampler track and set the send destination to the sidechain input.
5. Arm the pads, press and hold a pad, play the source track, then release the pad.

The `Sidechain` button in the plugin window must be enabled before the send target appears.

## Check

- The `SIDECHAIN` LED is green.
- [Recording samples with sidechain](Recording-Samples-with-Sidechain) covers recording and troubleshooting.
