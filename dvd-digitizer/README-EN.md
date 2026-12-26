<img src="../assets/dvd-digitizer-icone.png" width="96" align="right" alt="">

# DVD Digitizer

**Digitizes and archives DVDs: MP4 for viewing or a ProRes/FFV1 master, with NTSC/PAL and 3:2 detected automatically.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![DVD Digitizer](../assets/dvd-digitizer.png)

## Features

- Detects NTSC or PAL and the real kind of picture by itself: 3:2 film, interlaced video, progressive or mixed
- MP4 for viewing or a ProRes/FFV1 archive master, with the original stream, checksums and a record
- Disc subtitles become .srt (macOS text recognition); audio and subtitles track by track
- Optional QTGMC and Real-ESRGAN engines, downloaded by the app itself; multi-disc queue
- Before/after preview with a curtain, marked stretches with forced QTGMC, subtitle review and sector-by-sector reading of scratched discs
- Opens .iso images, converts each camera angle on its own, removes black bars (optional) and brings the access copy's volume to TV or web level

## Download and install

- **Download:** [version 2026.12.25-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/t-dvd-digitizer-v2026.12.25-2/dvd-digitizer-2026.12.25-2.dmg) · [release page](https://github.com/guidelamuta/onda-apps-releases/releases/tag/t-dvd-digitizer-v2026.12.25-2)
- **Requirements:** Apple silicon Mac · macOS 14 (Sonoma) or later (optional engines: macOS 15)
- **First launch:** the app is not verified by Apple: on macOS 15 or later, try to open it and then go to *System Settings → Privacy & Security → Open Anyway*; on macOS 14 or earlier, right-click → *Open*. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/DVD Digitizer.app"`. [Step by step](../README-EN.md#install)
- **Updates:** automatic, from the app menu → *Check for Updates…*
- **Support:** like the app? [A coffee via Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — optional, the app stays free
- **Terms:** free and provided as is, without warranty; use it only with material you have the right to use, and the trademarks mentioned belong to their owners. [Terms of use and trademarks](../README-EN.md#terms-of-use-and-trademarks)

The `.dmg` contains the app, the Applications shortcut, the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
`appcast.xml` in this folder is the feed the app checks for updates.
