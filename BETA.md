# Nyq 1.0.0-beta.1 - beta guide

Nyq is an offline music player for Android (arm64, Android 7.0 or later). The app has no internet permission.

## Install
1. Copy `nyq-1.0.0-beta.1-release.apk` to the phone and open it. Allow "install unknown apps" for your file manager if asked.
2. It installs over an earlier Nyq 1.0.0 build and keeps your library (same signing key). Use the release APK for testing; the debug APK is only for diagnostics.
3. Optional: Nyq Link (separate app) to play from an SMB share. It is not part of this beta.

## What to test
- **Audio safety:** plug in a USB DAC. Nyq must pause and ask for access, and never start loud. Try "Play through Android at a safe level".
- **Playback:** gapless albums, seek, background playback with the screen off, headset buttons, a phone call interrupting.
- **Now Playing:** all three cover sizes (Settings), portrait on phone and tablet, split screen and a floating window. Times sit at both ends of the bar; tap the right one to switch remaining/total.
- **Library:** scan, search, sort, rescan after adding files.
- **Huawei/Honor:** background playback card in Settings > Playback.
- **Upgrade:** install over your current build; queue, library and settings stay.

## Known issues
- On a 360x640 screen the Now Playing cover gets very small (the text, volume and pills take most of the height). Tell me if it is unusable.
- The release build is signed with the local debug key. A real key comes later and then needs one reinstall.
- Screenshots of the new Now Playing layout were not produced; only measured on the JVM.
- Nyq has only been run on the test devices of the maintainer.

## Report a problem
Send: device model, Android version, what you did, what you expected, what happened. For audio or USB problems also send Settings > About > Diagnostics (copy the text). Mention the version shown in About: 1.0.0-beta.1 (17).
