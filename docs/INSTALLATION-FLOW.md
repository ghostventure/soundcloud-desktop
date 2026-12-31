# SoundHub installation flow

The website gives users one small manager to download. The manager retrieves the SoundHub app from the official GitHub release and handles the rest of setup. Users do not need to visit GitHub, select an app package, or install a separate runtime.

## First install from the website

1. The user chooses Windows or Mac on the Firebase website and downloads that platform's Installation Manager. Firebase hosts the small manager and its checksum, not the full app.
2. The user opens the manager and reviews the installation consent and prompts.
3. The manager connects to the official GitHub release for its platform and downloads the app package. The Mac manager checks the latest stable release and verifies the DMG's GitHub SHA-256 and size. The Windows web manager is built for the matching release and fetches its configured `.nsis.7z` app package over HTTPS.
4. The manager hands off to the platform setup flow and completes installation after the user accepts the prompts. On Mac, the manager verifies and mounts the DMG, copies `SoundHub.app` into Applications using the macOS authorization dialog, then opens SoundHub. On Windows, the visible NSIS setup installs SoundHub and applies its setup consent and install choices.

## Updates from the installed app

- **Mac:** SoundHub checks GitHub for a newer stable release at startup, at most once every 24 hours. Accept opens the Firebase Mac manager, which fetches and verifies the latest stable DMG and runs the same install flow. Decline dismisses that release.
- **Windows:** SoundHub checks the latest stable GitHub release at startup, at most once every 24 hours. Accept downloads the full Windows installer asset from GitHub, verifies release metadata and SHA-256, then opens setup. Decline dismisses that release. Settings also offers a manual check.

## Release hosting

- Firebase: small, versioned Windows and Mac managers plus SHA-256 sidecars.
- GitHub Releases: Mac DMGs, Windows app payloads, and full Windows installers used by the in-app updater.

A release is ready for users only after the GitHub assets and the matching Firebase manager route are both published and verified. See the [Windows release process](WINDOWS-RELEASE-PROCESS.md) and [macOS release process](https://github.com/ghostventure/SoundHub/blob/codex/native-swift-macos-preview/docs/MACOS-RELEASE-PROCESS.md) for the publishing steps.
