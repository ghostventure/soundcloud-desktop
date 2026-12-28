# SoundHub Installation Manager: first-run consent

Before setup copies program files, SoundHub Installation Manager presents the privacy, data, service, copyright, and component summary on its confirmation page. It links to SoundCloud's official [Terms of Use](https://soundcloud.com/terms-of-use), [API Terms](https://developers.soundcloud.com/docs/api/terms-of-use), and the SoundHub [Firebase Legal center](https://soundhub-by-black-lion-studios.web.app/legal.html). The full privacy and third-party notice is included with the installed app and can be opened later from Settings. The **Install** button stays disabled until the user checks the confirmation box. The user can then install or cancel setup. If the user cancels, setup does not copy or install the application files.

The acknowledgment checkbox is positioned near the top of the page with a full-width click area, clear of the wizard footer. It includes a self-attestation that the user is at least 13 or has parent/guardian permission where required. This is not verified parental consent or age verification. The final action is labeled **Install** so its effect is clear.

The confirmation uses one required checkbox and explains:

- Black Lion Studios created and publishes SoundHub and supports SoundCloud. SoundHub is currently an independent product and is not affiliated with or endorsed by SoundCloud; this relationship status may change. SoundCloud owns and operates its platform, API, and marks.
- Before uploading content, the user confirms they own it or have the rights, permissions, and licenses needed. The user remains responsible for content and for responding to DMCA/copyright notices or other claims. The app offers neither legal advice nor legal protection.
- Included SoundCloud functions use documented API data for account activity, selected-track comments, followed-artist recent tracks, catalog sync, uploads, and saved metrics. Team messages and processing status are not available through the public API and cannot be enabled by this app.
- SoundCloud account authorization/API use is governed by SoundCloud's terms. Sign-in opens the default browser. GitHub is used for user-initiated update checks and setup downloads, whose bytes are checked against the release SHA-256 metadata before visible setup starts.
- Workspace and recovery files, SoundCloud credentials, and upload receipts stay under the Windows user profile and use Electron `safeStorage` with Windows DPAPI. Some interface preferences/history and artwork copies are not separately encrypted. A workspace backup is readable JSON; setup and Settings explain its contents before export. Optional support export is user initiated and excludes workspace contents, credentials, account IDs, paths, and raw error messages. Consent is saved locally and not transmitted.
- Setup contains Electron 44.3.0, Chromium 152.0.7977.78, and Node.js 24.21.0. These third-party components have their own licenses/notices. The app does not install separate .NET, WebView2, Visual C++, or other runtime packages. Windows supplies DPAPI, networking, and file dialogs.

## Local consent record

After the user checks the box and chooses **Install**, setup stores the accepted consent version, local acceptance time, and category IDs in this Windows account before installation proceeds. Consent version `1.0.1` reflects the expanded publisher, age, safe-install, and tampering disclosures and causes prior `1.0.0` records to be presented the page again:

`HKEY_CURRENT_USER\Software\SC-DS\InstallationManager\Consent`

The `SC-DS` registry path is a legacy compatibility key retained to preserve existing user records.

Values are `Version`, `AcceptedAtLocal`, and `Categories`. The acceptance time is local Windows time, not UTC. The record stays on this PC and is not sent to SoundCloud, GitHub, or the app publisher. Consent version `1.0.1` is skipped on future installs while the recorded version matches. If the consent wording or covered categories materially change, setup's consent version must be incremented; the next installer then presents the page again. Canceling or failing to save the record prevents installation from continuing.

Uninstall preserves this record, the user's workspace, and encrypted credentials. The app installer is distinct from Windows/system components: its bundled Electron runtime is part of the app package, while Windows provides the operating-system services listed above.


## Latest update

The 2026-12-28.2 notices identify Black Lion Studios as a subsidiary of Solid Art Entertainment, LLC; link to the Firebase Legal center; summarize safe-source and malware/tampering expectations; and clarify that the manager does not scan the computer or automatically remove software. It does not claim to prevent reverse engineering or detect malware.
