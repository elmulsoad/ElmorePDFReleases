<img src="elmore.png" width="86" alt="ELMORE diamond and star">

# ELMORE PDF Reader

Read PDFs offline, mark up your work, and keep collections in sync across Windows, Android, and the web.

[Download for Windows](https://github.com/elmulsoad/ElmorePDFReleases/releases/latest/download/ELMORE-Setup.exe) · [Download for Android](https://github.com/elmulsoad/ElmorePDFReleases/releases/latest/download/ELMORE.apk) · [Open ELMORE Web](https://lumos-pdf-elmul.pages.dev/)

## Get started

- **Windows x64** — Run ELMORE-Setup.exe. The current installer is unsigned, so Windows may show an unknown publisher warning.
- **Android 9 or later** — Open ELMORE.apk. Android may ask for permission to install apps from the browser you used. The APK is signed with the ELMORE release key.
- **iPad and web** — Open [ELMORE](https://lumos-pdf-elmul.pages.dev/) online once and wait for “Ready offline”. On iPad, use Safari’s Share → Add to Home Screen.

ELMORE works offline without an account. ELMORE is the new name for Lumos. Keep the same browser profile and Cloudflare site to retain local web files. Provider sign-in screens and existing sync folders may still display Lumos.

## Updates

Upgrading from Lumos? Install ELMORE over your existing app without uninstalling or clearing data. The files named Lumos-Setup.exe and Lumos.apk in the latest release are identical compatibility copies for older update checks. Download only one installer for your device.

In Windows and Android, open **Settings → Updates → Check for updates**, or enable **Check automatically**. When prompted, open the [latest release](https://github.com/elmulsoad/ElmorePDFReleases/releases/latest) and install the file for your device over the existing app. Back up important documents before upgrading.

The web app updates separately through Cloudflare. When an update is ready, return to the library and reload.

## What you can do

- Organize PDFs into collections and subcollections, add tags, and search your library.
- Highlight passages, write with ink, add comments, and insert images.
- Take multipage notes with ruled, dotted, or grid paper.
- Merge PDFs, split documents, and extract pages.
- Connect Google Drive or OneDrive for optional sync.

## Offline reading and sync

You can use ELMORE without signing in. Once you enable cloud sync, collections, their PDFs, and annotations sync by default. Use **Cloud & sync → Choose what syncs** to exclude a collection. Review your choices before adding sensitive documents. Sync is not a backup.

For offline access, open the web app and the documents you need while online. Clearing site data can remove local-only documents. Keep independent copies of anything you cannot replace.

## Verify a download

Compare your SHA-256 result with the matching entry in [SHA256SUMS.txt](https://github.com/elmulsoad/ElmorePDFReleases/releases/latest/download/SHA256SUMS.txt) from the same release.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ELMORE-Setup.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\ELMORE.apk
```

A matching checksum checks file integrity. It does not verify the publisher's identity.

## Privacy and license

ELMORE is free to use for personal, educational and internal workplace purposes. The software is proprietary. Share links to the official downloads. Your documents and annotations remain yours.

[Privacy Policy](PRIVACY.md) · [Proprietary Software License](LICENSE.md) · [About ELMORE](https://lumos-pdf-elmul.pages.dev/about)

## Report a problem

[Open an issue](https://github.com/elmulsoad/ElmorePDFReleases/issues) with the app version, device, and steps to reproduce the issue. Keep personal documents, credentials, and account details out of public reports.

Created by Elmul.
