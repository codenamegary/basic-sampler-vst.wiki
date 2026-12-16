# Sidechain setup: Cubase

> Unverified: this page was drafted from vendor documentation. Not tested in Cubase with this plugin.

## Goal

Route an audio track to the Sampler's `Sidechain In` aux input bus.

## Steps

1. Insert the Sampler as a VST instrument on an instrument track.
2. Open the Sampler plugin window.
3. Click `Activate Side-Chaining` in the plugin header. Cubase shows this button when the VST3 instrument declares a sidechain bus.
4. Open `Set up Side-Chain Routing` in the plugin control panel.
5. Select the `Sidechain In` input if there is more than one input.
6. Add a sidechain source and select the track with the audio to record. Set level, pre/post-fader, and channel settings as needed.
7. Arm the pads, press and hold a pad, play the source track, then release the pad.

If `Activate Side-Chaining` is missing, your Cubase version does not expose sidechain inputs for this VST3 instrument.

## Check

- The `SIDECHAIN` LED is green.
- [Recording samples with sidechain](Recording-Samples-with-Sidechain) covers recording and troubleshooting.
