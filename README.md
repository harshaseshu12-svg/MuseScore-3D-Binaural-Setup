# Free 3D Binaural Spatial Audio Kit for MuseScore Studio (macOS)

Bring full 3D headphone panning and multi-axis automated flight paths (**Azimuth**, **Elevation**, and **Distance**) into **MuseScore Studio** using 100% free tools—no paid DAWs or spatial audio subscriptions required.

---

## What Is Included in This Kit
* **`Spatial-World-Automator.dmg`** *(and `dlb-stp copy.py`)*: Standalone macOS 3D spatial radar app that automates up to **8 independent sound objects (MIDI Channels 1–8)** across **Azimuth (`CC 1`)**, **Elevation (`CC 2`)**, and **Distance (`CC 3`)**—complete with live mouse panning, path recording/looping, built-in `Orbit` / `Helix Spiral` / `Figure-8` LFO modes, `.gcode` 3D toolpath playback, and a **`Learn Solo`** mode for clean parameter binding.
* **`python-ch2.els`**: Pre-wired Kushview Element session for **Channel 2** with `dearVR PRO 2` mapped to `CC 1` (**Azimuth**), `CC 2` (**Elevation**), and `CC 3` (**Distance**).
* **`s1(2).els`** *(optional standalone preset)*: Self-contained Element session on **Channel 1** using `MIDI LFO` (`CC 1` → **Azimuth**) if you want a simple horizontal orbit without running the external Python app.
* **`dem-dlb-atmos-p1.mscz`**: Demo MuseScore Studio project configured for 3D binaural playback.

---

