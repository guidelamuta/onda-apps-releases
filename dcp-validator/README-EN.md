<img src="../assets/dcp-validator-icone.png" width="96" align="right" alt="">

# DCP Validator

**Tests a finished DCP with more than 40 checks and writes a PDF report.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![DCP Validator](../assets/dcp-validator.png)

## Features

- More than 40 tests: hashes, digital signature, XML schemas, JPEG 2000 frame by frame, sound, subtitles, sign language, audio description and ISDCF naming
- KDM checked (CPL, keys, validity, signature and recipient), and what the DCP-o-matic verifier will say, with its false alarms explained
- PDF report (plus HTML/JSON), in Portuguese or English, with the result in the file name
- Several DCPs at once, VFs checked together with their OV and before × after report comparison
- Watched folder and command line for automation

## Download and install

- **Download:** [version 2026.12.25-5 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/x-dcp-validator-v2026.12.25-5/dcp-validator-2026.12.25-5.dmg) · [release page](https://github.com/guidelamuta/onda-apps-releases/releases/tag/x-dcp-validator-v2026.12.25-5)
- **Requirements:** Apple silicon Mac · macOS 13 (Ventura) or later
- **First launch:** the app is not verified by Apple: on macOS 15 or later, try to open it and then go to *System Settings → Privacy & Security → Open Anyway*; on macOS 14 or earlier, right-click → *Open*. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/DCP Validator.app"`. [Step by step](../README-EN.md#install)
- **Updates:** automatic, from the app menu → *Check for Updates…*
- **Support:** like the app? [A coffee via Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — optional, the app stays free
- **Terms:** free and provided as is, without warranty; reports are supporting checks and the trademarks mentioned belong to their owners. [Terms of use and trademarks](../README-EN.md#terms-of-use-and-trademarks)

The `.dmg` contains the app, the Applications shortcut, the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
`appcast.xml` in this folder is the feed the app checks for updates.
