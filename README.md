# Nyq Releases

![Android 7.0+ arm64](https://img.shields.io/badge/Android-7.0%2B%20(arm64)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Offline-Only](https://img.shields.io/badge/network-Offline--Only-555555?style=flat-square)
[![Latest Beta](https://img.shields.io/badge/beta-v1.0.0--beta.1-orange?style=flat-square)](https://github.com/aannaanndag/nyq-releases/releases/tag/v1.0.0-beta.1)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

Official binary releases and beta builds for **Nyq** (`com.nyq.player`), an offline-only Android local music player featuring an exclusive USB DAC audio engine, bit-perfect PCM, native DSD over DoP, and real-time PCM-to-DSD64 upsampling.

![Nyq phone UI mockup](assets/nyq-phone-mockup.png)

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

## Feedback & Bug Reports

Please check [BETA.md](BETA.md) for what to test and known issues, and submit problems using [Issues](https://github.com/aannaanndag/nyq-releases/issues/new/choose). For audio, USB DAC, or crash issues, include the copied text from **Settings → About → Diagnostics**.

## Docs & Notices

- [BETA.md](BETA.md) — Beta test guide and known issues
- [CHANGELOG.md](CHANGELOG.md) — Full changelog
- [NOTICE](NOTICE) — Third-party open-source attributions & LGPL-2.1 `libusb` notice
- [LICENSE](LICENSE) — MIT License
