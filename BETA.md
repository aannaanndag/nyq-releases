# Nyq for Android — Beta Guide

Nyq is an offline-only music player for Android 7.0 or later (**arm64 only** — 32-bit `armeabi-v7a` devices are not supported). The app declares no internet permission.

## Install

1. Download `nyq-1.0.0-beta.4-release.apk` (and `SHA256SUMS.txt` if you want to verify the file).
2. Open the APK on your device and allow *Install unknown apps* for your file manager or browser if asked.
3. For normal testing, use the **release** APK (`nyq-1.0.0-beta.4-release.apk`). It installs directly over `1.0.0-beta.2` and `1.0.0-beta.3`.

## Upgrading from 1.0.0-beta.1

`1.0.0-beta.2` switches from the temporary test key used in `1.0.0-beta.1` to the final signing key, so upgrading from `1.0.0-beta.1` requires a one-time reinstall:

1. In your current Nyq: **Settings > Backup > Export backup** (save the `.nyqbackup` file outside the app, for example to `Downloads`).
2. Uninstall Nyq (and Nyq Link if you have it).
3. Install `nyq-1.0.0-beta.2-release.apk` (and the new Nyq Link APK if you use it).
4. Open **Settings > Library > Add folder** to add your music folders again and let the scan finish, then go to **Settings > Backup > Import backup** to restore.
5. This is the last reinstall: later versions install over `1.0.0-beta.2`.

**What Backup restores:** playlists, custom smart playlists, favourites, play counts, listening history, hidden-track rules, custom EQ presets, DAC profiles (excluding volume levels), headphone profiles, per-track polarity inversions, loudness scan results, and appearance/library/playback settings.
**What is not in Backup:** your audio files, cover art, scanned folder list (add folders and rescan first), USB DAC permissions, logs, Nyq Link pairing keys, volume levels, output buffer settings, and Display size.

## What to test

- **Upgrade with backup and restore:** Export a backup from `1.0.0-beta.1`, uninstall, install `1.0.0-beta.2`, rescan your folders, and import the backup. Confirm favourites, playlists, history, and settings come back.
- **Audio safety:** Plug in a USB DAC. Nyq must pause and ask for access, and never start loud. Try *Play through Android at a safe level*.
- **Playback:** Gapless albums, seeking, background playback with the screen off, headset buttons, and phone-call interruptions.
- **Now Playing:** All three cover sizes (Settings > Appearance or pinch), portrait on phone and tablet, split screen, and floating windows. Tap the right timestamp to toggle remaining/total time.
- **Library:** Scanning, FTS search, sorting, format badges, and rescanning after adding files.
- **Huawei / Honor:** Background playback card in **Settings > Playback**.
- *(Maintainer check)* **In-place debug/release swap:** Install a `1.0.0-beta.4` debug APK over the `1.0.0-beta.4` release APK (or vice versa) and confirm it updates without uninstalling and keeps the library intact.

## Known issues

- On very small `360x640` screens, the Now Playing cover becomes compact because the title, volume bar, and controls take most of the height. Let us know if anything feels unusable.
- See the [Tested on](README.md#tested-on) section in `README.md` for the hardware combinations verified so far; other devices and USB DACs are untested.

## Report a problem

Open an issue on [GitHub Issues](https://github.com/aannaanndag/nyq-releases/issues/new/choose) and include:
- Device model and Android version
- Nyq version shown in **Settings > About** (for example `1.0.0-beta.4 (30)`)
- Connected USB DAC or headphones (if any)
- What you did, what you expected, and what happened instead
- For audio, USB DAC, or crash issues: **Settings > About > Diagnostics for support** (copy and paste the diagnostics text)
