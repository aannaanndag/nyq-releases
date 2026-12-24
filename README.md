# Nyq

Music apps that send your sound to your DAC and show you exactly what happens on the way.

- **[Nyq](#nyq-player)** plays your own music files, bit-perfect or upsampled to DSD. *Android, Windows*
- **[Nyq Halo](#nyq-halo)** sends the sound of other apps, such as a streaming app, to your DAC. *Android*

![Android 7.0+ arm64](https://img.shields.io/badge/Android-7.0%2B%20(arm64)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Windows 10/11 x64](https://img.shields.io/badge/Windows-10%2F11%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white)
![Offline first](https://img.shields.io/badge/network-offline%20first-555555?style=flat-square)
[![Latest Android beta](https://img.shields.io/badge/android-v1.0.0--beta.4-orange?style=flat-square)](https://github.com/aannaanndag/nyq-releases/releases/tag/v1.0.0-beta.4)
[![Latest Windows release](https://img.shields.io/badge/windows-v1.1.0%20build%206-0078D6?style=flat-square)](https://github.com/aannaanndag/nyq-releases/releases/tag/desktop-v1.1.0-build6)
[![Latest Halo release](https://img.shields.io/badge/halo-v0.2.0-8B6530?style=flat-square)](https://github.com/aannaanndag/nyq-releases/releases/tag/halo-v0.2.0)
[![Licence: freeware](https://img.shields.io/badge/licence-freeware-blue?style=flat-square)](LICENSE)

<p align="center">
  <img src="screenshots/windows/00-hero-desktop-and-android.png" alt="Nyq for Windows and Android" width="900" />
</p>

## Nyq player

A local-first hi-res music player for **Android** and **Windows** (macOS planned). It sends your files to a DAC untouched, plays DSD, and can upsample PCM to DSD in real time.

### Shared
- **Hearing safety first:** Safe start level (−48 dB) on unconfirmed DACs without hardware volume control, per-DAC volume policies, and confirmation before full-scale native DSD or 0.0 dB.
- **Bit-perfect PCM & native DSD:** Plays FLAC, WAV, AIFF, ALAC, MP3, AAC, Ogg Vorbis, Opus, and DSF/DFF (native DSD or DoP v1.1).
- **Real-time PCM → DSD upsampling:** Selectable modulator order, oversampling filter, and live CPU speed check.
- **Transparent Signal Path:** Shows every processing stage from file to DAC and states plainly whenever output is not bit-perfect.
- **Parametric & Graphic EQ, Crossfeed, Polarity & Loudness:** 10-band Graphic EQ, interactive Parametric EQ, Bauer (bs2b) headphone crossfeed, absolute polarity, and BS.1770-4 loudness levelling.
- **Live Metering:** Analogue-style VU dials, L/R peak/RMS bars, stereo balance, spectrum analyser, and LUFS / True Peak history.

### Windows (10/11; macOS planned)
- **64-bit ASIO & WASAPI Exclusive:** Native DSD64–DSD512 (ASIO) and polled exclusive PCM/DoP (WASAPI) with unplugged-DAC detection and configurable auto-release.
- **Signal path card:** 3-column layout (`This PC`, `How Nyq sends`, `DAC`) pinned at the top of Output, with `Source → Path → DAC` boxes, Path popover, one authoritative rate everywhere, and **Find ASIO driver** when your DAC has none installed.
- **Interface size:** 100–150% in **Settings > Appearance** for screens at 100% Windows scaling; EQ and Output keep the side panel on wide windows.
- **Smooth large libraries:** Thumbnail protocol (`nyq-art`), windowed paging, and strict virtualisation tested smoothly up to 50,000 tracks.
- **Precise volume popover:** Vertical dB slider (`0.5 / 1 / 3 dB` steps), per-DAC ceiling (`Never louder than`), TPDF dither below 0 dB, and bit-perfect bypass at 0.0 dB.
- **Now Playing, Lyrics & Mini Player:** Karaoke line fill, font/size picker (`Aa`) with **Find other lyrics online** (prefers synced lyrics) and **Find a better cover**, optional offline Japanese romaji build, touchpad swipe open/close, and always-on-top Mini Player.
- **Spectrogram:** A scrolling spectrum-over-time under the spectrum in the Meters tab and on the Meters page.
- **Offline by default, optional online lookup:** Asks before any single lookup (LRCLIB lyrics, MusicBrainz / Cover Art Archive covers) and supports saving in Nyq, next to music, or inside tags with audio-checksum verification and 30-day undo.
- **Grouped Tracks & Maintenance:** `Group by album` with sticky headers, tag editor, duplicate finder, hide rules, scan diagnostics, and Memory Basic mode.

### Android
- **Exclusive USB DAC access:** Pauses safely before routing audio to an unclaimed USB DAC, with Remaster PCM upsampling and configurable DSD buffer ahead.
- **Offline library, stats & share cards:** Fast search, format badges, favourites, playlists, listening stats, backup/restore, and Story/Square/Minimal share cards.

## What "bit-perfect" means in Nyq

Nyq reports what actually reaches your DAC, never marketing labels:

- **Having an upsampler does not make playback non-bit-perfect.** Upsampling, EQ, crossfeed, loudness levelling, polarity inversion, and balance are all **off by default**. With exclusive DAC access and volume bypassed (`0.0 dB` or controlled on the DAC), Nyq sends the original decoded file samples untouched — and shows **Bit-perfect**.
- **PCM → DSD upsampling is not claimed as bit-perfect or as a native DSD recording.** Turning it on immediately flips the Signal Path to **Not bit-perfect** and says: *"Upsampled on purpose: bit-perfect is off while DSD upsampling is on."* The DAC receives a real-time sigma-delta 1-bit DSD stream (native DSD or DoP v1.1) synthesized from your PCM file. That is optional DSP, not original DSD mastering.
- **Native DSD files (`DSF` / `DFF`) are sent untouched** as native DSD (ASIO) or DoP v1.1 when the DAC supports it — no PCM conversion and no digital volume scaling.
- **How Nyq Halo "bit-perfect" works:** Halo is a separate capture utility, not a file player. It receives audio through Android's playback capture stream (after another app has already decoded or mixed it), not directly from a file on disk. In Halo's Bit-perfect mode, Halo skips its own EQ, DSP, and volume scaling and packs the **exact captured integer PCM samples** straight to the USB DAC without adding resampling or alteration. It does not claim to undo anything Android or the source app did before capture.

## Nyq Halo

A separate Android app that sends the sound of **other apps**, such as a streaming app, to your USB DAC. It works without the Nyq player.

- **Four outputs:** Bit-perfect, EQ only, DSD64 and DSD128 (over DoP). DSD128 needs a DAC that takes 352.8 kHz and a fast enough device; Halo checks both.
- **EQ for every app:** Parametric with a graph you can drag, or ten graphic sliders, with AutoEQ import and profiles per app and per headphone.
- **Live meters:** Loudness (LUFS), true peak, delay, CPU and dropouts.
- **Signal path:** Shows each step from the app to the DAC and says when the sound is changed.
- **Safe volume:** A new DAC starts at −30 dB.

<table>
  <tr>
    <td align="center"><img src="screenshots/halo-tablet/01-home.jpg" width="410" alt="Nyq Halo Home playing Apple Music as DSD64" /><br /><sub><b>Home (DSD64)</b></sub></td>
    <td align="center"><img src="screenshots/halo-tablet/04-meters.jpg" width="410" alt="Nyq Halo Meters" /><br /><sub><b>Meters</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/halo-tablet/03-eq.jpg" width="410" alt="Nyq Halo parametric EQ" /><br /><sub><b>Parametric EQ</b></sub></td>
    <td align="center"><img src="screenshots/halo-tablet/02-apps.jpg" width="410" alt="Nyq Halo Apps" /><br /><sub><b>Output &amp; EQ per app</b></sub></td>
  </tr>
</table>

Phone layout, dark theme:

<table>
  <tr>
    <td align="center"><img src="screenshots/halo-phone/01-home-dark.png" width="205" alt="Nyq Halo Home, phone layout, dark theme" /><br /><sub><b>Home</b></sub></td>
    <td align="center"><img src="screenshots/halo-phone/02-apps-dark.png" width="205" alt="Nyq Halo Apps, phone layout, dark theme" /><br /><sub><b>Apps</b></sub></td>
    <td align="center"><img src="screenshots/halo-phone/03-eq-dark.png" width="205" alt="Nyq Halo EQ, phone layout, dark theme" /><br /><sub><b>EQ</b></sub></td>
    <td align="center"><img src="screenshots/halo-phone/04-meters-dark.png" width="205" alt="Nyq Halo Meters, phone layout, dark theme" /><br /><sub><b>Meters</b></sub></td>
  </tr>
</table>

**Before you install:**

- Requires **Android 10 or later**, an **arm64** device and a **USB DAC**.
- Android calls the capture permission screen recording or casting. Halo only uses the sound. From Android 14 on, Android asks each time you turn Halo on.
- Some apps don't allow their sound to be captured. Halo can't hear those.
- On Huawei and Honor devices, set the audio output in the control panel to **This device** after plugging in the DAC, or the sound can have gaps. Halo shows the steps.
- It is an early release, mainly tested on a Huawei MatePad Pro with Apple Music.

**Download:** [Nyq-Halo-0.2.0.apk](https://github.com/aannaanndag/nyq-releases/releases/download/halo-v0.2.0/Nyq-Halo-0.2.0.apk) · [Release notes](https://github.com/aannaanndag/nyq-releases/releases/tag/halo-v0.2.0)

## Privacy

- **Android:** No internet permission. It collects nothing and sends nothing. Finding lyrics online needs the separate Nyq Link app, which sends the song, artist, album and length to lrclib.net only when you tap **Find lyrics**.
- **Nyq Halo:** No internet permission. It collects nothing and sends nothing.
- **Windows:** Offline unless you explicitly go online to find lyrics or covers (always asks first unless disabled or in a timed online window). Zero accounts and zero tracking.

## Download

| Platform | Version | Downloads |
| :--- | :--- | :--- |
| **Android (Beta)** | **[v1.0.0-beta.4](https://github.com/aannaanndag/nyq-releases/releases/tag/v1.0.0-beta.4)** (`versionCode 30`) | [nyq-1.0.0-beta.4-release.apk](https://github.com/aannaanndag/nyq-releases/releases/download/v1.0.0-beta.4/nyq-1.0.0-beta.4-release.apk) · [SHA256SUMS.txt](https://github.com/aannaanndag/nyq-releases/releases/download/v1.0.0-beta.4/SHA256SUMS.txt) · [libusb-source-bdd7079.zip](https://github.com/aannaanndag/nyq-releases/releases/download/v1.0.0-beta.4/libusb-source-bdd7079.zip) |
| **Nyq Halo (Android)** | **[halo-v0.2.0](https://github.com/aannaanndag/nyq-releases/releases/tag/halo-v0.2.0)** (`versionCode 17`) | [Nyq-Halo-0.2.0.apk](https://github.com/aannaanndag/nyq-releases/releases/download/halo-v0.2.0/Nyq-Halo-0.2.0.apk) · [SHA256SUMS.txt](https://github.com/aannaanndag/nyq-releases/releases/download/halo-v0.2.0/SHA256SUMS.txt) · [libusb-source-bdd7079.zip](https://github.com/aannaanndag/nyq-releases/releases/download/halo-v0.2.0/libusb-source-bdd7079.zip) |
| **Windows (x64)** | **[desktop-v1.1.0-build6](https://github.com/aannaanndag/nyq-releases/releases/tag/desktop-v1.1.0-build6)** (build 6) | [Nyq-1.1.0-6-windows-x64-setup.exe](https://github.com/aannaanndag/nyq-releases/releases/download/desktop-v1.1.0-build6/Nyq-1.1.0-6-windows-x64-setup.exe) (`7.88 MB`) · [Nyq-1.1.0-6-windows-x64.zip](https://github.com/aannaanndag/nyq-releases/releases/download/desktop-v1.1.0-build6/Nyq-1.1.0-6-windows-x64.zip) (`7.77 MB`) · [SHA256SUMS.txt](https://github.com/aannaanndag/nyq-releases/releases/download/desktop-v1.1.0-build6/SHA256SUMS.txt) |
| **Windows (x64 + Romaji)** | **[desktop-v1.1.0-build6](https://github.com/aannaanndag/nyq-releases/releases/tag/desktop-v1.1.0-build6)** (build 6) | [Nyq-1.1.0-6-windows-x64-romaji-setup.exe](https://github.com/aannaanndag/nyq-releases/releases/download/desktop-v1.1.0-build6/Nyq-1.1.0-6-windows-x64-romaji-setup.exe) (`14.81 MB`) · [Nyq-1.1.0-6-windows-x64-romaji.zip](https://github.com/aannaanndag/nyq-releases/releases/download/desktop-v1.1.0-build6/Nyq-1.1.0-6-windows-x64-romaji.zip) (`17.92 MB`) |

> **Which Windows download?** Choose the standard build (`Nyq-1.1.0-6-windows-x64`) for the smallest download, or the **romaji** build if you want offline Japanese lyrics romanisation (bundled IPADIC dictionary). Both are standalone builds without Nyq Link and share the same app ID and data folder, so switching keeps your library and settings. Use the `-setup.exe` installer, or the `.zip` for a portable copy.

## Windows Screenshots

<p align="center">
  <img src="screenshots/windows/00-hero-desktop.png" alt="Nyq Desktop Meters" width="840" />
</p>

<details>
<summary>Home &amp; Library (6 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/windows/01-home-and-library/01-home-dark.png" width="410" alt="Desktop Home Dark" /><br /><sub><b>Home (Dark)</b></sub></td>
    <td align="center"><img src="screenshots/windows/01-home-and-library/01-home-light.png" width="410" alt="Desktop Home Light" /><br /><sub><b>Home (Light)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/windows/01-home-and-library/02-albums-grid-dark.png" width="410" alt="Desktop Albums Grid" /><br /><sub><b>Albums Grid</b></sub></td>
    <td align="center"><img src="screenshots/windows/01-home-and-library/03-tracks-grouped-dark.png" width="410" alt="Desktop Tracks Grouped by Album" /><br /><sub><b>Tracks (Grouped by album)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/windows/01-home-and-library/04-tracks-sort-menu-dark.png" width="410" alt="Desktop Tracks Sort Menu" /><br /><sub><b>Tracks Sort Popover</b></sub></td>
    <td align="center"><img src="screenshots/windows/01-home-and-library/05-listening-stats-dark.png" width="410" alt="Desktop Listening Stats" /><br /><sub><b>Listening Stats</b></sub></td>
  </tr>
</table>

</details>

<details>
<summary>Now Playing, Lyrics &amp; Mini Player (5 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/windows/02-now-playing/01-now-playing-cover-dark.png" width="410" alt="Desktop Now Playing Cover" /><br /><sub><b>Cover View (Playing)</b></sub></td>
    <td align="center"><img src="screenshots/windows/02-now-playing/03-now-playing-cover-paused-dark.png" width="410" alt="Desktop Now Playing Cover Paused" /><br /><sub><b>Cover View (Paused — dimmed &amp; scaled)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/windows/02-now-playing/02-now-playing-lyrics-dark.png" width="410" alt="Desktop Lyrics Dark" /><br /><sub><b>Lyrics View (Dark)</b></sub></td>
    <td align="center"><img src="screenshots/windows/02-now-playing/02-now-playing-lyrics-light.png" width="410" alt="Desktop Lyrics Light" /><br /><sub><b>Lyrics View (Light)</b></sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="screenshots/windows/02-now-playing/04-mini-player-dark.png" width="360" alt="Desktop Mini Player" /><br /><sub><b>Mini Player</b></sub></td>
  </tr>
</table>

</details>

<details>
<summary>Audio Engine, Output, EQ &amp; Volume (4 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/windows/03-audio-engine-and-meters/01-output-signal-path-dark.png" width="410" alt="Desktop Output Signal Path" /><br /><sub><b>Output &amp; Signal Path</b></sub></td>
    <td align="center"><img src="screenshots/windows/03-audio-engine-and-meters/02-meters-full-dark.png" width="410" alt="Desktop Full Meters" /><br /><sub><b>VU Meters, Spectrum &amp; Loudness</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/windows/03-audio-engine-and-meters/03-eq-studio-dark.png" width="410" alt="Desktop EQ Studio" /><br /><sub><b>Dual EQ Studio</b></sub></td>
    <td align="center"><img src="screenshots/windows/03-audio-engine-and-meters/04-precise-volume-popover-dark.png" width="410" alt="Desktop Precise Volume Popover" /><br /><sub><b>Precise Volume Popover</b></sub></td>
  </tr>
</table>

</details>

<details>
<summary>Settings (4 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/windows/04-dac-and-settings/01-settings-online-dark.png" width="410" alt="Desktop Settings Online" /><br /><sub><b>Online &amp; Tag Writing</b></sub></td>
    <td align="center"><img src="screenshots/windows/04-dac-and-settings/02-settings-memory-dark.png" width="410" alt="Desktop Settings Memory" /><br /><sub><b>Memory Mode</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/windows/04-dac-and-settings/03-settings-playback-dark.png" width="410" alt="Desktop Settings Playback" /><br /><sub><b>Playback</b></sub></td>
    <td align="center"><img src="screenshots/windows/04-dac-and-settings/04-settings-library-dark.png" width="410" alt="Desktop Settings Library" /><br /><sub><b>Library &amp; Tag Undo</b></sub></td>
  </tr>
</table>

</details>

## Android Screenshots

### Audio Engine & DSP

<table>
  <tr>
    <td align="center"><img src="screenshots/android-phone/03-audio-engine-and-meters/01-signal-path-usb-dsd128.jpg" width="205" alt="Signal Path USB Direct DSD128" /><br /><sub><b>Signal Path (DSD128 DoP)</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/03-audio-engine-and-meters/03-loudness-lufs.jpg" width="205" alt="Live LUFS Loudness" /><br /><sub><b>Live LUFS &amp; True Peak</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/03-audio-engine-and-meters/04-meters-vu-spectrum.jpg" width="205" alt="VU &amp; Spectrum Meters" /><br /><sub><b>VU &amp; Spectrum Meters</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/03-audio-engine-and-meters/05-parametric-eq-graph.jpg" width="205" alt="Parametric EQ Graph" /><br /><sub><b>Parametric EQ Graph</b></sub></td>
  </tr>
</table>

<details>
<summary>Home &amp; Library (4 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/android-phone/01-home-and-library/01-home.jpg" width="205" alt="Home" /><br /><sub><b>Home</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/01-home-and-library/02-library-albums.jpg" width="205" alt="Albums Grid" /><br /><sub><b>Albums Grid</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/01-home-and-library/03-library-songs-sort.jpg" width="205" alt="Songs &amp; Sort Menu" /><br /><sub><b>Songs &amp; Sort Menu</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/01-home-and-library/04-search.jpg" width="205" alt="Offline Search" /><br /><sub><b>Offline Search</b></sub></td>
  </tr>
</table>

</details>

<details>
<summary>Now Playing, Fullscreen &amp; Share (8 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/android-phone/02-now-playing/01-now-playing-usb-dsd128.jpg" width="205" alt="Now Playing USB DSD128" /><br /><sub><b>USB Direct (DSD128)</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/02-now-playing/02-now-playing-usb-pcm-mp3.jpg" width="205" alt="Now Playing USB PCM MP3" /><br /><sub><b>USB Direct (MP3 320)</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/02-now-playing/03-now-playing-device-playing.jpg" width="205" alt="Now Playing Device Playing" /><br /><sub><b>Device Output (Playing)</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/02-now-playing/04-now-playing-device-paused.jpg" width="205" alt="Now Playing Device Paused" /><br /><sub><b>Device Output (Paused)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/android-phone/02-now-playing/05-fullscreen-art.jpg" width="205" alt="Fullscreen Art" /><br /><sub><b>Fullscreen Art</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/02-now-playing/06-ambient-mode.jpg" width="205" alt="Ambient Mode" /><br /><sub><b>Ambient Mode</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/02-now-playing/07-share-card.jpg" width="205" alt="Share Card Generator" /><br /><sub><b>Share Card</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/02-now-playing/08-now-playing-menu.jpg" width="205" alt="Now Playing Menu" /><br /><sub><b>Now Playing Menu</b></sub></td>
  </tr>
</table>

</details>

<details>
<summary>More Audio &amp; EQ (4 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/android-phone/03-audio-engine-and-meters/02-signal-path-android-mixer.jpg" width="205" alt="Signal Path Android Mixer" /><br /><sub><b>Signal Path (Android Mixer)</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/03-audio-engine-and-meters/06-eq-parametric-preset.jpg" width="205" alt="Parametric EQ Presets" /><br /><sub><b>Parametric EQ Presets</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/03-audio-engine-and-meters/07-eq-graphic.jpg" width="205" alt="Graphic EQ" /><br /><sub><b>Graphic EQ</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/03-audio-engine-and-meters/08-crossfeed.jpg" width="205" alt="Headphone Crossfeed" /><br /><sub><b>Crossfeed</b></sub></td>
  </tr>
</table>

</details>

<details>
<summary>USB DAC, DSD128 &amp; Output Settings (6 screenshots)</summary>

<table>
  <tr>
    <td align="center"><img src="screenshots/android-phone/04-dac-and-settings/01-settings-usb-dac.jpg" width="205" alt="USB DAC Settings" /><br /><sub><b>USB DAC Access</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/04-dac-and-settings/02-dac-volume-control.jpg" width="205" alt="DAC Volume Control" /><br /><sub><b>DAC Volume Control</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/04-dac-and-settings/03-settings-dsd128.jpg" width="205" alt="DSD128 Upsampling Settings" /><br /><sub><b>DSD128 Settings</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/android-phone/04-dac-and-settings/04-settings-remaster-pcm.jpg" width="205" alt="Remaster PCM Upsampler" /><br /><sub><b>Remaster (PCM Upsampler)</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/04-dac-and-settings/05-settings-dac-voltage-headphones.jpg" width="205" alt="DAC Voltage &amp; Headphones" /><br /><sub><b>DAC Voltage &amp; Headphones</b></sub></td>
    <td align="center"><img src="screenshots/android-phone/04-dac-and-settings/06-settings-ambient-screen.jpg" width="205" alt="Ambient Screen Settings" /><br /><sub><b>Ambient Screen Settings</b></sub></td>
  </tr>
</table>

</details>

## Install

### Windows
- Requires **Windows 10 or 11 (64-bit)**.
- **Installer:** Close Nyq (including the tray icon) and run `Nyq-1.1.0-6-windows-x64-setup.exe` (or `-romaji-setup.exe`). It installs for your user account only and updates an earlier installed copy in place.
- **Portable zip:** Close Nyq (including the tray icon), extract `Nyq-1.1.0-6-windows-x64.zip` (or `-romaji.zip`) to a new folder and run `Nyq.exe`.
- Either way your library and settings are kept; they live in `%LOCALAPPDATA%\NyqRust`. **Settings > About** shows build 6.

### Android
- Requires **Android 7.0 or later**.
- **arm64 only:** 32-bit (`armeabi-v7a`) phones and music players are not supported.
- Download `nyq-1.0.0-beta.4-release.apk`, open it on your device, and allow *Install unknown apps* if prompted. Installs directly over `beta.2` and `beta.3`.

## Upgrading Android from beta.1

`1.0.0-beta.2` switches from the temporary test key used in `1.0.0-beta.1` to the final signing key, so this upgrade requires one uninstall:

1. In your current Nyq: **Settings > Backup > Export backup** (save it outside the app, for example to `Downloads`).
2. Uninstall Nyq (and Nyq Link if you have it).
3. Install `nyq-1.0.0-beta.2-release.apk`.
4. Open **Settings > Library > Add folder** to add your music folders again and let the scan finish, then go to **Settings > Backup > Import backup** to restore.
5. This is the last reinstall: later versions install over beta.2.

Backup restores your playlists, custom smart playlists, favourites, play counts, listening history, hidden-track rules, custom EQ presets, DAC/headphone profiles (without volume levels), per-track polarity settings, loudness scan results, and appearance/library preferences. Your music files, folders, and USB permissions stay out of the backup and come back via step 4.

## Verify

### Android APK
```bash
sha256sum -c SHA256SUMS.txt
apksigner verify --print-certs nyq-1.0.0-beta.4-release.apk
```

Expected SHA-256 certificate fingerprint:

```
38:4C:BE:B5:2A:FB:D9:13:34:F0:DC:81:88:76:DB:67:C4:4C:A0:57:BA:A9:19:CD:F2:2A:5D:A0:1B:49:52:3C
```

### Windows (PowerShell)
```powershell
Get-FileHash Nyq-1.1.0-6-windows-x64-setup.exe -Algorithm SHA256
```

<!-- user: check this list -->
## Tested on

- **Windows:** Windows 11 laptop (`1920 × 1080`, 125% scaling)
- **Phones & tablets:** Huawei Mate 30, Huawei MatePad Pro (HarmonyOS 4.2), Astell&Kern Activo P1
- **USB DACs:** Khadas Tone2 Pro, Questyle M15

Other devices are untested: reports welcome.

## Feedback

- **Bug reports:** Open a report via [GitHub Issues](https://github.com/aannaanndag/nyq-releases/issues/new/choose). For audio, USB DAC, or crash problems, include the text from **Settings > About > Diagnostics**.
- **Questions and ideas:** Use [GitHub Discussions](https://github.com/aannaanndag/nyq-releases/discussions).

## Docs and notices

- [RELEASE-NOTES-windows-1.1.0.md](RELEASE-NOTES-windows-1.1.0.md) — Nyq for Windows 1.1.0 (build 6) release notes & SHA-256 hashes
- [BETA.md](BETA.md) — Beta guide, upgrade steps, and known issues
- [CHANGELOG.md](CHANGELOG.md) — Release history
- [NOTICE](NOTICE) — Third-party open-source licences and `libusb` notice
- [LICENSE](LICENSE) — Nyq freeware licence
