# MiXer

Per-app audio mixer, parametric EQ, dynamics, inputs, hotkeys, and AirPlay routing for **macOS 15+** (Apple Silicon & Intel).

<p align="center">
  <img src="assets/mixer-main.png" alt="MiXer v1.13 main window" width="760">
</p>

## Download

Get the latest installer from the **[Releases page](https://github.com/092Moon/Mixer/releases/latest)**:

- **`Mixer-1.13.dmg`** — Universal (`arm64` + `x86_64`). Drag **Mixer.app** into **Applications**.
- **`Uninstall Mixer.pkg`** — Standalone uninstaller (also embedded inside `Mixer.app` and accessible via **General Settings → Uninstall…**).

## First Launch

Because builds are ad-hoc signed:

1. Open **`Mixer-1.13.dmg`** and drag **Mixer.app** into **Applications**.
2. Open **Mixer** from Applications.
3. If macOS says it cannot verify the developer, go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
   - Or run once in Terminal:
     ```sh
     xattr -dr com.apple.quarantine /Applications/Mixer.app
     ```
4. In **General Settings**, click **Check Audio Access** and allow **Screen & System Audio Recording** so per-app volume and routing work locally. No audio is saved to disk.
5. Optional permissions:
   - **Microphone** — only requested if you enable live input metering or headphone monitoring on the **Inputs** page.
   - **Local Network** — only requested if you discover and route audio to AirPlay TVs or speakers.

## Highlights

- **Per-app volume & routing** — independent sliders (drag-only so trackpad swiping never accidentally changes volume), multi-output groups, and fluid group reordering when multiple outputs are active.
- **Equalizer & Dynamics** — parametric/graphic/tone EQ, AutoEQ presets, Night Mode, and Voice Leveler.
- **Inputs, Profiles & Hotkeys** — live microphone monitoring, saved mixes, and global shortcuts.
- **AirPlay 1 & 2** — discover and route apps alongside local speakers.
- **Sparkle 2 updates** — major releases are delivered automatically (EdDSA-signed). Check anytime via **Mixer → Check for Updates…** or **General Settings → Software Updates**.

## Uninstall

Open **General Settings** inside Mixer and click **Uninstall…**, or run **`Uninstall Mixer.pkg`** directly. It quits Mixer, deletes the app, removes saved preferences, profiles, caches, and pairing storage, and resets Screen & System Audio Recording and Microphone permissions.

## Notes

- Requires **macOS 15.0 or newer** (Universal binary for Apple Silicon & Intel).
- Quitting Mixer restores normal macOS audio playback.
- Do not rely on Mute for privacy if an output device disconnects.
