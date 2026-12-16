# Recording samples with sidechain

Sidechain recording captures audio from a mic, input or another track in your DAW onto a Sampler pad. The Sampler has a `Sidechain In` auxiliary audio input bus. Route an input or track to that bus, then record it onto a pad.

![Sampler pads in armed state](https://raw.githubusercontent.com/codenamegary/basic-sampler-vst/main/screenshot-rec-armed.png)

## Record a sample

1. Route a track to the Sampler's `Sidechain In` input. See [Host setup](#host-setup).
2. Hold `Ctrl` (macOS: `Cmd`) to arm the pads. Pads show their armed state.
3. Press and hold a pad. Recording starts on that pad.
4. Record through your mic.
5. Release the pad to stop. The sample is stored on the pad.

You can also hold the `Rec` button in the inspector to record onto the selected pad.

Limits: 60 seconds per capture. Recorded audio is stored in the DAW project state, not as a WAV file.

## Sidechain status LED

The header has a `SIDECHAIN` LED. Click it to open this page.

- Green: the host reports the `Sidechain In` aux input bus as active.
- Dark: the host has not activated the aux input bus.

The LED shows bus activation only. It does not show audio level or routing.

While recording, the waveform screen shows a small blinking red LED in the corner.

## Host setup

- [Ableton Live](Sidechain-Setup-Ableton-Live)
- [REAPER](Sidechain-Setup-REAPER)
- [FL Studio](Sidechain-Setup-FL-Studio)
- [Logic Pro](Sidechain-Setup-Logic-Pro)
- [Studio One](Sidechain-Setup-Studio-One)
- [Cubase](Sidechain-Setup-Cubase)

## Troubleshooting

### Sidechain LED is dark

The host has not activated the `Sidechain In` bus. Open the host setup page for your DAW and enable the plugin's extra input bus or sidechain input.

### Sidechain LED is green, but recording captures nothing

The bus is active but no audio reached it. Check:

- The source track is routed to the `Sidechain In` aux bus, not only the main `Audio In` bus.
- The source track is playing audible audio.
- The source track is not muted or at zero level.
- The capture is not completely silent. Silence is ignored.

### Recording stops with no sample

The pad stays unchanged when the capture is empty or silent. Check routing and play the source track again.

Back to [Home](Home).
