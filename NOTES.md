# SoundHub 1.1.0 Build 1 notes

## Playback investigation

The former player used SoundCloud's legacy `/stream` endpoint. SoundCloud now returns preview snippets from that route. The app was moved to the authenticated `/tracks/{track_urn}/streams` endpoint and AAC HLS.

Two Windows-specific gaps remained: the returned `api.soundcloud.com` playlist host was missing from the allowlist, and the HLS playlist request did not carry OAuth. The player now accepts the official host and Electron's main process adds the saved OAuth header only for the exact active playlist URL. The token is not exposed to the renderer.

The packaged app reported a 2:51 duration and advanced to 0:40 during the runtime check, past the former 0:29 stop. Preview-only and blocked tracks remain subject to SoundCloud's access rules.

## UI glyphs

The Windows-specific Segoe MDL2 navigation glyphs and standard playback symbols now use their intended Segoe symbol fonts. The Unicode text encoding in the player files was restored so glyphs are not emitted as mojibake.

## Release metadata and publication

The source remains at 1.1.0 Build 1. The Windows 1.1.0 release has not been published as a GitHub release; these notes describe the local source and runtime verification.
