# Cross-platform update beacon: macOS 1.1.0

Updated December 30, 2026

This note gives the Windows SoundHub workspace a pointer to the current macOS release and the Windows starting baseline.

## macOS release status

- Current stable release: **1.1.0 (Build 1)**, published in the [Mac GitHub release](https://github.com/ghostventure/SoundHub/releases/tag/v1.1.0).
- SoundHub checks GitHub for a newer stable Mac release at startup, at most once every 24 hours.
- A newer release produces an **Accept / Decline** popup. Declining suppresses that release. Accepting opens the official Firebase installer download; the manager verifies the GitHub release and asks before installation.
- The release DMG and SHA-256 sidecar are attached to the stable `v1.1.0` release. The Mac update check and user guide originated in [macOS source commit `a104872`](https://github.com/ghostventure/SoundHub/commit/a1048729df2018345ab163258cae4af3789de3ca).

## Windows context

The latest published Windows app release remains **1.0.3**. That installed release checks GitHub at startup and has a manual update check in Settings. The Windows source has since advanced to 1.1.0 (Build 1), but that source tag does not publish a Windows installer or release.

## Windows 1.1.0 Build 1 starting baseline

The Windows source now follows the same automatic-check cadence and per-release dismissal behavior. It checks at most once every 24 hours, shows Accept / Decline before downloading, and remembers a declined release tag. Accept starts the Windows-specific verified installer flow. The app checks the GitHub release author, draft/prerelease flags, semantic version, asset size, and SHA-256; setup remains visible and requires its own consent.

Git tags [`baseline/soundhub-1.1.0-build-1`](https://github.com/ghostventure/soundcloud-desktop/tree/baseline/soundhub-1.1.0-build-1) and `v1.1.0` identify Windows source snapshots. They are not Windows GitHub Releases, and `/releases/latest` for `soundcloud-desktop` remains v1.0.3. Keep platform-specific installation and release flows distinct.
