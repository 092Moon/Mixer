# Mixer

Per-app audio mixer, parametric EQ, dynamics, inputs, hotkeys, and AirPlay routing for **macOS 15+** (Apple Silicon & Intel).

<p align="center">
  <img src="assets/mixer-main.png" alt="MiXer showing multiple output groups, Bluetooth and multi-output routing, per-app boost, and Night Mode" width="820">
</p>

## Download

**[Download Mixer 1.13 for Mac](https://github.com/092Moon/Mixer/releases/download/v1.13/Mixer-1.13-build6.dmg)** · Build 6 · Apple Silicon and Intel

<details>
<summary>Verify download</summary>

SHA-256 for `Mixer-1.13-build6.dmg`:

```text
eb3800c66c45dfbbbc141d77db16054e0ec36f2ccaddb6a880028acbdfac99a7
```

On macOS, run `shasum -a 256 Mixer-1.13-build6.dmg` and compare the result above.
</details>

## Features

- **Per-App Volume & Boost** — Adjust every running app independently with precision drag-only sliders (trackpad/mouse scrolling over sliders never accidentally changes volume). Includes up to 4× software boost with a clear 100% unity marker, per-app mute, and quick reset buttons.
- **Multi-Output & Group Routing** — Group apps automatically by speaker (Built-in, Bluetooth, USB/HDMI, or AirPlay). Route any single app to **multiple outputs at the same time** (for example, headphones + built-in speakers) with independent per-output trim.
- **Customizable Layout** — Toggle any group between horizontal rows and vertical channel strips. When multiple output groups are active, click **Arrange** for smooth, fluid drag-and-drop reordering of groups and individual pills.
- **Equalizer & AutoEQ** — Built-in parametric, graphic (10/31-band), and tone EQ modes with a live FFT spectrum overlay, headroom management, and an **AutoEQ** preset database.
- **Dynamics & Night Mode** — Real-time compressor presets including **Night Mode** and **Voice Leveler** to tame loud peaks and keep dialogue clear.
- **Inputs & Monitoring** — View live microphone/input levels and optionally enable headphone monitoring from the **Inputs** page.
- **Profiles & Global Hotkeys** — Save and switch between custom mix profiles (e.g. Default, Gaming, Focus) per group or from the menu bar, and bind global keyboard shortcuts in **Hotkeys**.
- **AirPlay 1 & 2** — Discover nearby AirPlay speakers and TVs on your local network, pair with PIN support, and route apps alongside local speakers.
- **Menu Bar Console** — Quick access to app sliders, master output, and profiles directly from the macOS menu bar.
- **Sparkle 2 Auto-Updates** — Major releases are delivered automatically with EdDSA signature verification. Check anytime via **Mixer → Check for Updates…** or **General Settings → Software Updates**.

## First Launch

Because builds are ad-hoc signed:

1. Open **`Mixer-1.13-build6.dmg`** and drag **Mixer.app** into **Applications**.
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

## Uninstall

Open **General Settings** inside Mixer and choose **Uninstall… → Open Uninstaller**. It quits Mixer, deletes the app, removes saved preferences, profiles, caches, and pairing storage, and resets Screen & System Audio Recording and Microphone permissions.

## Notes

- Requires **macOS 15.0 or newer** (Universal binary for Apple Silicon & Intel).
- Quitting Mixer restores normal macOS audio playback.
- Do not rely on Mute for privacy if an output device disconnects.
