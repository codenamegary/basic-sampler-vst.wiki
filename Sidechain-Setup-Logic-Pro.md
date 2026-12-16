# Sidechain setup: Logic Pro

> Unverified: this page was drafted from vendor documentation. Not tested in Logic Pro with this plugin.

## Current status

Logic Pro loads Audio Units (AU), not VST3. The Sampler ships as VST3 only. Logic Pro cannot load the Sampler directly today. There is no AU build in this repository.

## Possible path

Use a VST3 host that exposes an Audio Unit to Logic Pro, such as Blue Cat PatchWork or DDMF MetaPlugin. Sidechain routing depends on the wrapper.

1. Insert the wrapper on an instrument track in Logic Pro.
2. Load the Sampler VST3 inside the wrapper.
3. Check if Logic Pro shows a sidechain input for the wrapper. Select `Sidechain In` if the wrapper lists the Sampler inputs.
4. Route the source track to the wrapper's sidechain input with Logic Pro's sidechain routing.
5. Arm the pads, press and hold a pad, play the source track, then release the pad.

If the wrapper does not expose a sidechain input, sidechain recording is not possible through it.

## Check

- The `SIDECHAIN` LED is green.
- [Recording samples with sidechain](Recording-Samples-with-Sidechain) covers recording and troubleshooting.

## Alternative

Request AU support in the repository issues: https://github.com/codenamegary/basic-sampler-vst/issues
