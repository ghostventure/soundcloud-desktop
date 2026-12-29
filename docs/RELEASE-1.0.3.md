# SoundHub 1.0.3

## Latest update

The Windows Installation Manager is now a small NSIS Web bootstrapper. It does not bundle the SoundHub app. After the user reviews and accepts the visible consent page, setup fetches `soundhub-1.0.3-x64.nsis.7z` from the fixed GitHub release, verifies the package hash embedded in the manager, and installs SoundHub. Users download the manager from Firebase and do not have to visit GitHub or select the app package themselves.

The installed Windows app checks the fixed GitHub Releases repository automatically at startup. When an update is available, it downloads and verifies the small manager in the background, then asks before setup opens. The setup consent record is version `1.0.2` and remains local to the current Windows user.

## Distribution layout

- Firebase: small Windows bootstrapper manager.
- GitHub Release `v1.0.3`: Windows manager executable and SoundHub `nsis.7z` app payload.
- The Windows manager is unsigned and may trigger an unknown-publisher warning.
- The payload SHA-512 is embedded into the bootstrapper by electron-builder and checked before extraction. The app updater also verifies GitHub release SHA-256 metadata before opening the manager.
- The manager does not scan for malware, remove software, or install without visible consent.

The public website downloads only the small manager from Firebase: [Windows manager](https://soundhub-by-black-lion-studios.web.app/downloads/SoundHub-Installation-Manager-Windows-1.0.3.exe). Its app payload remains on the [GitHub v1.0.3 release](https://github.com/ghostventure/soundcloud-desktop/releases/tag/v1.0.3). The Mac manager is also hosted on Firebase; its separate universal app DMG remains on the [SoundHub v1.0.3 release](https://github.com/ghostventure/SoundHub/releases/tag/v1.0.3).
