# Cross-platform update beacon: macOS 1.1.0

Updated December 30, 2026

This note gives the Windows SoundHub workspace a pointer to the current macOS release and the Windows starting baseline.

## macOS release status

- Current stable release: **1.1.0 (Build 1)**, published in the [Mac GitHub release](https://github.com/ghostventure/SoundHub/releases/tag/v1.1.0).
- SoundHub checks GitHub for a newer stable Mac release at startup, at most once every 24 hours.
- A newer release produces an **Accept / Decline** popup. Declining suppresses that release. Accepting opens the official Firebase installer download; the manager verifies the GitHub release and asks before installation.
- The release DMG and SHA-256 sidecar are attached to the stable `v1.1.0` release. The Mac update check and user guide originated in [macOS source commit `a104872`](https://github.com/ghostventure/SoundHub/commit/a1048729df2018345ab163258cae4af3789de3ca).

## Windows context

The current stable Windows GitHub release is **1.1.0 (Build 1)**. The public website serves its versioned Windows 1.1.0 Firebase manager. GitHub also hosts the full installer selected by the in-app updater, the separate web bootstrapper, and the app payload. SoundHub 1.1.0 checks for newer stable GitHub releases at startup and has a manual update check in Settings.

## Windows updater behavior

The Windows source follows the same automatic-check cadence and per-release dismissal behavior as macOS. It checks at most once every 24 hours, shows Accept / Decline before downloading, and remembers a declined release tag. Accept starts the Windows-specific verified installer flow. The app checks the GitHub release author, draft/prerelease flags, semantic version, asset size, and SHA-256; setup remains visible and requires its own consent.

## Windows 1.1.0 Build 1 starting baseline

Git tag [`baseline/soundhub-1.1.0-build-1`](https://github.com/ghostventure/soundcloud-desktop/tree/baseline/soundhub-1.1.0-build-1) identifies the source baseline. Stable [GitHub release v1.1.0](https://github.com/ghostventure/soundcloud-desktop/releases/tag/v1.1.0) publishes the full updater installer, separately named bootstrapper, and app payload. The player uses authenticated AAC HLS, and the navigation and player glyphs were checked in the installed app. Keep the platform-specific installation and release flows distinct.
