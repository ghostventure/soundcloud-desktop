# Windows release process

This guide covers the SoundHub Windows GitHub release and its installer assets. Publishing the small website manager to Firebase is a separate step. If a release request is GitHub-only, complete sections 1–5 and skip section 6.

## 1. Check version and source

Start from a reviewed source commit. Confirm `package.json.version` and `build.buildVersion`; the release tag is `v<package.json.version>`. The updater compares the three-part app version, so changing only `buildVersion` will not make an update available to existing installs. Keep the build number unchanged unless the release task explicitly changes it.

Before building a new NSIS Web manager, set `build.nsisWeb.appPackageUrl` to the exact tag and matching app payload, for example `https://github.com/ghostventure/soundcloud-desktop/releases/download/v1.1.0/soundhub-1.1.0-x64.nsis.7z`.

## 2. Build and stage both installer formats

From the Windows app repository, install the locked dependencies, regenerate the installer catalog, and build into separate output directories:

```powershell
npm ci
npm run catalog:build
npx electron-builder --win nsis --x64 --config.directories.output=dist-release-full
npx electron-builder --win nsis-web --x64 --config.directories.output=dist-release-web
```

The full NSIS installer is under `dist-release-full/`. The NSIS Web bootstrapper, its `.nsis.7z` app payload, and `latest.yml` are under `dist-release-web/nsis-web/`. NSIS Web is a Windows installer bootstrapper, not a browser web app.

Stage assets with the final GitHub names:

- `SoundHub.Installation.Manager-Setup-<version>.exe` — full installer selected by the in-app updater. GitHub may normalize spaces in the builder's original filename to periods.
- `SoundHub.Web.Installation.Manager-Setup-<version>.exe` — small bootstrapper. Keep `Web` in the name so it does not match the updater's full-installer pattern.
- `soundhub-<version>-x64.nsis.7z` — app payload fetched by the bootstrapper.
- `SHA256SUMS-<version>.txt` — SHA-256 hashes for the three staged downloads.

The full installer must be at least 1 MiB and no larger than 250 MiB. The updater requires exactly one matching full installer in the release. For 1.1.0, the web bootstrapper was 697,550 bytes, below the updater's size floor; it cannot serve as the updater's `.exe` asset.

The current app updater reads GitHub's `/releases/latest` response and the asset `digest` field. It does not read electron-builder's `latest.yml`; that file is not a substitute for GitHub's SHA-256 metadata.

## 3. Tag the source and create a draft

Commit and push the source first. Create and push an annotated tag on that exact commit:

```powershell
$releaseVersion = '1.1.1'
git tag -a "v$releaseVersion" -m "SoundHub Windows $releaseVersion release"
git push origin "refs/tags/v$releaseVersion"
```

Use the approved package version in place of the example. Do not retarget a release tag to another commit.

Create a GitHub draft release for the pushed tag, titled `SoundHub <version> Build <build>`. Attach the staged full installer, separately named bootstrapper, `.nsis.7z` payload, and checksum manifest. Align the release notes, tag, package version, filenames, and bootstrapper payload URL.

Use the GitHub release API or an authenticated GitHub release client. Keep credentials in the configured credential helper; do not put tokens in the repository, command arguments, release notes, or logs. With the REST API, create the draft using `POST /repos/ghostventure/soundcloud-desktop/releases` with `draft=true` and `prerelease=false`; upload assets through the returned `upload_url`.

## 4. Verify the draft against the updater

Before publishing, inspect the GitHub API release and assets. Confirm all of these:

1. The tag is `v<package.json.version>`, the release author is `ghostventure`, and `draft=true`, `prerelease=false`.
2. The release URL is `https://github.com/ghostventure/soundcloud-desktop/releases/tag/v<version>`.
3. Every intended asset reports `state=uploaded`; exactly one `.exe` matches `SoundHub Installation Manager-Setup-<version>.exe` (space or dot separators).
4. The matching full installer is within the 1 MiB–250 MiB limit and has a GitHub `digest` in `sha256:<64 hex digits>` form.
5. The download URL points to this repository's `releases/download/v<version>/<asset-name>` path.
6. Each GitHub asset digest matches the local asset's SHA-256. The full installer, bootstrapper, and payload also match their lines in `SHA256SUMS-<version>.txt`.
7. The NSIS Web bootstrapper points to the matching payload URL for this release.

## 5. Publish and verify the public release

After the draft passes every check, publish it with `PATCH /repos/ghostventure/soundcloud-desktop/releases/<release-id>` setting `draft=false` and `prerelease=false`.

Query `/releases/latest` without authentication. It must return the new tag, `ghostventure` as author, a stable release, and the canonical release URL. Download the full installer, bootstrapper, payload, and checksum manifest with `curl.exe`; compare each downloaded file's SHA-256 against GitHub's `digest`. Verify the installer remains the only asset matched by the app updater.

The Windows installers are unsigned. Say so in the release notes because Windows may show an unknown-publisher warning. A SHA-256 match confirms the bytes match GitHub's digest; it is not a publisher signature.

Update `NOTES.md`, the versioned release notes, `README.md`, and the installer docs with the final URL and asset names. Push the documentation commit to `main`. If `main` moves, fetch and inspect the remote commits, integrate them, and push without force.

## 6. Optional Firebase website manager

Only when website publication is separately requested, copy the NSIS Web bootstrapper to the marketing site as `downloads/SoundHub-Installation-Manager-Windows-<version>.exe`. Create a neighboring `.sha256` sidecar containing its SHA-256 and filename. Update the homepage, Windows guide, FAQ, and deployment notes. Keep the app payload in GitHub; Firebase hosts only the small bootstrapper and its checksum.

Deploy Hosting to the pinned `soundhub-by-black-lion-studios` site and preserve prior versioned downloads. Then verify the public manager download and hash, plus the updated page links. Do not treat this as part of the GitHub release.

For v1.1.0, the full installer was published as `SoundHub.Installation.Manager-Setup-1.1.0.exe`, the bootstrapper as `SoundHub.Web.Installation.Manager-Setup-1.1.0.exe`, and the payload as `soundhub-1.1.0-x64.nsis.7z`. See the stable [GitHub v1.1.0 release](https://github.com/ghostventure/soundcloud-desktop/releases/tag/v1.1.0).
