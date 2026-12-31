# Windows release process

This is the repeatable release path for SoundHub for Windows. The website manager, the app payload, and the full installer serve different purposes and are published to different places.

## 1. Set and inspect the version

Update `package.json` `version` and `build.buildVersion`, then review the release notes and platform requirements. Keep the release tag in the form `vX.Y.Z` and make sure the packaged app reports the expected version and build.

## 2. Install dependencies and build both installer formats

From the Windows app repository, use the lockfile and build the full installer and web manager:

```sh
npm ci
npm run dist:installer
npm run dist:web
```

The full installer is `dist/SoundHub Installation Manager-Setup-X.Y.Z.exe`. The web manager and app payload are in `dist/nsis-web/` as `SoundHub Installation Manager-Setup-X.Y.Z.exe` and `soundhub-X.Y.Z-x64.nsis.7z`.

## 3. Publish the stable GitHub release

Push the source commit and create a stable release tagged `vX.Y.Z`. Attach these assets:

- `soundhub-X.Y.Z-x64.nsis.7z` — app package fetched by the web manager.
- `SoundHub Installation Manager-Setup-X.Y.Z.exe` from `dist/` — full installer downloaded and SHA-256 verified by the in-app updater.
- `SoundHub.Web.Installation.Manager-Setup-X.Y.Z.exe` — optional archived web-manager copy; the updater deliberately ignores this name.
- `SHA256SUMS-X.Y.Z.txt` — checksums for the published installer and app package.

Use the exact files produced by the release build. The updater requires one matching full installer asset, a stable release by the expected repository owner, and GitHub SHA-256 metadata. The full installer must be at least 1 MB. Verify the release is the latest stable release and inspect the attached names, sizes, and GitHub digests.

## 4. Publish the Firebase website manager

Copy the `dist/nsis-web/` web manager to the marketing site as `downloads/SoundHub-Installation-Manager-Windows-X.Y.Z.exe`. Create a neighboring `.sha256` file containing the manager's SHA-256 and filename. Update the homepage, Windows guide, FAQ, and deployment notes to name the current app and manager versions. Keep the app payload in GitHub; Firebase hosts only the small manager and checksum.

Deploy Hosting to the pinned `soundhub-by-black-lion-studios` site. Keep the prior versioned download available for old links.

## 5. Verify the live path

Confirm all of the following after publishing:

- GitHub `/releases/latest` resolves to `vX.Y.Z` and the release is stable.
- Exactly one full `SoundHub Installation Manager-Setup-X.Y.Z.exe` asset meets the updater's name and size checks, and GitHub returns its SHA-256 digest.
- The app payload exists at the URL embedded in the web manager.
- The Firebase manager URL returns the built manager, and its downloaded SHA-256 matches the sidecar.
- The live homepage and FAQ show the current Windows app version and point to the versioned Firebase manager.
- The full installer opens to the visible consent/setup flow; the in-app updater can verify and hand it off.

Do not treat a source tag alone as a published release. The GitHub release and the Firebase manager route must both be checked independently.
