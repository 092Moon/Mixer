# MiXer

Per-app audio mixer, EQ, and AirPlay routing for **macOS 15+**.

## Download

Get the latest installer from the **[Releases page](https://github.com/092Moon/Mixer/releases/latest)**:

- **`Mixer-<version>.dmg`** — Drag `Mixer.app` into **Applications**.
- **`Uninstall Mixer.pkg`** — Standalone uninstaller (also included inside the DMG).

## First Launch

Because builds are ad-hoc signed:

1. Drag **Mixer.app** into **Applications**.
2. Open **Mixer** from Applications.
3. If macOS says it cannot verify the developer, go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
   - Or run once in Terminal:
     ```sh
     xattr -dr com.apple.quarantine /Applications/Mixer.app
     ```
4. In Mixer, click **Check audio access** (Settings) and allow **Screen & System Audio Recording** so per-app volume and routing work locally. No audio is saved to disk.
5. Allow **Local Network** if you want to discover and route audio to AirPlay TVs or speakers.

## Updates

Major releases are delivered automatically through Sparkle (EdDSA-signed). You can also click **Mixer → Check for Updates…** or check **Settings → Software Updates**.

## Uninstall

Run **`Uninstall Mixer.pkg`**. It quits Mixer, deletes the app, removes saved preferences, profiles, EQ presets, and update caches, deletes saved AirPlay pairing keys from your Keychain, and resets Screen & System Audio Recording permission.

## Notes

- Requires macOS 15.0 or newer (Apple Silicon).
- Quitting Mixer restores normal macOS audio playback.
- Do not rely on Mute for privacy if an output device disconnects.
