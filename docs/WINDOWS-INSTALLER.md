# SoundHub Installation Manager

## What it installs

See the cross-platform [installation flow](INSTALLATION-FLOW.md) for the complete website-manager-to-app setup path and the distinction between website installs and in-app updates.

`SoundHub Installation Manager` is the setup program for **SoundHub**. Black Lion Studios created and publishes SoundHub and supports SoundCloud. SoundHub is currently an independent product and is not affiliated with or endorsed by SoundCloud; this relationship status may change. It installs the desktop app automatically; the component catalog is informational, and there is no feature-by-feature selection or extra install step.

The Windows download on the Firebase website is a small NSIS Web manager. It does not contain the SoundHub app. The user runs the manager, reviews and accepts its setup consent page, and setup automatically downloads the matching `nsis.7z` app package from the official GitHub release. The manager is configured for the matching app package URL; setup downloads and extracts that package over HTTPS. Internet access is required for the initial install; users do not need to visit GitHub or select a package.

From the project folder, create the local full installer and matching app payload:

- `npm run dist:installer` builds the full installer at `dist/SoundHub Installation Manager-Setup-1.1.0.exe`.
- `npm run dist` builds the same full Windows installer.
- `npm run dist:web` builds a small web manager and its separate `dist/soundhub-1.1.0-x64.nsis.7z` payload. The manager points to the v1.1.0 app payload on GitHub, so publish the payload before distributing the manager.

The current Firebase website download is the versioned 1.1.0 manager at <https://soundhub-by-black-lion-studios.web.app/downloads/SoundHub-Installation-Manager-Windows-1.1.0.exe>. Stable [GitHub release v1.1.0](https://github.com/ghostventure/soundcloud-desktop/releases/tag/v1.1.0) contains the full installer selected by the in-app updater plus a separate web bootstrapper and its app payload. The 1.1.0 Build 1 app checks GitHub at startup, at most once every 24 hours, and offers Accept / Decline before downloading a newer stable release. Accept downloads and verifies the full matching Windows installer using GitHub SHA-256 metadata. The full installer is a separate release asset from the small Firebase web manager. Decline dismisses that release tag. Setup requires consent version `1.0.2`; previous consent records are presented with the updated notices. The consent page presents the current publisher, privacy, safe-install, copyright, tampering, and update summary; links to SoundCloud terms and the [SoundHub Legal center](https://soundhub-by-black-lion-studios.web.app/legal.html). The full [privacy and third-party notice](PRIVACY-AND-LICENSES.md) is available from Settings after installation. The age statement is a user self-attestation, not verified parental consent. The manager does not scan the computer or remove software.

For the repeatable GitHub publication steps, asset naming rules, updater checks, and live checksum verification, see the [Windows release process](WINDOWS-RELEASE-PROCESS.md). Its optional Firebase stage is separate from a GitHub-only release.

The desktop app's Windows identity (`appId`), consent registry key, and `%APPDATA%\Soundcloud Desktop` data folder are retained for upgrades. This keeps prior workspaces, encrypted connection data, and consent available; these are internal compatibility identifiers, while the installer and app display the unified SoundHub name.

The assisted setup supports per-user installs and can upgrade an existing per-machine installation when launched with the needed Windows elevation. It allows the install folder to be changed and creates Start menu and desktop shortcuts. Uninstall removes app files and shortcuts while preserving the user's workspace and encrypted credentials.

## System check and external actions

Setup checks for x64 Windows before changing program files and requires Windows 10 or 11. On an older Windows version, setup explains the requirement and displays **Open Windows Update**. It pauses installation until a supported system is available; after Windows has been updated and restarted if necessary, run setup again. A 32-bit PC receives a clear compatibility message and cannot continue because this app is built only for 64-bit Windows.

Electron bundles Chromium and Node.js. Windows already provides DPAPI credential protection, networking, notifications, and file dialogs. This app has no production npm dependencies or native Node modules and does not need separate .NET Framework, WebView2, Visual C++ Redistributable, Java, or Microsoft Store packages. Setup detects no other external runtime dependency, so it offers no buttons for those packages.

Internet access and a default browser are used by SoundCloud sign-in and API features. The first manager install requires internet access to fetch the app package from GitHub; automatic update checks and verified manager downloads also need internet access. These flows do not open a browser. Internet access is not required to open SoundHub after it is installed.

## Component catalog

The read-only setup page groups entries from [`installer/components.json`](../installer/components.json):

- **SoundCloud features included:** capabilities backed by documented public API resources. They are already part of the installed app.
- **Not available through SoundCloud's public API:** Team announcements/private messages and remote track processing status. They are shown with the API limitation and have no install action.
- **App and Windows requirements:** bundled Electron runtime, built-in Windows services, and the Windows version required by this x64 build.
- **Future official releases:** an extensible category for future SoundCloud capabilities, added only when they have an official source and then delivered through a published SoundHub release. The manager does not scrape SoundCloud or install feature modules from SoundCloud.

The catalog generator validates unique entry IDs, known categories, and rejects install actions on unsupported SoundCloud entries. Future entries require an official SoundCloud developer source or the official SoundCloud GitHub organization. Catalog updates ship with SoundHub releases; updates come directly from the fixed GitHub repository. Before setup opens, the updater validates the release SHA-256. If a Windows Authenticode signature is present, it must be valid and identify Black Lion Studios. Checks are repeated at handoff.

## User data and publisher prompt

The workspace, recovery history, account vault, sync checkpoints, and upload receipts stay under the current Windows user's app-data folder, separate from program files, and are encrypted with Windows DPAPI through Electron `safeStorage`. The uninstaller does not remove these files. Valid legacy workspace and upload-receipt data migrates in place; unverifiable files are preserved and reported as needing attention. Workspace backups are readable JSON and receive a warning before export. Back up workspace metadata before moving it to another PC; credentials are not included in workspace backups.

Code signing is optional for Windows release builds. Unsigned installers may show a Windows unknown-publisher warning when opened directly. If you sign a release, keep the certificate and private key in a secure signing environment; do not include them in this repository or installer.

## Build requirements

Creating a full local installer requires `npm ci`, then `npm run dist:installer`. The build machine needs network access to fetch the locked development tools and Electron if they are not cached. `npm run dist:web` creates a small web bootstrapper plus the separate `nsis.7z` app payload. The bootstrapper downloads that payload from GitHub at install time, so publish the payload before distributing the manager.
