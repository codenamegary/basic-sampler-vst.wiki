# Sidechain setup: FL Studio

> Unverified: this page was drafted from vendor documentation. Not tested in FL Studio with this plugin.

## Goal

Route an audio track to the Sampler's `Sidechain In` aux input bus.

## Steps

1. Load the Sampler in the Channel Rack.
2. Select a Mixer track for the source audio and note its Mixer track number.
3. Open the Sampler Plugin Wrapper settings.
4. Find the `Connections` section for audio inputs and outputs. Its tab label varies by FL Studio version.
5. Confirm FL Studio lists two input pairs for the Sampler. If not, use `Refresh plugin properties`.
6. Right-click the input field for the second input pair (`Sidechain In`) and choose the Mixer track number of the source.
7. If the sidechain input is marked inactive, enable `Process inactive inputs and outputs` in the wrapper.
8. Arm the pads, press and hold a pad, play the source track, then release the pad.

The FL Studio manual notes that `Auto map inputs` applies only to plugins in Mixer effects slots because instrument channels do not receive audio input. If your FL Studio version does not list input fields for an instrument channel, direct sidechain routing to the Sampler is not available in that build. Report the FL Studio version and what you see if you find a working path.

## Check

- The `SIDECHAIN` LED is green.
- [Recording samples with sidechain](Recording-Samples-with-Sidechain) covers recording and troubleshooting.

## Reference

FL Studio Plugin Wrapper manual: https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/wrapper.htm
