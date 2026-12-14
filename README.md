# Nyq

An offline music player for Android that sends your files to a USB DAC untouched (bit-perfect), plays DSD, and can upsample PCM to DSD.

![Android 7.0+ arm64](https://img.shields.io/badge/Android-7.0%2B%20(arm64)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Offline only](https://img.shields.io/badge/network-offline%20only-555555?style=flat-square)
[![Latest beta](https://img.shields.io/badge/beta-v1.0.0--beta.2-orange?style=flat-square)](https://github.com/aannaanndag/nyq-releases/releases/tag/v1.0.0-beta.2)
[![Licence: freeware](https://img.shields.io/badge/licence-freeware-blue?style=flat-square)](LICENSE)

<table>
  <tr>
    <td align="center"><img src="screenshots/01-home-and-library/01-home.jpg" width="205" alt="Home" /><br /><sub><b>Home</b></sub></td>
    <td align="center"><img src="screenshots/01-home-and-library/02-library-albums.jpg" width="205" alt="Library" /><br /><sub><b>Library</b></sub></td>
    <td align="center"><img src="screenshots/02-now-playing/01-now-playing-usb-dsd128.jpg" width="205" alt="Now Playing (USB Direct DSD128)" /><br /><sub><b>Now Playing (DSD128)</b></sub></td>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/01-signal-path-usb-dsd128.jpg" width="205" alt="Signal Path (Tone2 Pro)" /><br /><sub><b>Signal Path (USB DAC)</b></sub></td>
  </tr>
</table>

## Features

- **Exclusive USB DAC access with a safe start level:** Pauses safely before routing audio to an unclaimed USB DAC, with configurable start and maximum dB levels.
- **Bit-perfect PCM and native DSD (DoP):** Plays FLAC, WAV, ALAC, AIFF, MP3, and native DSD (DSF/DFF) over DoP v1.1 directly to compatible USB DACs.
- **PCM to DSD64 / DSD128 upsampling:** Real-time sigma-delta upsampling with selectable modulator order, oversampling filter, and buffer-ahead control, plus Remaster PCM upsampling.
- **Transparent Signal path:** Shows every step from source file to output and tells you plainly whenever audio is resampled or no longer bit-perfect.
- **Parametric and graphic EQ, plus crossfeed:** 10-band graphic EQ, interactive parametric response graph editor, per-DAC presets, and headphone crossfeed with A/B comparison.
- **Live LUFS loudness and meters:** Real-time momentary/short-term LUFS, True Peak (`dBTP`), stereo VU bars, and 24-band spectrum analyser.
- **Offline library, stats, and share cards:** Fast search, format badges, favourites, playlists, listening statistics, backup/restore, and Story/Square/Minimal share cards.

## Privacy

Nyq has no internet permission. It collects nothing and sends nothing.

## Download

| Channel | Version | Downloads |
| :--- | :--- | :--- |
| **Beta (Pre-release)** | **[v1.0.0-beta.2](https://github.com/aannaanndag/nyq-releases/releases/tag/v1.0.0-beta.2)** (`versionCode 18`) | [nyq-1.0.0-beta.2-release.apk](https://github.com/aannaanndag/nyq-releases/releases/download/v1.0.0-beta.2/nyq-1.0.0-beta.2-release.apk) · [SHA256SUMS.txt](https://github.com/aannaanndag/nyq-releases/releases/download/v1.0.0-beta.2/SHA256SUMS.txt) · [libusb-source-bdd7079.zip](https://github.com/aannaanndag/nyq-releases/releases/download/v1.0.0-beta.2/libusb-source-bdd7079.zip) |

## Install

- Requires **Android 7.0 or later**.
- **arm64 only:** 32-bit (`armeabi-v7a`) phones and music players are not supported.
- Download `nyq-1.0.0-beta.2-release.apk`, open it on your device, and allow *Install unknown apps* if prompted.

## Upgrading from beta.1

`1.0.0-beta.2` switches from the temporary test key used in `1.0.0-beta.1` to the final signing key, so this upgrade requires one uninstall:

1. In your current Nyq: **Settings > Backup > Export backup** (save it outside the app, for example to `Downloads`).
2. Uninstall Nyq (and Nyq Link if you have it).
3. Install `nyq-1.0.0-beta.2-release.apk`.
4. Open **Settings > Library > Add folder** to add your music folders again and let the scan finish, then go to **Settings > Backup > Import backup** to restore.
5. This is the last reinstall: later versions install over beta.2.

Backup restores your playlists, custom smart playlists, favourites, play counts, listening history, hidden-track rules, custom EQ presets, DAC/headphone profiles (without volume levels), per-track polarity settings, loudness scan results, and appearance/library preferences. Your music files, folders, and USB permissions stay out of the backup and come back via step 4.

## Verify

Check file integrity against `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt
```

Verify the APK signing certificate:

```bash
apksigner verify --print-certs nyq-1.0.0-beta.2-release.apk
```

Expected SHA-256 certificate fingerprint:

```
38:4C:BE:B5:2A:FB:D9:13:34:F0:DC:81:88:76:DB:67:C4:4C:A0:57:BA:A9:19:CD:F2:2A:5D:A0:1B:49:52:3C
```

<!-- user: check this list -->
## Tested on

- **Phones & tablets:** Huawei Mate 30, Huawei MatePad Pro (HarmonyOS 4.2), Astell&Kern Activo P1
- **USB DACs:** Khadas Tone2 Pro, Questyle M15

Other devices are untested: reports welcome.

## Screenshots

### Audio Engine & DSP

<table>
  <tr>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/01-signal-path-usb-dsd128.jpg" width="205" alt="Signal Path USB Direct DSD128" /><br /><sub><b>Signal Path (DSD128 DoP)</b></sub></td>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/03-loudness-lufs.jpg" width="205" alt="Live LUFS Loudness" /><br /><sub><b>Live LUFS &amp; True Peak</b></sub></td>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/04-meters-vu-spectrum.jpg" width="205" alt="VU &amp; Spectrum Meters" /><br /><sub><b>VU &amp; Spectrum Meters</b></sub></td>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/05-parametric-eq-graph.jpg" width="205" alt="Parametric EQ Graph" /><br /><sub><b>Parametric EQ Graph</b></sub></td>
  </tr>
</table>

<details>
<summary>Home &amp; Library (4 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/01-home-and-library/01-home.jpg" width="205" alt="Home" /><br /><sub><b>Home</b></sub></td>
    <td align="center"><img src="screenshots/01-home-and-library/02-library-albums.jpg" width="205" alt="Albums Grid" /><br /><sub><b>Albums Grid</b></sub></td>
    <td align="center"><img src="screenshots/01-home-and-library/03-library-songs-sort.jpg" width="205" alt="Songs &amp; Sort Menu" /><br /><sub><b>Songs &amp; Sort Menu</b></sub></td>
    <td align="center"><img src="screenshots/01-home-and-library/04-search.jpg" width="205" alt="Offline Search" /><br /><sub><b>Offline Search</b></sub></td>
  </tr>
</table>

</details>

<details>
<summary>Now Playing, Fullscreen &amp; Share (8 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/02-now-playing/01-now-playing-usb-dsd128.jpg" width="205" alt="Now Playing USB DSD128" /><br /><sub><b>USB Direct (DSD128)</b></sub></td>
    <td align="center"><img src="screenshots/02-now-playing/02-now-playing-usb-pcm-mp3.jpg" width="205" alt="Now Playing USB PCM MP3" /><br /><sub><b>USB Direct (MP3 320)</b></sub></td>
    <td align="center"><img src="screenshots/02-now-playing/03-now-playing-device-playing.jpg" width="205" alt="Now Playing Device Playing" /><br /><sub><b>Device Output (Playing)</b></sub></td>
    <td align="center"><img src="screenshots/02-now-playing/04-now-playing-device-paused.jpg" width="205" alt="Now Playing Device Paused" /><br /><sub><b>Device Output (Paused)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/02-now-playing/05-fullscreen-art.jpg" width="205" alt="Fullscreen Art" /><br /><sub><b>Fullscreen Art</b></sub></td>
    <td align="center"><img src="screenshots/02-now-playing/06-ambient-mode.jpg" width="205" alt="Ambient Mode" /><br /><sub><b>Ambient Mode</b></sub></td>
    <td align="center"><img src="screenshots/02-now-playing/07-share-card.jpg" width="205" alt="Share Card Generator" /><br /><sub><b>Share Card</b></sub></td>
    <td align="center"><img src="screenshots/02-now-playing/08-now-playing-menu.jpg" width="205" alt="Now Playing Menu" /><br /><sub><b>Now Playing Menu</b></sub></td>
  </tr>
</table>

</details>

<details>
<summary>More Audio &amp; EQ (4 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/02-signal-path-android-mixer.jpg" width="205" alt="Signal Path Android Mixer" /><br /><sub><b>Signal Path (Android Mixer)</b></sub></td>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/06-eq-parametric-preset.jpg" width="205" alt="Parametric EQ Presets" /><br /><sub><b>Parametric EQ Presets</b></sub></td>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/07-eq-graphic.jpg" width="205" alt="Graphic EQ" /><br /><sub><b>Graphic EQ</b></sub></td>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/08-crossfeed.jpg" width="205" alt="Headphone Crossfeed" /><br /><sub><b>Crossfeed</b></sub></td>
  </tr>
</table>

</details>

<details>
<summary>USB DAC, DSD128 &amp; Output Settings (6 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/04-dac-and-settings/01-settings-usb-dac.jpg" width="205" alt="USB DAC Settings" /><br /><sub><b>USB DAC Access</b></sub></td>
    <td align="center"><img src="screenshots/04-dac-and-settings/02-dac-volume-control.jpg" width="205" alt="DAC Volume Control" /><br /><sub><b>DAC Volume Control</b></sub></td>
    <td align="center"><img src="screenshots/04-dac-and-settings/03-settings-dsd128.jpg" width="205" alt="DSD128 Upsampling Settings" /><br /><sub><b>DSD128 Settings</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/04-dac-and-settings/04-settings-remaster-pcm.jpg" width="205" alt="Remaster PCM Upsampler" /><br /><sub><b>Remaster (PCM Upsampler)</b></sub></td>
    <td align="center"><img src="screenshots/04-dac-and-settings/05-settings-dac-voltage-headphones.jpg" width="205" alt="DAC Voltage &amp; Headphones" /><br /><sub><b>DAC Voltage &amp; Headphones</b></sub></td>
    <td align="center"><img src="screenshots/04-dac-and-settings/06-settings-ambient-screen.jpg" width="205" alt="Ambient Screen Settings" /><br /><sub><b>Ambient Screen Settings</b></sub></td>
  </tr>
</table>

</details>

## Feedback

- **Bug reports:** Open a report via [GitHub Issues](https://github.com/aannaanndag/nyq-releases/issues/new/choose). For audio, USB DAC, or crash problems, include the text from **Settings > About > Diagnostics for support**.
- **Questions and ideas:** Use [GitHub Discussions](https://github.com/aannaanndag/nyq-releases/discussions).

## Docs and notices

- [BETA.md](BETA.md) — Beta guide, upgrade steps, and known issues
- [CHANGELOG.md](CHANGELOG.md) — Release history
- [NOTICE](NOTICE) — Third-party open-source licences and `libusb` notice
- [LICENSE](LICENSE) — Nyq freeware licence
