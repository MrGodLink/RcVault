# RcVault

[#rcvault](#rcvault)

**English** | [Italiano](https://github.com/MrGodLink/RcVault//blob/main/README.it.md)


[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/MrGodLink/RcVault/main/LICENSE) [![Version](https://img.shields.io/badge/version-1.1.1-green)](#) [![Platform](https://img.shields.io/badge/Platform-Browser%20%2F%20Chrome%2FEdge-blue)](#)

**Your documents, encrypted on your own disk — nowhere else.** RcVault is a single-page, password-protected document vault that runs entirely in your browser: no account, no server, no cloud. Pick a folder, set a password, and every file you add is encrypted with AES-256-GCM before it ever touches the disk.

---

## Overview

[#overview](#overview)

RcVault turns any folder on your computer into an encrypted vault. You choose the folder, you set the password, and from that point on every document — contracts, scans, notes, spreadsheets, anything — is stored as an unreadable `.enc` file. Only your password can turn it back into the original document, inside the app.

## Features

[#features](#features)

- **Strong, modern encryption** — every document is encrypted with AES-256-GCM; your password never leaves your device and is turned into the encryption key through PBKDF2-SHA256 with a high iteration count, so brute-forcing it isn't practical.
- **Truly local** — you pick the folder, the app writes straight to it through your browser's native file access. No upload, no account, no server, no telemetry. If your computer is offline, RcVault still works.
- **Real zero-knowledge** — RcVault never stores your password anywhere, and there is no "forgot password" link, because there is no server that could reset it for you. Your password is the only key: keep it safe.
- **Organize your way** — free-form tags and folders, instant full-text search across names, notes and tags.
- **Preview almost anything, without decrypting to disk** — images, PDFs, audio and video play right in the app, and so do text and code files. Office documents and spreadsheets — modern (`.docx`, `.xlsx`, `.pptx`, `.odt`, `.ods`, `.odp`) and legacy (`.doc`, `.xls`, `.ppt`, `.rtf`) alike — show their text content instantly, with no Word or Excel installation needed.
- **One file in, one file out** — export the whole vault as a single portable `.vault` file for backup or to move it to another computer, and import it back in a couple of clicks.
- **Change your password instantly** — changing the password only re-wraps the encryption key, not every document, so it happens in an instant even with a large vault.
- **Bilingual interface** — English and Italian, follows your system language automatically and can be switched anytime from the app.
- **Nothing to install** — RcVault is one HTML file. Open it in your browser and you're done.

## Requirements

[#requirements](#requirements)

- A recent **Chromium-based browser** — Chrome or Edge 110 or later. RcVault relies on the File System Access API to read and write your folder directly, which only these browsers currently support.
- The page must be opened over `http://localhost` or `https://` (serving it from a simple local server is enough) — opening the file directly (`file://`) is blocked by the browser for this API.
- Nothing else: no installation, no dependencies, no account.

## Installation

[#installation](#installation)

```
git clone https://github.com/MrGodLink/RcVault.git
```

Serve the folder with any local static server, for example:

```
npx serve RcVault
```

or

```
python3 -m http.server --directory RcVault
```

Then open the printed address (e.g. `http://localhost:3000`) in Chrome or Edge and load `rcvault.html`.

> You can also drop `rcvault.html` onto a personal website or an internal server — anywhere it's reachable over `https://` works just as well as `localhost`.

## Usage

[#usage](#usage)

1. **Create a vault** — choose an empty (or existing) folder on your disk and set a password. RcVault remembers the folder for next time, but never the password.
2. **Add documents** — drag and drop or pick files; optionally add a folder, tags and notes. Everything is encrypted before it's written.
3. **Find things fast** — filter by folder or tag in the sidebar, or just type in the search box.
4. **Open, preview, download** — click a document to preview it in the app, download the original file, or edit its name, folder, tags and notes.
5. **Back it up** — use *Export vault* to save everything as one `.vault` file; *Import vault* restores it into a folder on any computer.
6. **Lock it** — the vault locks itself automatically after a period of inactivity, or manually from the menu at any time.

## Limitations

[#limitations](#limitations)

- There is no password recovery of any kind. If the password is lost, the documents cannot be decrypted — by design.
- Requires a Chromium-based browser (Chrome, Edge) for the folder-access feature; other browsers cannot currently run RcVault.
- Previews are read-only: to edit a document, download it, change it, and re-upload the new version.
- Very large files preview more slowly, since the whole file has to be decrypted in memory first.

## Privacy and responsible use

[#privacy-and-responsible-use](#privacy-and-responsible-use)

- RcVault makes no network requests of its own: nothing is uploaded, nothing is tracked, nothing is sent anywhere. Everything happens between your browser and the folder you chose.
- This is an independent project, not affiliated with or endorsed by Google, Microsoft, or any browser vendor it happens to require.

## More from the same author

[#more-from-the-same-author](#more-from-the-same-author)

| Project | What it does |
| --- | --- |
| [RcDesign](https://github.com/MrGodLink/RcDesign) | One engine, fourteen UI design styles, zero markup changes — switch the whole look of a page with one attribute. |
| [RCVPlayer](https://github.com/MrGodLink/RCVPlayer) | A great, self-contained media player for Linux, with a built-in equalizer and spatial audio effects. |
| [MIDI Studio](https://github.com/MrGodLink/MIDI-Studio) | A MIDI player and MIDI-to-MP3 converter for Linux, with full control over the synthesizer and high-quality export. |
| [Claude Token Meter](https://github.com/MrGodLink/Claude-Token-Meter) | A colored 10-square bar showing how much context is left in your Claude conversation. |
| [Claude Token Saver](https://github.com/MrGodLink/Claude-Token-Saver) | Makes Claude answer tighter and manage long conversations better, to spend fewer tokens. |

## Credits

[#credits](#credits)

Created by **Raffaele Catapano** — [github.com/MrGodLink](https://github.com/MrGodLink)

If you reuse, modify or redistribute this project, please keep the copyright notice and credit the original author, as required by the MIT License.

Bug reports and ideas are welcome in the [issue tracker](https://github.com/MrGodLink/RcVault/issues).

## License

[#license](#license)

Released under the MIT License — see [LICENSE](https://github.com/MrGodLink/RcVault/blob/main/LICENSE).
