# Changelog
All notable changes to Nyq. Format: Keep a Changelog.

## [Unreleased]

## [Desktop 1.1.0 (build 5)] - 2026-12-20

### Added
- Redesigned 3-column Signal path card (`This PC`, `How Nyq sends`, `DAC`) with compact `Source → Path → DAC` boxes and click/keyboard Path popover.
- Full Windows **Nyq Link** v1: unified master switch (zero open sockets when off), LAN adapter selector skipping VPNs and non-private addresses by default, fixed-port UPnP/DLNA MediaRenderer with `SO_REUSEADDR` SSDP discovery, local media folder sharing, and `/remote/v1` contract `1.1` support (`outputModes`, `signalPath`, `volume.db`/`ceiling`, `X-Art-Source-Px`).
- Hearing safety (−48 dB safe start on unconfirmed exclusive DACs, per-DAC volume control mode, confirmation for native DSD / 0.0 dB), precise vertical dB volume popover (`0.5 / 1 / 3 dB` steps, per-DAC ceiling, TPDF dither below 0 dB), `Group by album` sticky headers, offline-first online lyrics/cover lookup with confirmation dialog, and checksum-verified tag writing with 30-day undo (Round 4).

### Changed
- Smooth large-library architecture: `nyq-art` thumbnail protocol, windowed SQLite paging, rAF-coalesced virtualisation, and automatic OOM recovery tested up to 50,000 tracks.
- Shared-mode WASAPI rate now drives one authoritative path state everywhere across header, DAC card, path boxes, popover, player bar, and Now Playing.
- Lyrics view keeps layout steady when the queue ends, removes cover-size tooltip in full-screen lyrics, and dims/scales covers while paused without a play icon overlay.

### Fixed
- Eliminated Windows console window flash during Firewall checks (`52401e6`).
- Fixed DLNA media server compatibility handling and surfaced the pairing approval banner clearly (`52401e6`).
- Fixed blurred cover edge line in light-theme Lyrics view.

## [Nyq Link 0.3.1] - 2026-12-20

### Added
- Tablet Now Playing remote layout matching Nyq's tablet UI (`smallestScreenWidthDp >= 600`): two-column landscape (`>= 900 dp` wide) with square cover + `Queue | Signal path` card, centred portrait column with draggable bottom sheet, and compact-height split-screen layout (`< 480 dp`).
- Top bar device pill with paired-device switcher sheet; idle, disabled, and connection-lost states keep the dimmed cover in place.
- Optional contract `1.1` parsing (`outputModes`, ordered `signalPath` stages/verdict, `volume.db`/`ceiling`, `X-Art-Source-Px`) with clean `0.3.0` fallback.
- High-resolution cover loading (`600`/`1000`/`1600` buckets up to `2048 px`, `ARGB_8888`, `FilterQuality.High`, 150 ms cross-fade, current + next memory cap).
- Tablet width cap (`720 dp` centred) for Players tab and mini control bar.

### Changed
- Phones (`< 600 dp` smallest width) remain completely unchanged from `0.3.0`.
- Window-size driven live switching preserves active tab, bottom sheet state, and queue scroll position across rotation and floating-window resizing.

## [1.0.0-beta.3] - 2026-12-18

### Added
- Remote control from Nyq Link (play, pause, skip, seek, queue, Output mode, volume). Music stays on the playing device; turn off in **Settings > Playback > Let Nyq Link control playback**.
- Balance (up to 6 dB, attenuate only) and Mono per output, included in Backup. Uses DAC hardware channel volume when supported.
- USB DAC capability probing (**What this DAC accepts** in Settings > Output and Diagnostics) plus per-DAC output mode (Exclusive, Through Android, Android bit-perfect experimental).
- Now Playing Output row & sheet (Original, Remaster, DSD64, DSD128), artist menu, and hold actions on main controls.
- Dynamic range (DR) scan/display/sort/stats and Loudness "This track" card + peak hold line on Meters.
- Lyrics tab, chip, current-line tracking, and per-track offset in Now Playing and full screen.
- ABX blind test with waveform loop drag, loudness check/Trim B, 60 ms switching buffer, and tablet layout.
- Contextual tips, battery saver DSD option, and What's new in Settings > About.

