# 3D Binaural Audio Suite for MuseScore Studio (macOS)

Control **32 independent 3D audio objects** across **Azimuth**, **Elevation**, and **Distance** inside **MuseScore Studio** on macOS using free software.

## Repository Files
* **`Spatial_World_Automator.dmg`**: Standalone macOS 3D panner driving 32 objects across two virtual MIDI buses (`Bus 1` = Objects 1–16; `Bus 2` = Objects 17–32) with live radar control, `Orbit (360°)`, `Helix Spiral`, `Figure-8`, mouse path recording, `.gcode` toolpath playback, `Solo View`, `Learn Solo` mapping assist, and Beat-1 **`Sync to MuseScore`** transport lock.
* **`pchs1.els`**: Pre-mapped Element session on Bus 1, Channel 2 (`CC 1` = Azimuth, `CC 2` = Elevation, `CC 3` = Distance) with the built-in `MIDI LFO` (`Tempo`, Ch 16, `CC 99`) playhead sensor.
* **`demDLB-1.1.mscz`**: Demo MuseScore Studio score configured for 3D binaural playback.

## 1. Install the Required Free Tools
1. [MuseScore Studio](https://musescore.org) — Free notation software.
2. [dearVR PRO 2](https://sennheiser.com) — Free binaural 3D spatializer plugin (VST3/AU).
3. [Kushview Element](https://kushview.net) — Free modular plugin host (`KV-Element-FX`).
4. [BlackHole 2ch](https://existential.audio) (`brew install blackhole-2ch`) — Free macOS virtual audio driver for capturing playback.
5. **Spatial World Automator** — Included directly in this repository (`Spatial_World_Automator.dmg`).

> **macOS Gatekeeper Note:** Because `Spatial World Automator.app` (and optional unsigned plugins like NULL JSFX) are not notarized, macOS may block them on first launch. Open **Terminal** (`Cmd + Space` → `Terminal`) and run:
> ```bash
> xattr -cr "/Applications/Spatial World Automator.app"
> ```
> If you also installed `MIDI LFO (NULL JSFX)`, clear its quarantine flag as well:
> ```bash
> sudo xattr -cr "/Library/Audio/Plug-Ins/VST3/NULL JSFX"
> ```

## 2. Configure Two Virtual MIDI Buses
1. Launch **Audio MIDI Setup** (`Cmd + Space` → `Audio MIDI Setup`) and press `Cmd + 2` to open **MIDI Studio**.
2. Double-click **IAC Driver**, enable **Device is online**, and add two ports under **Ports** named **`IAC Driver Bus 1`** (Objects 1–16) and **`IAC Driver Bus 2`** (Objects 17–32), then click **Apply**.

## 3. Connect & Sync in MuseScore Studio
1. Open **Spatial World Automator** first, confirm **`IAC Driver Bus 1`** and **`IAC Driver Bus 2`** are selected in the top dropdowns, leave **Learn Solo** on `All (1-3)`, and check **`Sync to MuseScore`** so the app arms on **`▶ Waiting MS`**.
2. In **MuseScore Studio**, open the **Mixer** (`F10`), disable MuseScore's stock **Reverb** send on your moving instrument, and insert **KV-Element-FX** into an FX slot.
3. Click the **`≡` menu** inside the `KV-Element-FX` window to open Element's **Preferences**:
   * Under **General**, set **Enable legacy controllers?** to **Yes**.
   * Under **MIDI**, check **`IAC Driver Bus 1`** (and **`Bus 2`** if using Objects 17–32) under **Active MIDI Inputs**, and check **`IAC Driver Bus 1`** under **Active MIDI Outputs** (required for Beat-1 transport sync).
4. Open **`pchs1.els`** via **SESSION > `≡` > Open Session...**, connect **Audio In**'s two green pins to **dearVR PRO 2**'s top two green pins, and verify `dearVR PRO 2` is set to **Polar** + **Binaural (2CH)** (with `MIDI LFO` set to **Tempo**, **Ch 16**, **CC 99** wired into **MIDI Out**).
5. Pick **`Obj 02 (B1:Ch2)`** in Spatial World Automator, select an automation mode (or load a `.gcode` path), and press **Spacebar** in MuseScore Studio—your 3D orbits will snap to `FRONT (0°)` on Beat 1 and pause automatically when you stop.5. Pick **`Obj 02 (B1:Ch2)`** in Spatial World Automator, select an automation mode (or load a `.gcode` path), and press **Spacebar** in MuseScore Studio—your 3D orbits will snap to `FRONT (0°)` on Beat 1 and pause automatically when you stop.
>  * **Adding Multiple Instruments (`Obj 03` through `Obj 32`):** Load `KV-Element-FX` + `pchs1.els` on additional Mixer strips, delete the `MIDI LFO` node from the extra strips (Track 1 already sends the single `CC 99` transport signal), and   >  use **Learn Solo** (`CC 1` $\rightarrow$ `CC 2` $\rightarrow$ `CC 3`) to map each strip to its own bus/channel pair (`B1:Ch3` through `B2:Ch16`), saving each as `ch3.els`, `ch4.els`, etc. for instant reuse.


## 4. Capture Real-Time Binaural Audio
1. Set MuseScore Studio's **Output Device** to **BlackHole 2ch** and grant microphone access to **BlackHole 2ch** in **System Settings > Privacy & Security > Microphone**.
2. Open **QuickTime Player > File > New Audio Recording**, choose **BlackHole 2ch** at **Maximum** quality, click **Record**, and press **Spacebar** in MuseScore Studio.
3. Switch MuseScore's **Output Device** back to your headphones when finished.

## Troubleshooting
* **`Sync to MuseScore` stays on `▶ Waiting MS` during playback:** Open Element's internal **`≡` > Preferences > MIDI** (not MuseScore's `Cmd + ,` menu), confirm **`IAC Driver Bus 1`** is checked under **Active MIDI Outputs**, and verify `MIDI LFO` (`.vst3`, **Tempo** mode, **Ch 16**, **CC 99**) has its bottom orange pin wired to **MIDI Out**.
* **Plugin dials stop moving after restarting Spatial World Automator:** Toggle **`IAC Driver Bus 1 / Bus 2`** off and back on inside `KV-Element-FX` **Preferences > MIDI**, or click **Refresh** in Spatial World Automator.
* **Mapping extra channels overwrites the wrong CC:** Switch **Learn Solo** in Spatial World Automator to `CC 1 (Azimuth)`, `CC 2 (Elevation)`, or `CC 3 (Distance)` one at a time while clicking `map` → `Learn` in Element, then return to `All (1-3)`.
* **No 3D spatialization or audio crackles:** Make sure `dearVR PRO 2` is on **Binaural (2CH)**, MuseScore's built-in Reverb send is off, and MuseScore's **Buffer Size** is set to `512` or `1024` samples.

> **Windows Users:** This guide is currently tested on macOS only, but if you adapt this workflow for Windows (e.g., using VB-Cable and loopMIDI), feel free to open a **Pull Request** to contribute a Windows section!

## Credits
    Built using free tools from the creators of **MuseScore Studio**, **dearVR PRO 2 (Sennheiser / Dear Reality)**, **Kushview Element**, **BlackHole 2ch (Existential Audio)**, and **NULL JSFX**.
---






