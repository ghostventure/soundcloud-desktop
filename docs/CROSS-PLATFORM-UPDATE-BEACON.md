# Cross-platform update beacon: macOS 1.1.0

Updated December 30, 2026

This note gives the Windows SoundHub workspace a pointer to the latest macOS update work. It records the Mac changes for cross-platform review; it does not change Windows updater behavior.

## macOS source baseline

- Version: **1.1.0 (build 1)**. This is a source baseline and has not been released.
- SoundHub checks GitHub for a newer stable Mac release at startup, at most once every 24 hours.
- A newer release produces an **Accept / Decline** popup. Declining suppresses that release. Accepting opens the official Firebase installer download; the manager verifies the GitHub release and asks before installation.
- The Mac app update check and user guide are in the [macOS source commit](https://github.com/ghostventure/SoundHub/commit/a1048729df2018345ab163258cae4af3789de3ca).

## Windows context

The Windows app already checks GitHub releases at startup, downloads and verifies its update manager, and asks before setup opens. Its manual update check remains available in Settings. No Windows code or release version was changed as part of the macOS 1.1.0 work.

Use this note when comparing update prompts, release checks, verification steps, and user choice across the two apps. Keep platform-specific install behavior intact unless a separate Windows change is requested.

## Windows 1.1.0 Build 1 port

The Windows source now follows the same automatic-check cadence and per-release dismissal behavior. It checks at most once every 24 hours, shows Accept / Decline before downloading, and remembers a declined release tag. Accept starts the Windows-specific verified installer flow. The app checks the GitHub release author, draft/prerelease flags, semantic version, asset size, and SHA-256; setup remains visible and requires its own consent. The Windows package is version 1.1.0, build 1; this local port does not create or publish a GitHub release.

## Windows starting baseline

The Windows 1.1.0 Build 1 source is the starting baseline for subsequent development. Git tag [`baseline/soundhub-1.1.0-build-1`](https://github.com/ghostventure/soundcloud-desktop/tree/baseline/soundhub-1.1.0-build-1) identifies that source snapshot. Its player uses the authenticated AAC HLS path and its navigation and player glyphs have been checked in the installed app. The tag is a source reference, not a published Windows release; the latest published Windows release remains 1.0.3.