### Changed
- Unaccepted DAC rates switch cleanly to **Match the DAC** (default) or **Resample to a rate you pick**.
- Unified Settings > EQ (Parametric · Graphic) sharing state with Now Playing; EQ A/B "Original" keeps preamp.
- DSD upsampling renders in bursts; Now Playing tabs ordered Queue, Lyrics, Signal path, Loudness, Meters, EQ.

### Fixed
- Output changes apply immediately; Release the DAC closes USB cleanly and reports honestly if replugging is required.
- Settings tabs no longer open scrolled partway down.

## [1.0.0-beta.2] - 2026-12-14

### Added
- Final release signing key used across all builds, so future updates install in place without uninstalling.
- One-line notice at the top of Settings > About on earlier test-key builds reminding you to export a backup before upgrading to 1.0.0-beta.2.
- Corresponding `libusb` LGPL-2.1 source archive (`libusb-source-bdd7079.zip`) attached to each release alongside the APK and `SHA256SUMS.txt`.

### Changed
- Switching from the test key used in 1.0.0-beta.1 to the final signing key requires a one-time backup, uninstall, and reinstall (follow the upgrade steps in `BETA.md` and `README.md`).
- Updated Nyq's licence to freeware and refreshed `NOTICE` and Settings > About > Licences to match only the components bundled in the app.
- Cleaned up `CHANGELOG.md`, `BETA.md`, and issue report templates in plain user language.

### Fixed
- Fixed "Fill from file name" pattern matching on Android 7.0–7.1.

## [1.0.0-beta.1] - 2026-12-14

### Highlights
- **Audio and USB DAC:** Safer USB DAC start-up (pauses instead of playing loudly through Android before access is granted), safe digital start level, configurable DSD upsampling buffer, gapless playback fixes, and Remaster PCM upsampling.
- **Now Playing:** Responsive spacing across phones, tablets, split-screen, and floating windows, aligned fixed-width elapsed/remaining times, animated paused cover art, pinchable cover sizes (Small, Medium, Large), and Fullscreen / Ambient modes.
- **Library:** Queue-from-song in Songs, album and folder queue actions, Favourites, Most played, Recently played, Listening analytics, format badges (`Lossy`, `CD`, `Hi-Res`, `DSD`), and backup/restore including favourites and listening history.
- **EQ and meters:** 10-band Graphic EQ, Parametric EQ with an interactive full-screen response graph editor, headphone Crossfeed with A/B toggle, live LUFS/True Peak loudness, and VU / 24-band spectrum meters.
- **Settings and safety:** Top-bar Settings gear, docked library player on tablets, Huawei/Honor background playback guidance, DAC power draw diagnostics, and Nyq Link support for network shares.
- **Sharing:** Share card generator (Story, Square, Minimal) with optional gear, audio badge, and progress bar, saved to `Pictures/Nyq`.

<details>
<summary>Detailed changes in 1.0.0-beta.1</summary>

### Audio and USB DAC
- Nyq no longer plays through Android to a connected USB DAC before it has access. It pauses (queue and position kept) and shows "Waiting for access to `<DAC>`" with "Allow access" and "Play through Android at a safe level". It never resumes by itself.
- If Nyq cannot get exclusive access after you allowed it, it says so and offers the same two buttons.
- When Android sends sound to a USB device, Nyq uses a digital volume in dB, starting at your Start level (default -48 dB), within your Maximum level. Android's own volume is not changed. The Signal path shows "Android output to `<DAC>`", the digital volume and an amber dot.
- Playing through Android to a USB DAC always starts at your safe Start level on every device type including music players, and shows the dB volume slider moved in 1 dB steps by hardware volume keys.
- Allowing USB access is recognised on Android 12 and later, and Nyq tries to take the DAC right away.
- DAC with its own knob: the level stays at 0 dB. The speaker icon turns Software volume on and off; the volume keys follow it. If a DAC does not confirm its volume, the row says so.
- Long-press the volume row, or use "DAC volume type" in the menu, to change how Nyq treats a USB DAC. A change never makes it louder: the volume drops to a safe level first.
- New setting Settings > Output > Advanced: "Buffer ahead for DSD upsampling" (2, 4 or 8 s, default 4 s). PCM to DSD64/DSD128 renders ahead, starts after 300 ms and fills the buffer first.
- Changing gain, EQ, crossfeed or polarity during DSD upsampling re-renders from the current position (at most once per 150 ms). DAC hardware volume does not.
- Playback position, track title and play count follow what you hear rather than what is buffered ahead; resuming after releasing the DAC continues where you paused.
- New setting Pause between tracks (Off, 1 s, 2 s, 3 s), with gapless kept as the default; no gap at track changes on phone output when tracks share the same format.
- Audio processing prioritises real-time rendering on Android 12 and later.

