# Lumos PDF Reader

Read PDFs offline, mark up your work, and keep collections in sync across Windows, Android, and the web.

[Open Lumos Web](https://elmulsoad.github.io/LumosPDFWeb/) · [Browse releases](https://github.com/elmulsoad/LumosReleases/releases)

## Install Lumos

The Windows and Android downloads are being prepared. The web app is available now.

Once a release is published, open it and expand **Assets**. Choose the file for your device.

| Platform | File | Installation |
| --- | --- | --- |
| Windows | Lumos-Setup.exe | Verify the download, then run the installer. Check the release notes for code-signing status. |
| Android 9 or later | Lumos.apk | Open the APK on your device. Android may require permission to install from the app that downloaded it. |
| iPad or browser | [Web app](https://elmulsoad.github.io/LumosPDFWeb/) | Open online first. In Safari, use Share → Add to Home Screen. |

The source archives that GitHub generates for this download repository are not installers. For an upgrade, install the new build over the existing one. Back up important documents and notes before updating.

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

Compare your SHA-256 result with the matching entry in SHA256SUMS.txt from the same release.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Lumos-Setup.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\Lumos.apk
```

A matching checksum checks file integrity. It does not verify the publisher's identity.

## Report a problem

[Open an issue](https://github.com/elmulsoad/LumosReleases/issues) with the app version, device, and steps to reproduce the issue. Keep personal documents, credentials, and account details out of public reports.

Created by Elmul.
