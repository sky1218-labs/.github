<div align="center">

# Sky1218 Labs

**Small, local-first software — built carefully, maintained for the long run.**

Personal open-source projects by [@911218sky](https://github.com/911218sky) · Taiwan

[![Latest release](https://img.shields.io/github/v/release/sky1218-labs/pulse-kmp?style=flat-square&labelColor=0d1117&color=0070F3&label=release)](https://github.com/sky1218-labs/pulse-kmp/releases)
[![License](https://img.shields.io/github/license/sky1218-labs/pulse-kmp?style=flat-square&labelColor=0d1117&color=0070F3)](https://github.com/sky1218-labs/pulse-kmp/blob/main/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/sky1218-labs/pulse-kmp/ci.yml?branch=main&style=flat-square&labelColor=0d1117&label=CI)](https://github.com/sky1218-labs/pulse-kmp/actions/workflows/ci.yml)
[![Android](https://img.shields.io/badge/Android-API_24%2B-0070F3?style=flat-square&labelColor=0d1117&logo=android&logoColor=white)](https://github.com/sky1218-labs/pulse-kmp)

[Pulse](#pulse) · [Download](#download) · [How we build](#how-we-build) · [Get involved](#get-involved)

</div>

---

## About

Sky1218 Labs is a one-person open-source lab from Taiwan. The focus is Android software that respects your files and your privacy: **no account, no cloud, no tracking** — if an app plays, stores, or organises something, it does it on your device.

來自台灣的個人開源實驗室 — 小而專注，長期維護。

## Pulse

**A local-first music player for Android.** Pulse plays the music files already on your phone: grant audio access once and your library fills itself — no folder picking, no sign-in, no uploads.

[![Kotlin Multiplatform](https://img.shields.io/badge/Kotlin-Multiplatform-0070F3?style=flat-square&labelColor=0d1117&logo=kotlin&logoColor=white)](https://kotlinlang.org/docs/multiplatform.html)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-UI-0070F3?style=flat-square&labelColor=0d1117&logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Media3](https://img.shields.io/badge/Media3-ExoPlayer-0070F3?style=flat-square&labelColor=0d1117)](https://developer.android.com/media/media3)

| Library | Now Playing |
| --- | --- |
| <img src="https://raw.githubusercontent.com/sky1218-labs/pulse-kmp/main/docs/screenshots/home.png" alt="Pulse library screen with automatically scanned tracks" width="280"> | <img src="https://raw.githubusercontent.com/sky1218-labs/pulse-kmp/main/docs/screenshots/player.png" alt="Pulse Now Playing screen with artwork, progress and playback controls" width="280"> |

- **Automatic library** — MediaStore scanning for MP3 / FLAC / WAV / AAC / OGG / M4A, embedded artwork everywhere
- **Position memory** — every track resumes where you left off; built for long recordings, not just songs
- **Playlists & queue** — create, rename, reorder, sort; favourites included
- **Sleep timer & speed** — timed or end-of-track with optional fade-out; playback speed 0.5×–2.0×
- **Real background playback** — native Media3 `MediaSessionService` with notification and lock-screen controls
- **Three languages** — English / 繁體中文 / 简体中文, with a charcoal light + dark design system

### Download

Get the latest APK from **[Releases](https://github.com/sky1218-labs/pulse-kmp/releases/latest)** — `pulse-android-arm64-v8a.apk` for most modern phones, `pulse-android-armeabi-v7a.apk` for older 32-bit devices, or the universal APK. Minimum Android: **API 24 (Android 7.0)**.

> Pulse (`dev.pulse.kmp`) is a standalone app with its own signing key. If an older Pulse build is on your phone, uninstall it first, then install this one — your music files are never touched.

**[Repository](https://github.com/sky1218-labs/pulse-kmp)** · **[Changelog](https://github.com/sky1218-labs/pulse-kmp/blob/main/CHANGELOG.md)** · **[Issues](https://github.com/sky1218-labs/pulse-kmp/issues)**

## Projects

| Project | Status | What it is | Stack |
| --- | --- | --- | --- |
| [Pulse](https://github.com/sky1218-labs/pulse-kmp) | ![Active](https://img.shields.io/badge/-Active-0070F3?style=flat-square&labelColor=0d1117) | Local-first Android music player — auto-scanned library, position memory, playlists, sleep timer | Kotlin Multiplatform · Jetpack Compose · Media3 / ExoPlayer |

*Retired: Pulse Tauri, the earlier Tauri-based implementation, has been superseded by Pulse (KMP) above and is no longer maintained.*

## How we build

- **Local-first, always** — your files stay on your device; no account and no cloud are features, not omissions
- **Compatibility first** — updates preserve user data (library, playlists, listening positions); breaking changes are announced before release, never silent
- **Pinned, current toolchain** — latest LTS / stable versions, locked exactly; no floating ranges
- **Verified releases** — every release is built in CI, signed with the project key, and inspected package-by-package before it is announced

## Get involved

- **Found a bug or have an idea?** Open an [issue](https://github.com/sky1218-labs/pulse-kmp/issues) — device model, Android version, and steps to reproduce help a lot
- **Want to build it yourself?** JDK 17 + Android SDK; see [Building](https://github.com/sky1218-labs/pulse-kmp#building) in the Pulse README
- **Reading the design?** Start with [`docs/UI.md`](https://github.com/sky1218-labs/pulse-kmp/blob/main/docs/UI.md) and [`docs/DECISIONS.md`](https://github.com/sky1218-labs/pulse-kmp/blob/main/docs/DECISIONS.md)

---

<div align="center">

Maintained by [@911218sky](https://github.com/911218sky) · Taiwan · Pulse is licensed under [GPL-3.0](https://github.com/sky1218-labs/pulse-kmp/blob/main/LICENSE)

</div>
