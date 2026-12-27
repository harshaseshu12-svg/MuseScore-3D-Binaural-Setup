# Free 3D Spatial Audio Kit for MuseScore Studio (macOS)

Automate up to **32 independent 3D sound objects** across **Azimuth**, **Elevation**, and **Distance** inside **MuseScore Studio** using free tools on macOS.

## What Is Included
* **`Spatial-World-Automator.dmg`**: Standalone macOS 3D panner app driving 32 objects across two virtual MIDI buses (`Bus 1` = Objects 1–16; `Bus 2` = Objects 17–32) with live radar panning, `Orbit`, `Helix Spiral`, `Figure-8`, mouse path recording, `.gcode` toolpath playback, `Solo View`, and `Learn Solo` mapping assist.
* **`python-ch2.els`**: Pre-mapped Element session on Bus 1, Channel 2 (`CC 1` = Azimuth, `CC 2` = Elevation, `CC 3` = Distance).
* **`s1(2).els`**: Optional standalone Element session on Bus 1, Channel 1 using `MIDI LFO` for horizontal orbit without the external app.
* **`dem-dlb-atmos-p1.mscz`**: Demo MuseScore Studio project set up for binaural playback.

## Step 1: Install the Free Software
1.    [MuseScore Studio](musescore.org) — Free notation host.
2.    [dearVR PRO 2](sennheiser.com) — Free 3D binaural spatializer plugin (VST3/AU).
3.    [Kushview Element](kushview.net/element) — Free modular plugin host (`KV-Element-FX`).
4.    [BlackHole 2ch](existential.audio/blackhole) or (brew install blackhole-2ch) — Free macOS virtual audio driver for real-time capture.
5.    [Spatial World Automator](https://github.com/harshaseshu12-svg/MuseScore-3D-Binaural-Setup/blob/main/README.md#what-is-included) — Provided in the files within this repository.

> **macOS Gatekeeper Tip:** Because `Spatial World Automator.app` (and un-notarized third-party plugins like NULL JSFX) are unsigned, macOS may block them on first launch. Open **Terminal** (`Cmd + Space` → `Terminal`) and run:
> ```bash
> xattr -cr "/Applications/Spatial World Automator.app"
> ```
> If you also installed the optional `MIDI LFO (NULL JSFX)` plugin, clear its quarantine flag too:
> ```bash
> sudo xattr -cr "/Library/Audio/Plug-Ins/VST3/NULL JSFX"
> ```


## Step 2: Set Up Dual Virtual MIDI Buses
1. Open **Audio MIDI Setup** (`Cmd + Space` → `Audio MIDI Setup`) and press `Cmd + 2` for **MIDI Studio**.
2. Double-click **IAC Driver**, check **Device is online**, and click **+** under **Ports** so both **IAC Driver Bus 1** (Objects 1–16) and **IAC Driver Bus 2** (Objects 17–32) exist, then click **Apply**.

## Step 3: Route & Automate in MuseScore Studio
1. Launch **Spatial World Automator** first and verify **Bus 1** (`IAC Driver Bus 1`) and **Bus 2** (`IAC Driver Bus 2`) are selected at the top, with **Learn Solo** set to `All (1-3)`. Also make sure "Sync to MS is checked, so it syncs the path to when your score actually starts.
2. In **MuseScore Studio**, open the **Mixer** (`F10`), turn off MuseScore's built-in **Reverb** send on your moving track, and load **KV-Element-FX** in an FX slot.
3. Inside `KV-Element-FX`, open **Preferences** (`Cmd + ,`), set **Enable legacy controllers?** to **Yes** under **General**, and check **IAC Driver Bus 1** (and **Bus 2** if using Objects 17–32) under **MIDI > Active MIDI Inputs**.
4. Load **`python-ch2.els`** via **SESSION > `≡` > Open Session...**, wire **Audio In**'s two green pins to **dearVR PRO 2**'s first two green top pins, and confirm `dearVR PRO 2` is on **Polar** + **Binaural (2CH)**.
5. Select **`Obj 02 (B1:Ch2)`** in Spatial World Automator to steer live or run automated paths. For extra moving tracks, duplicate the `.els` session on another strip and assign it to the next bus/channel pair (`B1:Ch3` through `B2:Ch16`).

## Step 4: Record in Real Time
1. Set MuseScore Studio's **Output Device** to **BlackHole 2ch** and allow **BlackHole 2ch** under macOS **System Settings > Privacy & Security > Microphone**.
2. Open **QuickTime Player > File > New Audio Recording**, pick **BlackHole 2ch** with **Maximum** quality, hit **Record**, and press **Spacebar** in MuseScore Studio.
3. Switch MuseScore's **Output Device** back to your headphones when done.

## Troubleshooting
* **Plugin dials stop moving after restarting Spatial World Automator:** Toggle **IAC Driver Bus 1 / Bus 2** off and back on inside `KV-Element-FX` **Preferences > MIDI**, or reopen MuseScore Studio with Spatial World Automator already running.
* **Mapping new channels overwrites the wrong CC:** Switch **Learn Solo** at the top of Spatial World Automator to `CC 1 (Azimuth)`, `CC 2 (Elevation)`, or `CC 3 (Distance)` one at a time while clicking `map` → `Learn` in Element, then switch back to `All (1-3)`.
* **No 3D spatial effect:** Confirm `dearVR PRO 2` is set to **Binaural (2CH)**, `Audio In` is wired to `dearVR PRO 2`, and MuseScore's built-in Reverb send is grayed out.
* **Clicks, pops, or silent recording:** Raise MuseScore's audio **Buffer Size** to `512` or `1024` samples and verify `BlackHole 2ch` is selected in both MuseScore and QuickTime.
> **FYI, the pause and play button on the Spatial Automator app is kinda squished in the top right corner** - the text is squashed, and the button itself is very small.

---

> **Windows Users:** This guide is currently tested on macOS only, but if you adapt this workflow for Windows (e.g., using VB-Cable and loopMIDI), feel free to open a **Pull Request** to contribute a Windows section!

## Credits
    Built using free tools from the creators of **MuseScore Studio**, **dearVR PRO 2 (Sennheiser / Dear Reality)**, **Kushview Element**, **BlackHole 2ch (Existential Audio)**, and **NULL JSFX**.




