# SoundHub 1.1.0 Build 1 starting baseline

This is the Windows source baseline from which follow-up SoundHub work starts. It is identified by Git tag [`baseline/soundhub-1.1.0-build-1`](https://github.com/ghostventure/soundcloud-desktop/tree/baseline/soundhub-1.1.0-build-1). Keep package version **1.1.0** and build **1** as recorded in `package.json` unless a later release task explicitly changes them. The stable [GitHub v1.1.0 release](https://github.com/ghostventure/soundcloud-desktop/releases/tag/v1.1.0) publishes the full updater installer, a separately named web bootstrapper, and the matching payload. Firebase deployment is a separate release step from publishing these GitHub assets.

## Playback investigation

The former player used SoundCloud's legacy `/stream` endpoint. SoundCloud now returns preview snippets from that route. The app was moved to the authenticated `/tracks/{track_urn}/streams` endpoint and AAC HLS.

Two Windows-specific gaps remained: the returned `api.soundcloud.com` playlist host was missing from the allowlist, and the HLS playlist request did not carry OAuth. The player now accepts the official host and Electron's main process adds the saved OAuth header only for the exact active playlist URL. The token is not exposed to the renderer.

The packaged app reported a 2:51 duration and advanced to 0:40 during the runtime check, past the former 0:29 stop. This confirms playback passed the prior cutoff during the check; preview-only and blocked tracks remain subject to SoundCloud's access rules.

## UI glyphs

The Windows-specific Segoe MDL2 navigation glyphs and standard playback symbols now use their intended Segoe symbol fonts. The Unicode text encoding in the player files was restored so glyphs are not emitted as mojibake. After installation, the app opened from `C:\Program Files\SC-DS\SoundHub\SoundHub.exe` and the navigation, settings, and player controls displayed correctly.

## Release metadata and publication

The starting source remains at 1.1.0 Build 1. The public GitHub release contains `SoundHub.Installation.Manager-Setup-1.1.0.exe`, `SoundHub.Web.Installation.Manager-Setup-1.1.0.exe`, `soundhub-1.1.0-x64.nsis.7z`, and `SHA256SUMS-1.1.0.txt`. The in-app update flow selects the full installer; the small bootstrapper has a different asset name so it cannot be selected in its place.
