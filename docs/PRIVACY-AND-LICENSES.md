# Privacy, product identity, and third-party software

## Publisher and SoundCloud relationship

Black Lion Studios created and publishes SoundHub and supports SoundCloud. SoundHub is currently an independent product and is not affiliated with or endorsed by SoundCloud. This relationship status may change. SoundCloud owns and operates its platform, API, and marks. This app does not imply SoundCloud endorsement.

## Public website and policy pages

The public SoundHub website is <https://soundhub-by-black-lion-studios.web.app/>. Its [Legal Center](https://soundhub-by-black-lion-studios.web.app/legal.html) links to the website privacy notice, website terms, copyright/takedown information, API attribution, security, accessibility, and other topics. Those pages describe both current website behavior and relevant desktop-app data handling where stated. The pages themselves disclose that publisher identity, jurisdiction, legal/privacy contacts, age audience, provider retention details, and counsel review remain to be completed. The web EULA is a proposal and is not currently the license bundled with the installer. This installed-app notice and the installer’s consent screen remain the product’s local privacy/third-party disclosures; do not treat the draft site pages as final contract terms.

## Data and service use

- The app stores its workspace and recovery history in `%APPDATA%\Soundcloud Desktop`. The workspace, recovery copies, SoundCloud account vault, sync checkpoints, and upload receipts are encrypted for the current Windows account with Electron `safeStorage` backed by Windows DPAPI. On upgrade, valid older plaintext workspace, recovery, and upload-receipt files are converted in place; files that cannot be safely validated are preserved and the Settings health check reports encryption needs attention. The app does not send workspace files to Black Lion Studios.
- The app stores the user's SoundCloud app credentials and OAuth tokens in the same DPAPI-protected account vault. This is not Windows Credential Manager. The app does not import browser cookies or passwords. Some interface preferences and history remain in Chromium local storage in the same Windows profile; these are not separately encrypted by SoundHub. Artwork copies are also local files and are not separately encrypted. Audio remains in its original folders. SoundCloud authorization/API access begins only when the user starts a related action; SoundCloud's [Terms of Use](https://soundcloud.com/terms-of-use) and [API Terms](https://developers.soundcloud.com/docs/api/terms-of-use) apply.
- Workspace backup export is user initiated. The exported JSON is readable and is not encrypted by SoundHub; it includes workspace metadata and local paths but excludes credentials and audio bytes. Before export, the app explains what the file contains and asks the user to choose a location. Its SHA-256 checksum detects changes or corruption but does not prove who created the file.
- **Export support bundle** is optional and user initiated. It includes app/system versions, health results, and sanitized event categories. It excludes workspace contents, credentials, account identifiers, local paths, and raw error messages. Review the JSON before sharing.
- Firebase hosts the small Windows manager linked from the public website. SoundHub checks the fixed GitHub Releases API at startup, at most once every 24 hours. When a newer stable update is available, the app offers Accept or Decline before downloading; declining dismisses that release tag. After acceptance, SoundHub downloads the matching Windows manager from GitHub and verifies its size and SHA-256 before opening setup. The manager then fetches the separate app payload from its configured fixed GitHub release URL over HTTPS. The full installer used by in-app updates is independently verified against GitHub SHA-256 metadata before setup opens. If the manager has an Authenticode signature, it must be valid and identify Black Lion Studios. A matching release digest is an integrity check against GitHub release metadata, not an independent publisher signature.
- App alerts use Windows notifications. Their wording is general and excludes track names and account details. SoundCloud data is shown only for API capabilities present in this release. Unsupported API capabilities, including Team messages and remote processing status, cannot be enabled by this app; future additions require an official supported API capability and a later published app release.
- The installer stores the user's versioned consent record locally in HKCU. It is not sent to SoundCloud, GitHub, or Black Lion Studios.
- The installed SoundHub app includes this notice in its resources. Open **Settings → Privacy & third-party notices** to view it in the default text viewer; it is also present in the source documentation.
- **Code signing:** Windows release builds do not require an Authenticode certificate. Releases may be unsigned; when signing is used, the updater accepts only a valid Black Lion Studios signature. A certificate and its private key are never included in source or package files.

## Included third-party runtime and license information

The Windows x64 package bundles Electron 44.3.0, Chromium 152.0.7977.78, and Node.js 24.21.0. Electron's runtime is part of the application; no separate Electron, Chromium, Node.js, .NET, WebView2, or Visual C++ installer is launched. Windows provides built-in services such as DPAPI, networking, notifications, and file dialogs. Other project development tools are not included as app runtime dependencies.

The packaged runtime and bundled third-party components remain subject to their respective licenses and notices. Electron's [license](https://github.com/electron/electron/blob/v44.3.0/LICENSE) and upstream [third-party notices](https://github.com/electron/electron/tree/v44.3.0) are maintained by Electron. The installed app's `resources\LICENSES.chromium.html` contains Chromium component notices. The Node.js project publishes its [license and notices](https://github.com/nodejs/node/tree/v24.21.0). Review the notices shipped with each runtime release for the exact versions and terms.

SoundHub bundles hls.js 1.7.5 under its BSD 2-Clause license to play SoundCloud AAC HLS streams in the Windows audio player. The license text is included at `ui/vendor/HLS-LICENSE.txt` in the source and `resources/app.asar/ui/vendor/HLS-LICENSE.txt` in the installed application.

The setup does not add user-selected third-party OS packages. It installs the app per user and preserves workspace and credential files when the app is uninstalled.

## Links

- [SoundCloud Terms of Use](https://soundcloud.com/terms-of-use)
- [SoundCloud API Terms of Use](https://developers.soundcloud.com/docs/api/terms-of-use)
- [Electron 44.3.0 license](https://github.com/electron/electron/blob/v44.3.0/LICENSE)
- [Electron third-party notices](https://github.com/electron/electron/tree/v44.3.0)
- [Node.js license and notices](https://github.com/nodejs/node/tree/v24.21.0)
