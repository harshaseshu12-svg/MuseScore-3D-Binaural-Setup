# MuseScore-3D-Binaural-Setup-MACOS
This repo will teach you how to run a full 3D binaural workflow in MuseScore Studio. It is preferable to use the latest versions of all software.


# Free 3D Binaural Spatial Audio Kit for MuseScore Studio (macOS)

Bring full 3D headphone panning and automated circular orbits into **MuseScore Studio** using 100% free tools—no paid DAWs or spatial audio subscriptions required.

## What Is Included in This Kit
* **`s1(2).els`**: A pre-wired Kushview Element session with `dearVR PRO 2`, `MIDI LFO`, and `IAC Driver` controller mappings ready to load.
* **`dem-dlb-atmos-p1.mscz`** *(optional)*: A starter MuseScore Studio template with `KV-Element-FX` already loaded on a track and default reverb bypassed.

---

## Step 1: Download & Install the 5 Free Tools

1. **[MuseScore Studio](https://musescore.org/en/download)** — Free notation software (also available via [MuseHub](https://www.musehub.com/app/musescore-studio)).
2. **[dearVR PRO 2](https://www.sennheiser.com/en-us/immersive/dear-reality)** — Free 3D spatializer plugin from Sennheiser via newsletter signup (VST3/AU).
3. **[Kushview Element](https://kushview.net/element/download/)** — Free modular plugin wrapper (`KV-Element-FX`) on the Public tier or [GitHub](https://github.com/kushview/element).
4. **[MIDI LFO (NULL JSFX)](https://github.com/koulaxizis/null-jsfx/releases)** — Open-source VST3 LFO generator (also on [nulljsfx.tech](https://nulljsfx.tech/plugins/midi-lfo/)).
5. **[BlackHole 2ch](https://existential.audio/blackhole/)** — Free macOS virtual audio driver (or install via [GitHub](https://github.com/existentialaudio/blackhole) / `brew install blackhole-2ch`). An additional install method is to find an         existing free installer online. One can be found at [Filehorse](https://www.filehorse.com/mac/download-blackhole-2ch/download/).

> **macOS Gatekeeper Tip:** If macOS blocks the un-notarized NULL JSFX installer or `.vst3` files, open **Terminal** and run:
> ```bash
> sudo xattr -cr "/Library/Audio/Plug-Ins/VST3/NULL JSFX"
> ```

---

## Step 2: One-Time macOS Virtual MIDI Setup
1. Open **Audio MIDI Setup** (`Cmd + Space` → `Audio MIDI Setup`).
2. In the top menu bar, click **Window > Show MIDI Studio** (`Cmd + 2`).
3. Double-click **IAC Driver**, check **Device is online**, and click **Apply**.

---

## Step 3: Load the Orbit Session Into MuseScore Studio
1. Open your score in **MuseScore Studio** and open the **Mixer** (`F10`).
2. On the instrument strip you want to orbit in 3D:
   * Turn off MuseScore's built-in **Reverb** send (set the blue circle to gray).
   * Click an **FX** slot and load **VST3 > Kushview > KV-Element-FX**.
3. Inside `KV-Element-FX`:
   * Click **SESSION > `≡` > Open Session...** and select **`s1(2).els`**.
   * Connect the **two green bottom pins of `Audio In`** to the **first two green top pins of `dearVR PRO 2`**.
4. **Customize your orbit live:**
   * Double-click **`MIDI LFO`** to adjust **Rate (Hz)** (orbit speed), **Shape** (`Saw Up` = clockwise circle, `Sine` = back-and-forth sweep), and **Depth**.
   * Double-click **`dearVR PRO 2`** to adjust **Elevation** (height), **Distance**, and **Virtual Acoustics** (room size). Keep **Output Format** on **`Binaural (2CH)`**.
5. **Tip for multiple orbiting instruments:** Put `KV-Element-FX` on a second track and change its `MIDI LFO` and `Controllers` mapping to **Channel 2** so they don't share Channel 1. For stationary instruments, load `dearVR PRO 2` directly into the Mixer slot without Element.

---

## Step 4: Record Your 3D Binaural Mix (Real-Time Capture)
Because MuseScore Studio renders offline exports faster than real time (which breaks wrapper plugins and wall-clock LFO speeds), capture your mix in real time:
1. In **MuseScore Studio > Preferences > Audio & MIDI**, set **Output Device** to **`BlackHole 2ch`**.
2. In System Settings, find Microphone. Then, select **`BlackHole 2ch`**.
3. Open **QuickTime Player** > **File > New Audio Recording**, click the **`v`** arrow next to the Record button, select **`BlackHole 2ch`**, and set Quality to **Maximum**.
4. Click **Record** in QuickTime, press **Spacebar** in MuseScore Studio to play through your piece, then click **Stop** and save.
5. Switch MuseScore's **Output Device** back to your headphones when finished.


## Troubleshooting

* **Plugins don't show up in MuseScore Studio's Mixer:**
  * Open **MuseScore Studio > Settings > General** (or **Preferences**) and rescan your VST3 plugin folders.
  * Ensure the `.vst3` files are installed in `/Library/Audio/Plug-Ins/VST3` (system-wide) rather than a custom folder.
  * If macOS blocks an un-notarized plugin (like NULL JSFX), clear the quarantine flag in Terminal:
    ```bash
    sudo xattr -cr "/Library/Audio/Plug-Ins/VST3/NULL JSFX"
    ```

* **Audio plays in mono or normal stereo with no 3D spatial effect:**
  * Inside **KV-Element-FX**, verify that the two green bottom pins of **Audio In** are connected to the first two green top pins of **dearVR PRO 2**, and that dearVR PRO 2's outputs are routed to **Audio Out**.
  * Open **dearVR PRO 2** and confirm **Output Format** is set to **Binaural (2CH)** (not Ambisonics or Speaker layouts).
  * Make sure MuseScore's built-in **Reverb** send is turned off (gray) on that mixer channel, as stock stereo reverb can wash out binaural localization cues.

* **The sound isn't orbiting automatically (LFO isn't moving Azimuth):**
  * Open **Audio MIDI Setup > Window > Show MIDI Studio** (`Cmd + 2`), double-click **IAC Driver**, and confirm **Device is online** is checked.
  * In **KV-Element-FX**, verify that **MIDI LFO** is wired into the **Controllers / MIDI In** node and that both are set to the same MIDI channel (e.g., Channel 1).

* **Multiple orbiting tracks collide or follow the exact same path:**
  * Each orbiting instance of **KV-Element-FX** needs its own MIDI channel so the LFOs don't overwrite each other. On your second track, change both the **MIDI LFO** output and the **Controllers** mapping to **Channel 2** (Channel 3 for a third track, and so on).

* **Recorded audio has clicks, pops, or no sound in QuickTime:**
  * Confirm **BlackHole 2ch** is selected as both the **Output Device** in MuseScore Studio and the microphone input in QuickTime Player.
  * If you hear crackles during playback, open **MuseScore Studio > Settings > Audio & MIDI** and increase the **Buffer Size** (e.g., to `512` or `1024` samples) to give the spatializer plugins extra processing headroom. Also check that your MuseScore project does not crackle on its own during normal playback - if it does, then turn down the master volume slider.
  * Remember to switch MuseScore's Output Device back to your headphones when you are done recording, as BlackHole routes audio silently to QuickTime.

> **Windows Users:** This guide is currently tested on macOS only, but if you adapt this workflow for Windows (e.g., using VB-Cable and loopMIDI), feel free to open a **Pull Request** to contribute a Windows section!

## Thanks to the free open-source tools that made this possible:
    Thanks to the creators of:
    dearVR PRO 2, Kushview Element, MIDI LFO, and BlackHole 2ch.
