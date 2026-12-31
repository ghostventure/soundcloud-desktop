# SoundHub public website

- **Product releases represented:** Windows 1.0.3 (Windows 10/11 x64) and macOS 1.1.0 (Build 1; macOS 13+, Intel and Apple silicon)
- **Public site:** <https://soundhub-by-black-lion-studios.web.app/>
- **Online user guide:** <https://soundhub-by-black-lion-studios.web.app/guide.html>
- **Legal Center:** <https://soundhub-by-black-lion-studios.web.app/legal.html>

## What the website contains

- **Product homepage:** product summary, current capabilities, a local-first workflow, SoundCloud connection prerequisites, official track preview, FAQs, and Firebase manager downloads.
- **User guide:** illustrated quick start, navigation, profile setup, SoundCloud API registration and connection, catalog sync, audio library, upload review, release and promotion planning, local data, backup/recovery, updates, accessibility, and troubleshooting.
- **Legal Center:** links to privacy, website terms, proposed desktop EULA, acceptable use, data lifecycle, privacy requests, purchases/refunds, copyright/takedown, SoundCloud API attribution, third-party notices, accessibility, security, trademarks, and publisher contact.
- **Discovery assets:** `robots.txt`, `sitemap.xml`, canonical metadata, social-share metadata, and SoftwareApplication structured data.
- **Visual identity:** `soundhub-wave-mark.svg` is the original SoundHub audio-wave badge used for the site mark and favicon. `soundhub-pixel-gallery.png` is the original pixel-art hero image. The wave mark is designed for music and does not reuse SoundCloud's logo or cloud silhouette.

## Product claims and user expectations

The public site now offers the comprehensive 10-page SoundHub 1.0.1 user guide as a direct PDF download at <https://soundhub-by-black-lion-studios.web.app/SoundHub-User-Guide-1.0.1.pdf>. The source guide is `docs/USER-GUIDE.md`; the generated review-ready PDF is `output/pdf/SoundHub-User-Guide-1.0.1.pdf`. The online guide and homepage both link to the PDF.

The public page describes features documented in the current app release: local audio import/playback, release planning, campaign/contact organization, artist profile editing, user-initiated SoundCloud actions, direct uploads, catalog/activity/comments review, and manual-sync snapshots with CSV export. Counts and performance indicators are snapshots rather than real-time analytics. Release dates and reminders are local; SoundHub does not schedule SoundCloud publication. Audio remains at its source location until a user chooses an upload.

SoundHub is independent software from Black Lion Studios. It is not affiliated with, sponsored by, or endorsed by SoundCloud. SoundCloud currently requires an Artist Pro subscription to register an API application and receive credentials. Link to the [current SoundCloud registration instructions](https://developers.soundcloud.com/docs/api/register-app) and review the provider's current terms; access requirements may change.

## Distribution flow

The website download buttons point only to small manager files on Firebase; musicians do not need to visit GitHub or choose an app package.

- Windows manager: <https://soundhub-by-black-lion-studios.web.app/downloads/SoundHub-Installation-Manager-Windows-1.0.3.exe>
- macOS manager: <https://soundhub-by-black-lion-studios.web.app/downloads/SoundHub-Installation-Manager-macOS-1.0.3.zip>
- Windows 1.1.0 full update installer, bootstrapper, and app payload: [GitHub v1.1.0](https://github.com/ghostventure/soundcloud-desktop/releases/tag/v1.1.0). The website's Firebase download button still serves the 1.0.3 manager; this GitHub release did not change Firebase.
- macOS app DMG payload: [GitHub v1.1.0 (Build 1)](https://github.com/ghostventure/SoundHub/releases/tag/v1.1.0)

The website's Windows 1.0.3 NSIS Web manager fetches the separate `.nsis.7z` app payload from its fixed GitHub release and validates the embedded SHA-512 before extraction. The stable Windows 1.1.0 Build 1 app checks for a newer stable GitHub release at most once every 24 hours, offers **Accept** or **Decline** before downloading, remembers a declined release, and validates release metadata and SHA-256 before setup opens. The full v1.1.0 installer is the only asset selected by that in-app updater; the small bootstrapper uses a different asset name. The macOS manager fetches the latest stable DMG, validates its GitHub SHA-256 and asset size, offers **Install** or **Later**, and uses the macOS authorization dialog for installation. The Windows installers are unsigned and may show an unknown-publisher warning. The macOS manager and app are ad-hoc signed and not notarized by Apple.

## Legal content status

The Legal Center is a topic index, not confirmation that the operator has completed every legal obligation. The linked pages visibly flag the missing publisher legal identity, jurisdiction, mailing address, monitored legal/privacy/security contacts, age audience, provider retention details, and counsel review. The website EULA is marked as proposed and is not currently bundled in the installer. Do not remove or weaken those draft notices until the operator supplies accurate facts, counsel has reviewed the text, and applicable in-app/installer disclosures are updated.

The website does not currently offer account registration, public user uploads, checkout, subscriptions, advertising pixels, analytics, or newsletter signup. It uses Firebase Hosting, requests Google Fonts, and makes user-initiated SoundCloud oEmbed/player requests. Verify those integrations and provider settings whenever the website changes.

## Keep the website and documentation aligned

When publishing a new desktop release:

1. Verify app and manager versions, operating-system support, checksums, signing state, and release notes from the actual GitHub releases.
2. Keep public download buttons pointed at Firebase-hosted manager files. Never point musician-facing CTAs at GitHub release pages or copy full app payloads to Firebase.
3. Recheck each marketing claim against the released application and update the source user guide in `docs/USER-GUIDE.md` plus the online guide page.
4. Update `sitemap.xml`'s `lastmod` values when substantial content changes. Keep `robots.txt` pointed at the public sitemap.
5. Preserve the independence statement, current SoundCloud prerequisites, unsigned-installer disclosure, and legal draft banners until their underlying facts change.
6. Deploy the static source to Firebase Hosting; confirm both manager files, their checksum sidecars, the homepage, guides, artwork, icon, sitemap, and legal routes are live.

## Related source and operations files

- Website source and hosting settings are maintained in the separate `SoundHubMarketingSite` workspace.
- `FIREBASE-DEPLOY.md` in that source directory records the Firebase site, Sites project, and deployment steps.
- `docs/USER-GUIDE.md` remains the source-controlled application manual. The online guide is a web-friendly, illustrated version of the same product instructions.
- `docs/PRIVACY-AND-LICENSES.md` describes disclosures shipped with the desktop application and links to the website Legal Center.
