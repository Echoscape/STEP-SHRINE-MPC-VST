# ECHOSCAPE Step Shrine

**A step-sequencer synth for the Akai MPC in retro diner neon.** Pitch, velocity, gate, chord and mod lanes of up to 32 steps, each with its own length and direction, play a six-voice synth with delay and reverb. The sequence runs with the MPC; with the MPC stopped, hold a pad.

![Play page](previews/Step-Shrine_PLAY.png)

## Download

Version 1.2.0:

| File | For | Size |
|---|---|---|
| [Step-Shrine-1.2.0-MPC-Gen1-arm32.zip](releases/Step-Shrine-1.2.0-MPC-Gen1-arm32.zip) | 32-bit MPCs (Live, Live II, One, X, Key, Force) | 7.0 MB |
| [Step-Shrine-1.2.0-MPC-Gen2-arm64.zip](releases/Step-Shrine-1.2.0-MPC-Gen2-arm64.zip) | 64-bit MPCs (Live III and other newer models) | 7.1 MB |

Older versions are in [`releases/`](releases/).

## New in 1.2.0

- **New pages you can read at a glance:** draw notes, loudness, note lengths and chords straight on the steps, and watch each lane play.
- **24 scales** (14 new), picked from a page that shows their notes on a keyboard.
- **Mod matrix:** six patch cables and two LFOs.
- **Velocity and gate on one page.**
- Filter and envelope are drawn as you change them.
- Six new presets.
- Projects made with 1.1 sound the same. Scale changes recorded as automation in 1.1 land on other scales, because there are more of them now.

## New in 1.1.0

- The sequence can follow a chord progression, with nine to choose from.
- Chords are always built from the scale, and pads stay in key. Set Pads to Transpose for the old behaviour.

## Pages

![Scales, key and chords](previews/Step-Shrine_SCALES.png)

![Pitch steps](previews/Step-Shrine_PITCH.png)

![Velocity and gate](previews/Step-Shrine_VEL-GATE.png)

![Chords and mod lane](previews/Step-Shrine_CHORD-MOD.png)

![Wave and filter](previews/Step-Shrine_SOUND.png)

![Envelope, delay and reverb](previews/Step-Shrine_SHAPE.png)

![Patch cables](previews/Step-Shrine_MATRIX.png)

## Install on the MPC

The easiest way is the [ECHOSCAPE Plugin Store](https://echoscape.github.io/Echoscape-MPC-plugin-manager/). By hand:

1. On the MPC: **Preferences > Enhancements (Beta)**, turn on **Enable Enhancements** and **External Plugin Support** (MPC OS 3.10.1 or later).
2. Unzip the download for your MPC: **Gen1** is for Live, Live II, One, One+, X, Key and Force (32-bit), **Gen2** for the newer 64-bit models such as Live III.
3. Delete the old `ECHOSCAPE - VST - Step Shrine` folder from `VST2 Plugins` on the MPC's drive, then copy the new one in.
4. Restart the MPC and load Step Shrine as an instrument.

More from ECHOSCAPE: [Plugin Store](https://echoscape.github.io/Echoscape-MPC-plugin-manager/) · https://thumper1.bandcamp.com · https://ko-fi.com/jamiestarrmusic