### Now Playing
- Spacing adapts to every screen size across phones, tablets, split-screen and floating windows; elapsed and remaining/total time sit at the two ends of the progress bar in fixed-width labels so the bar keeps its length.
- Art, title, scrubber, buttons and volume share aligned edges; on tablet portrait the column is wider and centred, and a paused cover dims and shrinks slightly before animating back on play.
- The cover comes in Small, Medium and Large (pinch it or choose in Settings > Appearance); each window type remembers its own size.
- Tap the right time to switch between time left and total time; the song info line no longer repeats the length.
- Shuffle and Repeat are grey when off and accent coloured with a dot when on; the closed "Up next" bar on phone Now Playing has a transparent background and centred text.
- Track changes on Now Playing happen only on a quick sideways flick and bounce when there is no next/previous track.
- Fullscreen art and Ambient buttons are at least 48 dp with smoother grow/shrink transitions; switching between Queue, Signal path, Loudness, Meters and EQ slides cleanly.
- Every step in Signal path that has a matching setting opens it, scrolls to it and highlights it briefly.
- Phone Now Playing in landscape places tab labels at the bottom right and opens the sheet on the right side; phones stay in portrait while tablets rotate.

### Library
- Tapping a song in Songs queues the whole visible list starting at that song (switchable to "Play just its album" in Settings > Playback).
- Album and folder menus support Play next, Add to queue and Add to playlist with Undo.
- Added Favourites (heart in Now Playing, song menu and track info sheet), a fixed Favorites playlist, Most played and Recently played lists, and Library > Listening statistics (week, month, year, all time).
- A play counts after half the song or 4 minutes; settings in Settings > Library let you pause or clear history, hide built-in lists, reorder sections and show album artists only.
- Format badges (`Lossy`, `CD`, `Hi-Res`, `DSD`) appear on songs, albums and the queue with configurable display modes; `Hi-Res` means above 16-bit or above 48 kHz consistently everywhere.
- Natural number sorting (`5am`, `19`, `21`, `1989`) and a new Source filter in Phone Library when Nyq Link devices are paired.
- Backups include favourites and listening history while keeping compatibility with older backup files.
- Scanning enforces step timeouts so unreachable network shares are skipped without wiping your library, showing clear status and Retry/Cancel controls.

### EQ and meters
- EQ offers 10-band Graphic (with 6 presets) and Parametric modes, plus a full-screen response graph editor (drag for frequency/gain, pinch for width, long-press to add bands, A/B compare).
- Headphone Crossfeed options (Off, Light, Medium, Strong) with A/B toggle.
- Live LUFS / True Peak loudness tiles of uniform size; VU and 24-band spectrum meters with centred titles, amber/red thresholds (-6 / -1 dBFS) and Reset peak button.
- Meters stop updating in the background when hidden; EQ and meter counters report 0 when switched off.

### Settings, shell and safety
- Settings moved to a top-right gear icon on every screen with a top bar; tablet Library embeds the player inside the Browse card and animates smoothly between views.
- Home keeps Continue listening and Output pinned at the top while albums scroll beneath; the Output card splits into two equal halves.
- Tapping the N logo opens About (version, What's new, Licences, Diagnostics); What's new can be shown once after updates.
- Huawei and Honor devices show a Settings > Playback card linking to background playback system settings.
- On dedicated music players (DAPs), Nyq offers the compact DAP layout once without switching automatically.
- Standard Android media controls with cover art and favourite heart; dismissible "DAC unplugged" banner; USB DAC current draw display and optional power draw check in Diagnostics.
- Plus Jakarta Sans set as default UI font (existing font choices preserved); setting descriptions wrap cleanly without truncation.

### Sharing
- Share cards (Story, Square or Minimal) accessible from the Now Playing menu or long-pressing the cover, with toggles for audio line, gear, progress bar and Nyq mark, saved to `Pictures/Nyq`.

</details>
