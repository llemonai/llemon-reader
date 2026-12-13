# llemonAI PDF Annotator (formerly llemonAI Reader)

A free PDF reader, annotator and presentation tool for **Windows**, **macOS** and **Android**, from [llemonai](https://llemonai.in). Made first for advocates who argue from paper books, and for tutors, lecturers, students and trainers.

- **Website:** https://llemonai.in/reader.html
- **Download:** https://llemonai.in/reader.html#download
- **Latest release:** https://github.com/llemonai/llemon-reader/releases/latest

![llemonAI PDF Annotator: a witness statement with the white paper beside it, holding a copied sentence, a circled paragraph and a note, each linked to its place in the PDF](https://llemonai.in/screenshots/reader-whiteboard.png)

**Current version: 2.0.7** (13 December 2026). Free, every feature, with no subscription, no account and no ads. Files stay on your device and it works offline.

## What it does

- **White paper beside the PDF:** numbered pages for typed and handwritten notes, each linked to its place in the PDF. Copy a passage, drag over an area, or circle a paragraph with the pen and tap **Pull out**; the place stays marked on the PDF, and tapping either side jumps to the other.
- **Built-in scanner:** photograph a document handed over in court with the tablet camera. The app finds the edges, straightens and cleans it, and adds it to the open PDF as a new page.
- **Stylus and finger on Android:** once you use a stylus only it writes, your finger scrolls, links and erases, and a resting palm is ignored. A Finger button lets a finger write when the stylus is flat.
- **Huge files:** tested with PDFs of more than 70,000 pages; files of any size open and save on Windows and macOS. Rotating, moving and deleting pages is instant.
- **For advocates:** paper book numbering (Go to page by the printed number, on a large keypad), appended documents that keep their own page numbers, **Compare** for two witness statements side by side, and one tap to [llemonAI Bare Acts](https://llemonai.in/bare-acts.html).
- **Presentation mode (Windows and macOS):** a projector or video call sees only the PDF page, live, while your notes stay on your screen.
- **Mark up:** highlight and underline (on text and scanned pages), circle, pen, eraser, sticky notes, typed text, pasted pictures, bookmarks, and **Hide part** to blur or blank out a name or number.
- **Pages and files:** open PDF and Word files, append several at once, add blank pages, move, rotate, hide or delete pages, open password-protected PDFs, and make big scans smaller.
- **Saving:** everything is saved inside the PDF as standard annotations, with no project files. Export makes a final copy with a notes list; Print includes your marks.
- **Updates:** About, then Check for updates, installs a newer release after checking its SHA-256 checksum.

The full feature list, screenshots and FAQ are on the [website](https://llemonai.in/reader.html).

| | |
|---|---|
| ![Scanner finding the edges of a photographed court order](https://llemonai.in/screenshots/reader-scan.png) | ![Two witness statements side by side in Compare](https://llemonai.in/screenshots/reader-compare.png) |

## Requirements

| Platform | Requirement |
|---|---|
| Windows | Windows 10 or 11, 64-bit or 32-bit. It's a single portable `.exe` with no installer and no admin rights, and it uses the Microsoft Edge WebView2 runtime built into Windows. |
| macOS | macOS 12 or later, Apple Silicon or Intel. Open the `.dmg` and drag the app to Applications. It isn't notarized by Apple, so the first time allow it in **System Settings → Privacy & Security → Open Anyway** ([steps](https://llemonai.in/reader.html#mac-open)). |
| Android | Android 8.0 (API 26) or later, as a sideloaded `.apk`. |

## Verifying downloads

The builds are signed with llemonai's own self-signed certificate (Windows), release key (Android) and an ad-hoc signature (macOS). Windows SmartScreen may show "Unknown Publisher", Android may warn about an unknown source, and macOS blocks the first launch until you click Open Anyway in Privacy & Security; all are expected.

To confirm a file is genuine, compare its SHA256 checksum. On Windows, run `certutil -hashfile <file> SHA256`; on a Mac, `shasum -a 256 <file>`.

| File (v2.0.7) | SHA256 |
|---|---|
| `llemonAI-Reader-2.0.7-android.apk` | `4197e2d3e0b6a02cbbb8afe7da944f45c1deb3c971519839156df39a26512b24` |
| `llemonAI-Reader-2.0.7-macos.dmg` | `416253085c2a507776cea843a102a61f0e6b1c5e3c64eeb0e2513e0f6cb438df` |
| `llemonAI-Reader-2.0.7-macos.zip` | `f25ffae1bd411703c20f6eb592979a576619c095916cc4c61de0089fb7dd5b93` |
| `llemonAI-Reader-2.0.7-win-x64.exe` | `e9f35e8c9c586695700bc063c22c11145e9a693d9e8df9e783ff9cb38579b509` |
| `llemonAI-Reader-2.0.7-win-x86.exe` | `106d77c654fc6c606b69c2f3c13fc1ea20c6d0fe9f8cc09f3aba7c2c0049f0e1` |

## Repo contents

This repository holds the release downloads (under [Releases](https://github.com/llemonai/llemon-reader/releases)) and this README. llemonAI PDF Annotator is free to download and use, but it is not open source: the application source code is not public.

Third-party open-source components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Contact

llemonai.us@gmail.com

&copy; 2026 llemonAI (llemonai.in). All rights reserved.