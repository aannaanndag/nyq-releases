# Nyq Desktop v1.1.0 (build 4) — Draft Release Notes

> Local draft ready to review before publishing to `aannaanndag/nyq-releases`.

## Assets & SHA-256

| File | Size | SHA-256 |
| :--- | ---: | :--- |
| `Nyq-1.1.0-windows-x64-setup.exe` | 6.12 MB (6,414,344 B) | `75A64A6652785ED6F1F2B620A5BBC87CA86E194837F3914799D34403D5AB2D5F` |
| `Nyq-1.1.0-windows-x64.zip` | 7.83 MB (8,207,695 B) | `3225057ABEC902659C39CC8ED6333C1CAC9496F9A1F4662D6D0C7AAE5529D268` |
| `Nyq-1.1.0-windows-x64-romaji-setup.exe` | 13.07 MB (13,700,517 B) | `3286DF9C39D1ECFF60D59C5D56C8708ED4805455E8DE9C0C626D4217DDD65AEE` |
| `Nyq-1.1.0-windows-x64-romaji.zip` | 17.98 MB (18,854,452 B) | `BD7E5272B49F8988AC1524CD47810056BE83FC4F29C7B50579388754C149BB42` |

## Highlights

- **Hearing safety:** Safe −48 dB start on unconfirmed exclusive DACs, per-DAC volume control mode (`On the DAC` / `In Nyq`), and confirmation before native DSD or 0.0 dB full scale.
- **Smooth large libraries:** Thumbnail protocol (`nyq-art`), windowed SQLite paging, rAF-coalesced virtualisation, and automatic OOM recovery — tested smoothly up to 50,000 tracks.
- **Precise volume:** Vertical dB popover (`0.5 / 1 / 3 dB` steps), per-DAC ceiling (`Never louder than`), TPDF dither below 0 dB for 16/24-bit integer output, and bit-perfect bypass at 0.0 dB.
- **Grouped Tracks:** `Group by album` switch in the Tracks sort popover with sticky album headers, uniform/mixed format badges, and cross-group selection.
- **Lyrics & Pause polish:** Fixed light-theme blurred cover edge line, kept Lyrics layout steady when the queue ends, removed tooltip from full-screen Lyrics, and dimmed/scaled covers while paused without a play icon overlay.
- **Offline-first online lookup & safe tag writing:** Asks before any single online search (LRCLIB, MusicBrainz / Cover Art Archive), supports saving in Nyq, next to music, or inside music files with audio-checksum verification and 30-day undo (DSF/DFF stay read-only).
- **Diagnostics:** Wait for `be37f44` rebuild if attaching the new `diagnostics.log` / `ErrorBoundary` build before public release.

## Signal-path transparency
- Having optional PCM → DSD upsampling does **not** alter default playback: when upsampling and DSP are off, exclusive output at `0.0 dB` (or DAC volume) sends original samples untouched and reports **Bit-perfect**.
- Turning PCM → DSD upsampling on immediately reports **Not bit-perfect** (*"Upsampled on purpose"*). It generates a real-time 1-bit DSD stream from PCM and never claims the source file is native DSD.
- On Android, **Nyq Halo**'s Bit-perfect mode packs exact captured integer PCM samples straight to the USB DAC with zero Halo DSP/resampling; it captures playback streams rather than reading source files directly.