## Step 1: Download & Install the Free Tools
1. **[MuseScore Studio](https://musescore.org/en/download)** — Free notation software (also available via [MuseHub](https://www.musehub.com/app/musescore-studio)).
2. **[dearVR PRO 2](https://www.sennheiser.com/en-us/immersive/dear-reality)** — Free 3D binaural spatializer plugin from Sennheiser (VST3/AU).
3. **[Kushview Element](https://kushview.net/element/download/)** — Free modular plugin host (`KV-Element-FX`) on the Public tier or [GitHub](https://github.com/kushview/element).
4. **[BlackHole 2ch](https://existential.audio/blackhole/)** — Free macOS virtual audio driver (install via [GitHub](https://github.com/existentialaudio/blackhole), `brew install blackhole-2ch`, or direct `.pkg` mirror on [FileHorse](https://www.filehorse.com/mac/download-blackhole-2ch/download/)).
5. **Spatial World Automator (`Spatial-World-Automator.dmg`)** — Included in this repository! Mount the `.dmg` and drag **Spatial World Automator** into **Applications**.
6. **[MIDI LFO (NULL JSFX)](https://github.com/koulaxizis/null-jsfx/releases)** *(only needed if using the legacy `s1(2).els` preset)*.

> **macOS Gatekeeper Tip:** Because `Spatial World Automator.app` (and un-notarized third-party plugins) are unsigned, macOS may block them on first launch. Open **Terminal** (`Cmd + Space` → `Terminal`) and run:
> ```bash
> xattr -cr "/Applications/Spatial World Automator.app"
> ```

---

## Step 2: One-Time macOS Virtual MIDI Setup
1. Open **Audio MIDI Setup** (`Cmd + Space` → `Audio MIDI Setup`).
2. In the top menu bar, click **Window > Show MIDI Studio** (`Cmd + 2`).
3. Double-click **IAC Driver**, check **Device is online**, and click **Apply**.

---

## Step 3: Launch Spatial World Automator & Load the Session in MuseScore Studio
1. **Start `Spatial World Automator` FIRST:**
   * Open **Spatial World Automator** from **Applications** before opening MuseScore Studio.
   * Confirm **`IAC Driver Bus 1`** is selected in the top-left **MIDI Output Device** dropdown, **Learn Solo** is set to **`All (1-3)`**, and the engine is running (**`⏸ Pause Engine`** shown at top-right).
2. **Load `KV-Element-FX` in MuseScore Studio:**
   * Open your score in **MuseScore Studio** and open the **Mixer** (`F10`).
   * On the instrument strip you want to automate in 3D, turn off MuseScore's built-in **Reverb** send (set the blue circle to gray), click an **FX** slot, and load **VST3 > Kushview > KV-Element-FX**.
3. **Configure `KV-Element-FX` & Load `python-ch2.els`:**
   * Press **`Cmd + ,`** (Preferences) inside `KV-Element-FX`:
     * Under **General**, ensure **`Enable legacy controllers?`** is set to **`Yes`**.
     * Under **MIDI**, ensure **`IAC Driver Bus 1`** is checked under **Active MIDI Inputs**.
   * Click **SESSION > `≡` > Open Session...** and select **`python-ch2.els`**.
   * Connect the **two green bottom pins of `Audio In`** to the **first two green top pins of `dearVR PRO 2`**.
   * Double-click **`dearVR PRO 2`** and confirm **POSITION** is set to **`Polar`** and **OUTPUT FORMAT** is set to **`Binaural (2CH)`**.
4. **Automate Your 3D Movement Live:**
   * In **Spatial World Automator**, select **`Object 2 (Ch 2)`** on the right.
   * Drag the colored puck across the radar for live **Azimuth** & **Distance**, drag the **Elevation** slider for vertical height, choose a built-in LFO path (**`Orbit (360°)`**, **`Helix Spiral`**, **`Figure-8`**), click **`● Record Mouse Path`** to loop custom gestures, or click **`Import .gcode Toolpath...`** to fly your instrument along a 3D printer path!
5. **Adding More Moving or Stationary Instruments:**
   * **Additional moving instruments:** Add `KV-Element-FX` to another Mixer strip, duplicate `python-ch2.els`, change the three Controls in **View > Controllers** to **Channel `3`** (`4`, `5`, etc.), and control that track using **`Object 3 (Ch 3)`** in Spatial World Automator.
   * **Stationary 3D instruments:** Load `dearVR PRO 2` directly into the Mixer FX slot without Element and park the puck anywhere in the room.

---

## Step 4: Record Your 3D Binaural Mix (Real-Time Capture)
Because MuseScore Studio renders offline `File > Export` faster than real time (which causes wrapper hosts like `KV-Element-FX` to output silence and desyncs wall-clock LFO rates), record your mix in real time:
1. In **MuseScore Studio > Preferences > Audio & MIDI**, set **Output Device** to **`BlackHole 2ch`**.
2. Open **macOS System Settings > Sound > Input** (and **Privacy & Security > Microphone**) and ensure **`BlackHole 2ch`** is enabled.
3. Open **QuickTime Player** > **File > New Audio Recording**, click the **`v`** arrow next to the Record button, select **`BlackHole 2ch`**, and set Quality to **Maximum**.
4. Click **Record** in QuickTime, press **Spacebar** in MuseScore Studio to play through your piece, then click **Stop** and save your lossless recording.
5. Switch MuseScore's **Output Device** back to your headphones when finished.

---

## Troubleshooting

* **`dearVR PRO 2` isn't moving when I drag or automate `Object 2 (Ch 2)` in Spatial World Automator:**
  * **Check launch order / re-sync IAC Driver:** If you opened or restarted **Spatial World Automator** *after* opening MuseScore Studio or Element, Element drops its connection to `IAC Driver Bus 1`. Open `KV-Element-FX` **Preferences (`Cmd + ,`) > MIDI**, uncheck **`IAC Driver Bus 1`**, and check it back on (or save your score and restart MuseScore Studio with Spatial World Automator already running).
  * **Check `Enable legacy controllers?`:** In Element's **Preferences (`Cmd + ,`) > General**, confirm **`Enable legacy controllers?`** is set to **`Yes`**.
  * **Check MIDI Channels:** Verify that **`Object 2 (Ch 2)`** is selected in Spatial World Automator and that all three Controls in Element's **View > Controllers** panel are set to **Channel `2`** (`CC 1`, `CC 2`, `CC 3`).
  * **Check `dearVR PRO 2` mode:** Open `dearVR PRO 2` and confirm **POSITION** is set to **`Polar`** (not `XYZ`).

* **Re-mapping `CC 1`, `CC 2`, or `CC 3` in Element overwrites the wrong Control or snaps to `CC 3`:**
  * Because all three CCs share one MIDI bus, use the **`Learn Solo`** dropdown at the top of **Spatial World Automator** when mapping a new channel:
    1. Set **Learn Solo** to **`CC 1 (Azimuth)`** while **`Orbit (360°)`** is active → in Element (**View > Controllers**), click top-right **`map`** → click bottom-right **`Learn`** → wiggle **`AZIMUTH`** inside `dearVR PRO 2` → turn off **`Learn`** and **`map`**.
    2. Switch **Learn Solo** to **`CC 2 (Elevation)`** (with **`Helix Spiral`** active) → repeat **`map` → `Learn`** on **`ELEVATION`**.
    3. Switch **Learn Solo** to **`CC 3 (Distance)`** (drag puck across rings) → repeat **`map` → `Learn`** on **`DISTANCE`**.
    4. Switch **Learn Solo** back to **`All (1-3)`** when finished.

* **Plugins don't show up in MuseScore Studio's Mixer:**
  * Open **MuseScore Studio > Preferences > General** and rescan your VST3/AU plugin folders.
  * Ensure `dearVR PRO 2` and `KV-Element-FX` are installed in `/Library/Audio/Plug-Ins/VST3` (or `/Components` for AU).

* **Audio plays in mono or normal stereo with no 3D spatial effect:**
  * Inside **KV-Element-FX**, verify that the two green bottom pins of **Audio In** are connected to the first two green top pins of **dearVR PRO 2**, and that `dearVR PRO 2`'s outputs are routed to **Audio Out**.
  * Confirm `dearVR PRO 2`'s **Output Format** is set to **`Binaural (2CH)`** and MuseScore's built-in **Reverb** send is turned off (gray) on that channel.

* **Recorded audio has clicks, pops, or silence in QuickTime Player:**
  * Confirm **`BlackHole 2ch`** is selected as both the **Output Device** in MuseScore Studio and the microphone input in QuickTime Player, and that **Learn Solo** is set to **`All (1-3)`** (not `Manual` with `⏸ Pause Engine`).
  * If you hear crackles during playback, open **MuseScore Studio > Preferences > Audio & MIDI** and increase the **Buffer Size** (to `512` or `1024` samples), or lower MuseScore's Master volume slider if the score is clipping.

---

> **Windows Users:** This guide is currently tested on macOS only, but if you adapt this workflow for Windows (e.g., using VB-Cable and loopMIDI), feel free to open a **Pull Request** to contribute a Windows section!

## Credits
    Built using free tools from the creators of **MuseScore Studio**, **dearVR PRO 2 (Sennheiser / Dear Reality)**, **Kushview Element**, **BlackHole 2ch (Existential Audio)**, and **NULL JSFX**.




