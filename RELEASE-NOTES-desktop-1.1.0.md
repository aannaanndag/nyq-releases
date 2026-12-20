# Nyq for Windows 1.1.0 (build 5 hotfix)

> **Fix:** the standalone (no Nyq Link) build 5 stayed on "Loading your library…", Settings would not open, and the player bar did not move, while audio kept playing. This hotfix fixes it for both builds. Close Nyq (including the tray icon), extract the new zip to a new folder and run `Nyq.exe`; your library and settings are kept. The app still reports build 5 in About.

## Hotfix downloads & SHA-256

| File | Size | SHA-256 |
| :--- | ---: | :--- |
| `Nyq-1.1.0-windows-x64-bootfix.zip` | 7.76 MB (8,139,012 B) | `3A25658608EA4558C1439F7EAE24FFB54032A8DE15CF79950A69CD0974E048FF` |
| `Nyq-1.1.0-windows-x64-romaji-bootfix.zip` | 17.92 MB (18,786,578 B) | `037FA765AC1F3EFD9AAB82DF3E54A7D5C0DCADFFA156AF61382DE29D2F3284ED` |

Portable zips only; setup installers are not republished yet.

---

# Nyq for Windows 1.1.0 (build 5) — original release

Standalone Windows release (no Nyq Link included). Requires **Windows 10 or 11 (64-bit)**.

## Downloads & SHA-256

| File | Size | SHA-256 |
| :--- | ---: | :--- |
| `Nyq-1.1.0-windows-x64-setup.exe` | 7.88 MB (8,262,963 B) | `02AE327064E6F4D7A5DFE1947CC25C18E1211F3827CF5F71CD62262A8DCFF34E` |
| `Nyq-1.1.0-windows-x64.zip` | 7.76 MB (8,138,916 B) | `CA3AA4EF00D3A42577819E9DD761FC3B6B2D8B9D9ADC2DF978E3C8A61E2F9F87` |
| `Nyq-1.1.0-windows-x64-romaji-setup.exe` | 14.76 MB (15,479,628 B) | `393988033043220DBCDE65816B19E66D16A01BF4DEC828D8BFB41FCC4DEDB94A` |
| `Nyq-1.1.0-windows-x64-romaji.zip` | 17.92 MB (18,786,727 B) | `A405E328BAF87DD930B01B43A447FFBB0F3115B6BD97F00D2A2757967F041620` |

> **Which build?** Choose the standard build (`Nyq-1.1.0-windows-x64`) for the smallest download, or the **romaji** build if you want offline Japanese lyrics romanisation (bundled IPADIC dictionary). Both share the same app ID and data folder, so switching keeps your library and settings.

## Highlights

- **Redesigned Signal path card:** Fixed-height 3-column layout (`This PC`, `How Nyq sends`, `DAC`) with compact `Source → Path → DAC` boxes, click/keyboard Path popover, and one authoritative rate across every label (header, DAC card, path boxes, popover, player bar, and Now Playing).
- **Hearing safety:** Safe −48 dB start on unconfirmed exclusive DACs, per-DAC volume control mode (`On the DAC` / `In Nyq`), and confirmation before native DSD or 0.0 dB full scale.
- **Smooth large libraries:** Thumbnail protocol (`nyq-art`), windowed SQLite paging, rAF-coalesced virtualisation, and automatic OOM recovery — tested smoothly up to 50,000 tracks.
- **Precise volume:** Vertical dB popover (`0.5 / 1 / 3 dB` steps), per-DAC ceiling (`Never louder than`), TPDF dither below 0 dB for 16/24-bit integer output, and bit-perfect bypass at 0.0 dB.
- **Grouped Tracks:** `Group by album` switch in the Tracks sort popover with sticky album headers, uniform/mixed format badges, and cross-group selection.
- **Lyrics & Pause polish:** Fixed light-theme blurred cover edge line, kept Lyrics layout steady when the queue ends, removed tooltip from full-screen Lyrics, and dimmed/scaled covers while paused without a play icon overlay.
- **Offline-first online lookup & safe tag writing:** Asks before any single online search (LRCLIB, MusicBrainz / Cover Art Archive), supports saving in Nyq, next to music, or inside music files with audio-checksum verification and 30-day undo (DSF/DFF stay read-only).

## Signal-path transparency
- Having optional PCM → DSD upsampling does **not** alter default playback: when upsampling and DSP are off, exclusive output at `0.0 dB` (or DAC volume) sends original samples untouched and reports **Bit-perfect**.
- Turning PCM → DSD upsampling on immediately reports **Not bit-perfect** (*"Upsampled on purpose"*). It generates a real-time 1-bit DSD stream from PCM and never claims the source file is native DSD.
- On Android, **Nyq Halo**'s Bit-perfect mode packs exact captured integer PCM samples straight to the USB DAC with zero Halo DSP/resampling; it captures playback streams rather than reading source files directly.

## Verify (PowerShell)
```powershell
Get-FileHash Nyq-1.1.0-windows-x64-setup.exe -Algorithm SHA256
```
Compare against `SHA256SUMS.txt` attached to this release.
