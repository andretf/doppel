# Doppel

**Find duplicate and visually similar pictures and videos.**

Doppel is a desktop app for macOS, Windows and Linux. It scans a folder of photos and videos and finds the copies, near-copies and burst shots that pile up over time, so you can review them side by side and move the extras to the Trash.

![Doppel showing photo matches side by side](assets/screenshot.png)

[![Download](https://img.shields.io/github/v/release/andretf/doppel?label=download)](https://github.com/andretf/doppel/releases/latest)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-support-yellow)](https://buymeacoffee.com/andretf)

## Features

Doppel sorts what it finds into three tabs:

- **Identical**: files whose bytes are exactly the same, even when their names or folders differ.
- **Same capture metadata**: photos with the same EXIF capture details (date and time, camera, lens), such as exported or re-saved copies of one shot.
- **Visually similar**: photos and videos that look alike (resized, recompressed, lightly edited or near-identical clips), found from perceptual frame hashes. A slider sets how strict the match is.

Other features:

- Scans subfolders too (optional).
- Supports JPEG, PNG, WebP, GIF, TIFF, AVIF, HEIC/HEIF and BMP photos, plus MP4, MOV, AVI, MKV and many other common video formats.
- Can compare any files superficially by exact filename and reported file size, even if their contents cannot be read.
- Caches image hashes, so rescanning a large library takes much less time.
- Moves files to the system Trash, never deletes them, and lets you **undo** while the file is still in the Trash.
- Runs entirely on your computer. Your photos are never uploaded anywhere.

## Download

Get the latest installer from the [**Releases**](https://github.com/andretf/doppel/releases/latest) page:

| Platform | Download |
| --- | --- |
| macOS (Apple Silicon) | `.dmg` with `mac-arm64` in the name |
| macOS (Intel) | `.dmg` with `mac-x64` in the name |
| Windows (x64) | `-setup.exe` |
| Linux (x64, Debian/Ubuntu) | `.deb` |

## Installation

The installers are not code-signed yet, so your operating system may warn you the first time you open Doppel.

### macOS

1. Open the `.dmg` and drag **Doppel** into **Applications**.
2. The first time you launch it, macOS may say the app "can't be opened" or "is damaged". To allow it, either:
   - open **System Settings → Privacy & Security** and click **Open Anyway**

### Windows

1. Run the `-setup.exe` installer.
2. If SmartScreen shows "Windows protected your PC", click **More info → Run anyway**.
3. Follow the installer. You can pick the install folder.

### Linux (Debian/Ubuntu)

```bash
sudo apt install ./Doppel-*-linux-*.deb
```

## Usage

1. Click **Choose folder…** and pick the folder you want to scan.
2. Turn on subfolder scanning if you want to include them.
3. Browse the **Identical**, **Same capture metadata** and **Visually similar** tabs.
4. Click **Trash** on the copies you don't want. If you change your mind, click **Undo**.
5. Use **Rescan** after you change the folder.

To widen or narrow the **Visually similar** results, move the threshold slider. A lower value gives stricter matches.

For a lightweight scan of files whose contents cannot be read, click **Metadata-only scan…** instead. Doppel compares every file by exact filename and reported byte size, without opening file contents or requesting previews. These are possible matches rather than proof of duplicate content. This is useful for synced cloud folders and for comparing file types that the regular scanner does not decode.

## Support

If you find a bug or have a feature request, please [open an issue](https://github.com/andretf/doppel/issues).

If Doppel saved you some disk space, you can [buy me a coffee](https://buymeacoffee.com/andretf) ☕.

---

This repository hosts Doppel's public releases. The application source code is kept in a separate repository.
