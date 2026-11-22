# Sky1218 Labs

Personal open-source projects by [@911218sky](https://github.com/911218sky) — small, carefully built software, maintained for the long run.

## Projects

| Project | What it is | Stack |
| --- | --- | --- |
| [Pulse Tauri](https://github.com/sky1218-labs/pulse-tauri) | Local music player for Android — library, playlists, playback-position memory, sleep timer. UI and logic matched to the original Pulse source code | Tauri 2 · React · TypeScript · Rust · Media3 / ExoPlayer |

[![Latest release](https://img.shields.io/github/v/release/sky1218-labs/pulse-tauri)](https://github.com/sky1218-labs/pulse-tauri/releases) [![License](https://img.shields.io/github/license/sky1218-labs/pulse-tauri)](https://github.com/sky1218-labs/pulse-tauri/blob/main/LICENSE)

## How we build

- **Compatibility first** — updates preserve user data (library, playlists, listening positions); breaking changes are announced before release, never silent
- **Pinned, current toolchain** — latest LTS / stable versions, locked exactly; no floating ranges
- **Verified releases** — every release is built in CI, signed with the project key, and inspected package-by-package before it is announced

## Download

Pulse Tauri for Android: [latest release](https://github.com/sky1218-labs/pulse-tauri/releases/latest) — most phones install `pulse-android-arm64-v8a.apk`.
