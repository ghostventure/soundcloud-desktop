# SoundHub Installation Manager

## What it installs

`SoundHub Installation Manager` is the setup program for **SoundHub**. Black Lion Studios created and publishes SoundHub and supports SoundCloud. SoundHub is currently an independent product and is not affiliated with or endorsed by SoundCloud; this relationship status may change. It installs the desktop app automatically; the component catalog is informational, and there is no feature-by-feature selection or extra install step.

The Windows x64 setup is self-contained. It carries the app files and Electron 44.3.0 runtime inside the executable. The setup does not download program files or prerequisite packages while installing. It can be copied to an offline PC and used without Node.js, npm, a package manager, or an internet connection.

From the project folder:

- `npm run dist:installer` builds `dist/SoundHub Installation Manager-Setup-1.0.2.exe`.
- `npm run dist` builds the SoundHub Installation Manager setup.

The 1.0.2 package is the current Windows x64 release. Its installed app checks the fixed GitHub Releases repository automatically at startup. When a newer stable release is available, it downloads and verifies the matching installer in the background, then asks before setup opens. Setup requires consent version `1.0.2`; previous consent records are presented with the updated notices. The consent page presents the current publisher, privacy, safe-install, copyright, and tampering summary; links to SoundCloud terms and the [SoundHub Legal center](https://soundhub-by-black-lion-studios.web.app/legal.html). The full [privacy and third-party notice](PRIVACY-AND-LICENSES.md) is bundled with the app and available from Settings after installation. The age statement is a user self-attestation, not verified parental consent. The manager does not scan the computer or remove software.

The desktop app's Windows identity (`appId`), consent registry key, and `%APPDATA%\Soundcloud Desktop` data folder are retained for upgrades. This keeps prior workspaces, encrypted connection data, and consent available; these are internal compatibility identifiers, while the installer and app display the unified SoundHub name.

The assisted setup installs per-user without elevation, allows the install folder to be changed, and creates Start menu and desktop shortcuts. Uninstall removes app files and shortcuts while preserving the user's workspace and encrypted credentials.

## System check and external actions

Setup checks for x64 Windows before changing program files and requires Windows 10 or 11. On an older Windows version, setup explains the requirement and displays **Open Windows Update**. It pauses installation until a supported system is available; after Windows has been updated and restarted if necessary, run setup again. A 32-bit PC receives a clear compatibility message and cannot continue because this app is built only for 64-bit Windows.

Electron bundles Chromium and Node.js. Windows already provides DPAPI credential protection, networking, notifications, and file dialogs. This app has no production npm dependencies or native Node modules and does not need separate .NET Framework, WebView2, Visual C++ Redistributable, Java, or Microsoft Store packages. Setup detects no other external runtime dependency, so it offers no buttons for those packages.

Internet access and a default browser are used by SoundCloud sign-in and API features. The automatic GitHub release check and verified installer download need internet access; they do not open a browser. Internet access is not required to open SoundHub after it is installed.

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

Creating setup requires `npm ci`, then `npm run dist:installer`. The build machine needs network access to fetch the locked development tools and Electron if they are not cached. The resulting setup executable is self-contained and does not need network access to install.
