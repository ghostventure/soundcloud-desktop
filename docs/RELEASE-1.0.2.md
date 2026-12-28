# SoundHub 1.0.2

## Latest update

SoundHub automatically checks the fixed GitHub Releases repository at app startup. When a newer stable release is available, the matching Windows installer downloads in the background and is checked against GitHub's published SHA-256 digest. The app asks before setup opens. Installation remains visible and requires the current legal consent version; no installer is run without that approval.

The Windows consent version is `1.0.2`. Existing installations with an older consent version see the updated notice before installation can continue. The notice describes automatic GitHub release checks and downloads.

## Installation and compatibility

- Windows 10/11, x64.
- Setup remains per-user and does not require elevation.
- The installer is unsigned and may produce a Windows unknown-publisher warning.
- GitHub release metadata is used to identify the official installer and its SHA-256 digest; this is an integrity check, not a publisher signature.
- The manager does not scan the computer for malware or automatically remove software.
