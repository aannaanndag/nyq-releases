# Nyq Desktop v1.1.0 (build 5) — Draft Release Notes

> Local draft ready to review before publishing to `aannaanndag/nyq-releases`.
> Source commits on `nyq-desktop` (`round4`): `2b0f86e` (build 5) and `52401e6` (Link hotfix).

## Assets & SHA-256

| File | Size | SHA-256 |
| :--- | ---: | :--- |
| `Nyq-1.1.0-5-setup-x64.exe` | 8.59 MB (9,004,571 B) | `3FE55884933D599CDE99AD2C77AAE2E19DA66BE377FA69F34E83A43BA2C45597` |
| `Nyq-1.1.0-5-windows-x64.zip` | 8.90 MB (9,329,314 B) | `8B06055C198E85E370B0F056D15931588EAE26E2B3FD1D2EBC0FEA1599172208` |
| `Nyq-1.1.0-5-romaji-setup-x64.exe` | 15.57 MB (16,323,469 B) | `FCF55DD74CB16267D7D6D8AC753C767E538CECD23DBF462397BF66A17A23E164` |
| `Nyq-1.1.0-5-windows-x64-romaji.zip` | 19.05 MB (19,973,492 B) | `8EC9CF31CAA8BC45E5B8CC224FB5C5A430CD08009F67F1A00C0E26C8848DFE89` |
| `Nyq-1.1.0-5-windows-x64-hotfix.zip` | 8.90 MB (9,331,712 B) | `55912995F7CA03D0926F9E8F2D68E5C2D40F85D75B8D2DE37265DB059C9595FB` |

> **Hotfix zip (`52401e6`):** Portable build including the silent Windows Firewall check (no console window flash), DLNA media server compatibility fixes, and surfaced approval banner.

## Highlights

### New in build 5 (Round 5 & Link hotfix)
- **Redesigned Signal path card:** Fixed-height 3-column layout (`This PC`, `How Nyq sends`, `DAC`) with compact `Source → Path → DAC` boxes, click/keyboard Path popover, and one authoritative rate across every label (header, DAC card, path boxes, popover, player bar, and Now Playing).
- **Windows Nyq Link (v1):** Unified master switch (opens zero network sockets when off), network adapter selector that skips VPNs and non-LAN interfaces by default, fixed-port UPnP/DLNA MediaRenderer with `SO_REUSEADDR` SSDP discovery, local media folder sharing, and `/remote/v1` contract `1.1` support (`outputModes`, ordered `signalPath` stages, `volume.db`/`ceiling`, and `X-Art-Source-Px` up to 2048 px).
- **Link hotfix (`52401e6`):** Eliminated console window popups during Windows Firewall checks, fixed DLNA compatibility handling, and surfaced the pairing/approval banner clearly.

### Earlier in 1.1.0 (Round 4)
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
