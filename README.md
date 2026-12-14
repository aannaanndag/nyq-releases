# Nyq Releases

![Android 7.0+ arm64](https://img.shields.io/badge/Android-7.0%2B%20(arm64)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Offline-Only](https://img.shields.io/badge/network-Offline--Only-555555?style=flat-square)
[![Latest Beta](https://img.shields.io/badge/beta-v1.0.0--beta.1-orange?style=flat-square)](https://github.com/aannaanndag/nyq-releases/releases/tag/v1.0.0-beta.1)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

Official binary releases and beta builds for **Nyq** (`com.nyq.player`), an offline-only Android local music player featuring an exclusive USB DAC audio engine, bit-perfect PCM, native DSD over DoP, and real-time PCM-to-DSD64/DSD128 upsampling.

<table>
  <tr>
    <td align="center"><img src="screenshots/01-home-and-library/01-home.jpg" width="205" alt="Home" /><br /><sub><b>Home</b></sub></td>
    <td align="center"><img src="screenshots/01-home-and-library/02-library-albums.jpg" width="205" alt="Library" /><br /><sub><b>Library</b></sub></td>
    <td align="center"><img src="screenshots/02-now-playing/01-now-playing-usb-dsd128.jpg" width="205" alt="Now Playing (USB Direct DSD128)" /><br /><sub><b>Now Playing (DSD128)</b></sub></td>
    <td align="center"><img src="screenshots/03-audio-engine-and-meters/01-signal-path-usb-dsd128.jpg" width="205" alt="Signal Path (Tone2 Pro)" /><br /><sub><b>Signal Path (USB DAC)</b></sub></td>
  </tr>
</table>

## Downloads

| Channel | Version | Downloads |
| :--- | :--- | :--- |
| **Latest (Stable)** | *Coming soon* | `v1.0.0` is not yet released — will resolve via [Releases → Latest](https://github.com/aannaanndag/nyq-releases/releases/latest) |
| **Beta (Pre-release)** | **[v1.0.0-beta.1](https://github.com/aannaanndag/nyq-releases/releases/tag/v1.0.0-beta.1)** (`versionCode 17`) | [nyq-1.0.0-beta.1-release.apk](https://github.com/aannaanndag/nyq-releases/releases/download/v1.0.0-beta.1/nyq-1.0.0-beta.1-release.apk) · [SHA256SUMS.txt](https://github.com/aannaanndag/nyq-releases/releases/download/v1.0.0-beta.1/SHA256SUMS.txt) |

## Install & Upgrade

- Requires **Android 7.0 or later (`arm64`)**; the app declares **no internet permission**.
- Download `nyq-1.0.0-beta.1-release.apk`, open it on your device, and allow *Install unknown apps* if prompted.
- Installs over earlier Nyq `1.0.0` builds while keeping your library, queue, and settings.
- **Signing note:** Current beta builds are signed with the local debug signing key. Once the final release signing key ships, a one-time uninstall and reinstall will be required.

## Verify APK

Download both the APK and `SHA256SUMS.txt` from the release, then run:

```bash
sha256sum -c SHA256SUMS.txt
```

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

## Feedback & Bug Reports

Please check [BETA.md](BETA.md) for what to test and known issues, and submit problems using [Issues](https://github.com/aannaanndag/nyq-releases/issues/new/choose). For audio, USB DAC, or crash issues, include the copied text from **Settings → About → Diagnostics**.

## Docs & Notices

- [BETA.md](BETA.md) — Beta test guide and known issues
- [CHANGELOG.md](CHANGELOG.md) — Full changelog
- [NOTICE](NOTICE) — Third-party open-source attributions & LGPL-2.1 `libusb` notice
- [LICENSE](LICENSE) — MIT License
