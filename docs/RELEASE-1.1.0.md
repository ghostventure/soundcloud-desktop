# SoundHub for Windows 1.1.0 Build 1

## Starting baseline

This is the starting source baseline for the next phase of SoundHub development. Use Git tag [`baseline/soundhub-1.1.0-build-1`](https://github.com/ghostventure/soundcloud-desktop/tree/baseline/soundhub-1.1.0-build-1) to identify the baseline. The package metadata remains version **1.1.0**, build **1**. The stable [GitHub v1.1.0 release](https://github.com/ghostventure/soundcloud-desktop/releases/tag/v1.1.0) publishes the Windows installers and matching app payload. Firebase was not changed; its website download remains at Windows manager 1.0.3.

The installed baseline was launched from `C:\Program Files\SC-DS\SoundHub\SoundHub.exe`; the navigation, settings, and playback controls rendered with the intended symbols.

## Windows update behavior ported from macOS 1.1.0

- Automatic GitHub release checks run at most once every 24 hours.
- A startup prompt offers Accept / Decline before downloading; declining remembers that release tag.
- Accept downloads the Windows installer. GitHub author, stable-release status, semantic version, asset size, and SHA-256 are verified before setup opens.
- Windows keeps its platform-specific visible setup and consent flow after the update offer is accepted.
- GitHub or network failures do not interrupt startup. Manual update checks remain available in Settings.

## SoundCloud full-track playback

- Replaced the legacy `/stream` playback path, which now serves preview snippets, with SoundCloud's authenticated `/tracks/{track_urn}/streams` AAC HLS URLs.
- SoundCloud returns some AAC playlist URLs on `api.soundcloud.com`. The Windows player now accepts that official host and attaches the saved OAuth header only to the exact active playlist request from Electron's main process. The credential is not passed to the renderer.
- Playback uses bundled hls.js for HLS in the Windows audio element. SoundCloud preview-only or blocked tracks remain unavailable for full playback.
- Runtime check in the packaged Windows app reported a 2:51 track duration and advanced past 0:40, beyond the former 0:29 cutoff.

## Build status

This is the Windows port of the macOS 1.1.0 Build 1 update behavior and the Windows starting baseline for follow-up work. The Windows source package is version 1.1.0, build 1. GitHub release v1.1.0 is stable and includes the full `SoundHub.Installation.Manager-Setup-1.1.0.exe` used by the in-app updater, the separately named small bootstrapper, the `soundhub-1.1.0-x64.nsis.7z` payload, and a SHA-256 manifest. Both installer assets are unsigned; the full installer is the only asset whose name matches the in-app updater's selection rule.

Create a full Windows installer with:

```powershell
npm run catalog:build
npx electron-builder --win nsis --x64
```

The generated installer is `dist/SoundHub Installation Manager-Setup-1.1.0.exe`.

For a web manager plus the separate app payload, use `npm run dist:web`. The generated web manager points to the v1.1.0 GitHub payload and must not be distributed until that payload is published.
