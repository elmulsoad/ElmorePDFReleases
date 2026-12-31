<img src="elmore.png" width="86" alt="ELMORE diamond and star">

# ELMORE PDF Reader

Read PDFs offline, mark up your work, and keep collections in sync across Windows, Android, and the web.

[Get ELMORE for Windows from the Microsoft Store](https://apps.microsoft.com/detail/9nr17fpcsqdm) · [Download for Android](https://github.com/elmulsoad/ElmorePDFReleases/releases/download/android-v1.23.42/ELMORE.apk) · [Open ELMORE Web](https://elmore-pdf-elmul.pages.dev/)

Alternative Windows download · [Standalone installer (unsigned EXE)](https://github.com/elmulsoad/ElmorePDFReleases/releases/download/windows-v1.23.41/ELMORE-Setup.exe)

[ELMORE PDF Reader website](https://elmore-download.pages.dev/) · [Installation and user guide](https://elmore-download.pages.dev/docs)

## Get started

- **Windows x64** — Install ELMORE from the Microsoft Store. Alternatively, run ELMORE-Setup.exe. The standalone installer is unsigned, so Windows may show an unknown publisher warning.
- **Android 9 or later** — Open ELMORE.apk. Android may ask for permission to install apps from the browser you used. The APK is signed with the ELMORE release key.
- **iPad and web** — Open [ELMORE](https://elmore-pdf-elmul.pages.dev/) online once and wait for “Ready offline”. On iPad, tap Share → Add to Home Screen in Safari. Choose View More if needed. Enable Open as Web App if shown, then tap Add.

ELMORE works offline without an account. If you used the [previous site](https://elmore-pdf-elmul.pages.dev/previous), open it in the same browser profile to access your existing library. Local files and annotations stay with that site. Sync or export your documents before switching, and keep the old site data until you have verified your files.

## Updates

The Microsoft Store manages updates for the Store edition. For standalone Windows and Android installations, open **Settings → Updates → Check for updates**, or enable **Check automatically**. Choose **Get update** or use the standalone Windows and Android links above to install the current version over your existing app. Back up important documents before upgrading.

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

Compare your SHA-256 result with the matching entry in [SHA256SUMS.txt](SHA256SUMS.txt) for your platform.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ELMORE-Setup.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\ELMORE.apk
```

A matching checksum checks file integrity. It does not verify the publisher's identity.

## Privacy and license

ELMORE is free to use for personal, educational and internal workplace purposes. The software is proprietary. Share links to the official downloads. Your documents and annotations remain yours.

[Privacy Policy](PRIVACY.md) · [Proprietary Software License](LICENSE.md) · [About ELMORE](https://elmore-pdf-elmul.pages.dev/about)

## Report a problem

[Open an issue](https://github.com/elmulsoad/ElmorePDFReleases/issues) with the app version, device, and steps to reproduce the issue. Keep personal documents, credentials, and account details out of public reports.

Created by Elmul.
