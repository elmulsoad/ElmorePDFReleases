# Lumos PDF Reader

Read PDFs offline, mark up your work, and keep collections in sync across Windows, Android, and the web.

[Download for Windows](https://github.com/elmulsoad/LumosReleases/releases/latest/download/Lumos-Setup.exe) · [Download for Android](https://github.com/elmulsoad/LumosReleases/releases/latest/download/Lumos.apk) · [Open Lumos Web](https://lumos-pdf-elmul.pages.dev/)

## Get started

- **Windows x64** — Run Lumos-Setup.exe. The current installer is unsigned, so Windows may show an unknown publisher warning.
- **Android 9 or later** — Open Lumos.apk. Android may ask for permission to install apps from the browser you used. The APK is signed with the Lumos release key.
- **iPad and web** — Open [Lumos](https://lumos-pdf-elmul.pages.dev/) online once and wait for “Ready offline”. On iPad, use Safari’s Share → Add to Home Screen.

Lumos works offline without an account. Google and Microsoft sign-in on the new web address are under review. The old GitHub Pages site has moved. Local browser data stays with the original site.

## Updates

In Windows and Android, open **Settings → Updates → Check for updates**, or enable **Check automatically**. When prompted, open the [latest release](https://github.com/elmulsoad/LumosReleases/releases/latest) and install the file for your device over the existing app. Back up important documents before upgrading.

The web app updates separately through Cloudflare. When an update is ready, return to the library and reload.

## What you can do

- Organize PDFs into collections and subcollections, add tags, and search your library.
- Highlight passages, write with ink, add comments, and insert images.
- Take multipage notes with ruled, dotted, or grid paper.
- Merge PDFs, split documents, and extract pages.
- Connect Google Drive or OneDrive for optional sync.

## Offline reading and sync

You can use Lumos without signing in. Once you enable cloud sync, collections, their PDFs, and annotations sync by default. Use **Cloud & sync → Choose what syncs** to exclude a collection. Review your choices before adding sensitive documents. Sync is not a backup.

For offline access, open the web app and the documents you need while online. Clearing site data can remove local-only documents. Keep independent copies of anything you cannot replace.

## Verify a download

Compare your SHA-256 result with the matching entry in [SHA256SUMS.txt](https://github.com/elmulsoad/LumosReleases/releases/latest/download/SHA256SUMS.txt) from the same release.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Lumos-Setup.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\Lumos.apk
```

A matching checksum checks file integrity. It does not verify the publisher's identity.

## Privacy and license

Lumos is free to use for personal, educational and internal workplace purposes. The software is proprietary. Share links to the official downloads. Your documents and annotations remain yours.

[Privacy Policy](PRIVACY.md) · [Proprietary Software License](LICENSE.md) · [About Lumos](https://lumos-pdf-elmul.pages.dev/about)

## Report a problem

[Open an issue](https://github.com/elmulsoad/LumosReleases/issues) with the app version, device, and steps to reproduce the issue. Keep personal documents, credentials, and account details out of public reports.

Created by Elmul.
