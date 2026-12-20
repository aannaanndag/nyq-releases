# Nyq Link (Android) v0.3.1 — Draft Release Notes

> Local draft ready to review before publishing to `aannaanndag/nyq-releases`.
> Source commit on `nyq-link` (`main`): `8a7e0e8` (`versionCode 5`).

## Assets & SHA-256

| File | Size | SHA-256 |
| :--- | ---: | :--- |
| `nyq-link-0.3.1-release.apk` | 4.63 MB (4,856,262 B) | `5fa14e8a441542023e1a980238828a7374446547f1258a63c42afe8ae1aed9ff` |

Signing certificate SHA-256 fingerprint (matches `0.3.0`, installs in place without uninstalling):

```
38:4C:BE:B5:2A:FB:D9:13:34:F0:DC:81:88:76:DB:67:C4:4C:A0:57:BA:A9:19:CD:F2:2A:5D:A0:1B:49:52:3C
```

## Highlights

- **Tablet Now Playing remote layout:** On tablets (`smallestScreenWidthDp >= 600`), the remote now matches Nyq's own tablet Now Playing UI.
  - **Landscape** (`>= 900 dp` wide): Two-column layout with full-height square cover on the left, controls and a 2-tab `Queue | Signal path` detail card on the right.
  - **Portrait & floating windows:** Centred column (`min(520 dp, width - 48 dp)`) with a 40/60 leftover height split and a draggable bottom sheet (`88 dp` closed, `62%` of container height open).
  - **Compact height** (`< 480 dp`): Adapted side-by-side layout for split-screen.
  - **Phones unchanged:** Devices below `600 dp` smallest width keep the exact `0.3.0` remote screens untouched.
  - **Live switching:** Responds to rotation and floating-window resizing without losing active tab, sheet state, or queue scroll position.
- **Sharp Hi-Res covers:** Requests pixel-accurate buckets (`600`, `1000`, `1600`, max `2048`) matched to displayed size × density, decodes as `ARGB_8888` (`inScaled = false`), draws with `FilterQuality.High` and a 150 ms cross-fade, never upscales smaller bitmaps, and keeps only current + next full-size covers in memory.
- **Contract `1.1` support (backwards compatible):** Parses optional `outputModes`, ordered `signalPath` stages/verdict, `volume.db`/`ceiling`, and `X-Art-Source-Px`, falling back cleanly to `0.3.0` fields when absent. Works with both Nyq for Windows (build 5) and Nyq for Android.
- **Tablet Players tab cap:** Caps the Players list and mini control bar at `720 dp` centred on tablets.
- **Connection states & device switcher:** Top bar device pill opens a quick switcher sheet for paired Nyq devices. Idle, disabled, and connection-lost states render inside the right column while keeping the dimmed cover in place.
