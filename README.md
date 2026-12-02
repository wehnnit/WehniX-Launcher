<p align="center"><img src="assets/app-icon.png" width="112" alt="WehniX Launcher icon"></p>

# WehniX Launcher

![Beta](https://img.shields.io/badge/status-beta-62b5ff) ![macOS 26.4+](https://img.shields.io/badge/macOS-26.4%2B-101826) ![Proprietary](https://img.shields.io/badge/license-proprietary-6b7280)

[Website](https://wehnix-launcher.wehnit-studios.workers.dev) · [Releases](https://github.com/wehnnit/WehniX-Launcher/releases) · [Report a bug](https://github.com/wehnnit/WehniX-Launcher/issues)

A native Mac launcher for managing game libraries, Windows runtimes and game sessions. When a PlayStation or Xbox controller is connected, an optional console layout opens with the same library and the same per-game configuration; moving the mouse or trackpad returns to the desktop layout. Optional Discord Rich Presence shows launcher pages and the game you are viewing or running when the local Discord app is available.

**Public beta 1.1.0-beta.24** makes the sponsored line marketplace-only: WehniX and Freemilk house advertising is disabled on the placement and rejected by the client. If no paid Adviverse advertiser fills a request, the line stays blank. Ad delivery now sends one auction request per 60-second refresh, with at most one retry when the auction repeats the current creative; the old six-request candidate pool is gone. The beta also includes the revalidated engine setup, app-update and tamper-rejection paths. [Download for Mac](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.0-beta.24/WehniX-Launcher-1.1.0-beta.24.dmg) · [Release notes and checksum](https://github.com/wehnnit/WehniX-Launcher/releases/tag/v1.1.0-beta.24)

![WehniX Launcher library](assets/launcher-library.png)

## Controller layout

Connect a PlayStation 4, PlayStation 5 or Xbox controller over USB or Bluetooth and the launcher opens a console layout with your library. Opening a game shows the saved runtime, graphics and launch settings before you press Play, and starting still needs an explicit button press. Moving the mouse, trackpad or keyboard returns to the desktop layout, and controller input brings the console layout back. The behaviour can be turned off in Settings → Controller.

## Requirements

| | Current bundled gaming configuration |
| --- | --- |
| Mac | Apple silicon required for the combined bundled gaming configuration. Intel runtime support depends on runtime and game. |
| macOS | macOS 26.4 or later for the combined bundled gaming configuration. The launcher interface has an older OS floor, but bundled native Wine and Linux D3DMetal require 26.4. |
| Memory | 16 GB RAM recommended, with 32 GB or more recommended for demanding games. These are recommendations. A tested minimum has not been established. Current development verification uses an M4 Pro with 48 GB. |
| Storage | Approximately 2 GB for the app bundle. Plan for at least 15 GB of free space for app installation and initial runtime setup, plus each game's requirements. Keep 20 GB or more available when updating runtimes. These are storage planning recommendations. Runtime extraction, caches and retained recovery versions vary by usage. |
| Compatibility | Support varies by game, graphics backend and runtime. Compatibility and performance on every Mac or game have not been established. |

## Installation

Download the beta DMG from [Releases](https://github.com/wehnnit/WehniX-Launcher/releases), open it and drag WehniX Launcher to Applications. For an ad-hoc signed beta, macOS may require you to open System Settings → Privacy & Security and choose Open Anyway after the first launch attempt. An ad-hoc signature does not provide Apple Developer ID publisher verification or notarization. Review the release notes and checksum before approving it. Launch from Applications and follow setup. Keep additional free space available for game installs and runtime updates.

## Updates

The launcher checks published releases automatically. It verifies downloads with the pinned publisher key and installs app updates on idle quit. After setup, startup verifies the installed engines before opening the library and reuses healthy copies. The launcher can repair a damaged bundled installation while games and save operations are idle. Separately approved engine updates and pinned runtime versions are preserved. The release website shows the current beta download automatically.

[Terms](https://wehnix-launcher.wehnit-studios.workers.dev/tos.html) · [Privacy](https://wehnix-launcher.wehnit-studios.workers.dev/privacy.html)

## Support

Report beta bugs through [Issues](https://github.com/wehnnit/WehniX-Launcher/issues). Include macOS version, Mac chip, RAM, launcher version, selected runtime and steps to reproduce. Redact account identifiers, tokens and personal paths from logs. Save files and installed games should be backed up before beta testing.

## License

WehniX Launcher is proprietary software. This repository contains public release materials and approved release assets. Third-party components retain their own licenses and corresponding-source rights. See [LICENSE](LICENSE) and [THIRD-PARTY.md](THIRD-PARTY.md).
