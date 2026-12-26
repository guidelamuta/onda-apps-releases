<img src="../assets/dcp-tools-icone.png" width="96" align="right" alt="">

# DCP Tools

**Prepares DCP accessibility: the sign language window for channel 15 (ISDCF Doc 13) and .srt/.vtt subtitles as SMPTE XML.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![DCP Tools](../assets/dcp-tools.png)

## Features

- **Sign language:** the sign language window video becomes the channel 15 WAV, as ISDCF Doc 13 requires, with green screen keying
- **Subtitles:** .srt, .vtt, .ass, .scc, .stl or another DCP's XML become SMPTE (or Interop) XML, with timing and line breaks within the Bv2.1 rules
- **Check:** the film with the sign language window in the corner and the subtitle drawn on top, frame by frame, with the audio description mixed in or on its own, before making the DCP
- **Audio description** on channel 8 (VI-N) and **Verify** what comes in finished: subtitle XML against the DCP-o-matic rules, sign language and audio description WAVs
- File queue, ★ presets that follow the standards and a step-by-step for DCP-o-matic

## Download and install

- **Download:** [version 2026.12.25-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/z-dcp-tools-v2026.12.25-2/dcp-tools-2026.12.25-2.dmg) · [release page](https://github.com/guidelamuta/onda-apps-releases/releases/tag/z-dcp-tools-v2026.12.25-2)
- **Requirements:** Apple silicon Mac · macOS 13 (Ventura) or later
- **First launch:** the app is not verified by Apple: on macOS 15 or later, try to open it and then go to *System Settings → Privacy & Security → Open Anyway*; on macOS 14 or earlier, right-click → *Open*. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/DCP Tools.app"`. [Step by step](../README-EN.md#install)
- **Updates:** automatic, from the app menu → *Check for Updates…*
- **Support:** like the app? [A coffee via Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — optional, the app stays free
- **Terms:** free and provided as is, without warranty; reports are supporting checks and the trademarks mentioned belong to their owners. [Terms of use and trademarks](../README-EN.md#terms-of-use-and-trademarks)

The `.dmg` contains the app, the Applications shortcut, the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
`appcast.xml` in this folder is the feed the app checks for updates.
