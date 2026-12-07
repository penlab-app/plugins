# PenLab plugins

Ready-built plugin apps for [PenLab](https://github.com/penlab-app/penlab), the open-source handwriting
notebook for Android tablets. This repository holds **releases only**: each release is a set of signed APKs
plus `index.json`, the catalog PenLab reads to offer one-tap installs and updates.

PenLab uses `index.json` to offer these plugins for installation; you can also download an APK here and
install it by hand.

| Plugin | What it does |
|---|---|
| Samsung Notes import | Imports Samsung Notes (`.sdocx`) files as PenLab notebooks. |
| Remove background | Cuts the subject out of a selected photo, on the device. |
| Lecture audio | Records lectures while you write; tap any ink to hear what was said at that moment. |
| AI Assistant | Ask an AI about your notes: check working, summarise, quiz, handwriting to LaTeX and diagrams. Uses your own API key. |

New plugins appear here as they are released. Each plugin is a separate Android app that PenLab finds once it
is installed; uninstall it like any app.

## How PenLab uses this repository

PenLab downloads

    https://github.com/penlab-app/plugins/releases/latest/download/index.json

which lists every plugin in the newest release: package name, version, download URL, SHA-256 of the APK, its
size, and the SHA-256 of the certificate that signed it, so a file that was changed or signed by someone else
can be refused before it reaches Android's installer.

Every release is built by an automated pipeline from a tagged commit and published in one step; nothing is
uploaded by hand.

## Checking a download yourself

1. Download the APK and `index.json` from the same release.
2. Compare the file hash with the `sha256` field for that APK in `index.json` (also shown in the release notes):

       sha256sum ai-1.0.57.apk                 # Linux
       shasum -a 256 ai-1.0.57.apk             # macOS
       Get-FileHash ai-1.0.57.apk              # Windows PowerShell

3. Check the signature with `apksigner` from the Android SDK build-tools:

       apksigner verify --print-certs ai-1.0.57.apk

   It must say the APK verifies, and the line `Signer #1 certificate SHA-256 digest:` must equal the
   `signingCertSha256` field in `index.json` and the PenLab plugin key below.

All plugins here are signed with the same key:

    PenLab plugin signing certificate, SHA-256:
    f67d57255a50ebaa28296b70e3b94446ab879937c4dab121203e8dd809be11f5

Android also enforces this on its own: an update installs only if it is signed with the same key as the
version already on the tablet.

## `index.json` format (version 1)

```json
{
  "formatVersion": 1,
  "generatedAt": "2026-12-07T12:00:00Z",
  "release": "v20261207-abc1234",
  "plugins": [
    {
      "packageName": "org.example.someplugin",
      "pluginId": "org.example.someplugin",
      "name": "Some plugin",
      "summary": "One line about what it does.",
      "versionCode": 57,
      "versionName": "1.0.57",
      "apk": "someplugin-1.0.57.apk",
      "url": "https://github.com/penlab-app/plugins/releases/download/v20261207-abc1234/someplugin-1.0.57.apk",
      "sha256": "<hex>",
      "sizeBytes": 2398887,
      "signingCertSha256": "<hex>",
      "minHostApi": 2
    }
  ]
}
```

`minHostApi` is the PenLab plugin API version the plugin needs. A PenLab that speaks another version does not
offer the plugin. Fields may be added in later releases; existing ones keep their meaning while
`formatVersion` stays 1.

## Licence

The source code of these plugins is **not public**. This repository contains only compiled binaries, which
you may download and install free of charge for use with PenLab. They are provided as is, without warranty of
any kind. Please link to this page rather than hosting copies elsewhere, so that people get files whose hashes
and signature they can check.

The APKs include open-source libraries, each under its own licence. PenLab itself is open source: see
[penlab-app/penlab](https://github.com/penlab-app/penlab).

Problems with a plugin: open an issue in [penlab-app/penlab](https://github.com/penlab-app/penlab/issues).
