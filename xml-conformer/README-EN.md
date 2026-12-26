<img src="../assets/xml-conformer-icone.png" width="96" align="right" alt="">

# XML Conformer

**Converts Premiere, Final Cut, Avid, Resolve and EDL timelines into an XML that DaVinci Resolve imports without getting scale, speed and transitions wrong.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![XML Conformer](../assets/xml-conformer.png)

## Features

- Reads Premiere XML and .prproj projects, Final Cut FCPXML, Avid AAF, Resolve .drt and CMX3600 EDL
- Fixes what Resolve gets wrong by itself: scale, position, speed, ramps, reverse, freeze and transitions
- Checks the conversion against the exported video (reading burnt-in timecode) and rebuilds framing
- Relink to camera originals (including RAW) and an Open in Resolve button that puts the reference export on a track, covers the titles and checks one frame of each clip inside Resolve

## Download and install

- **Download:** [version 2026.12.25-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/r-xml-conformer-v2026.12.25-2/xml-conformer-2026.12.25-2.dmg) · [release page](https://github.com/guidelamuta/onda-apps-releases/releases/tag/r-xml-conformer-v2026.12.25-2)
- **Requirements:** Apple silicon Mac · macOS 14 (Sonoma) or later
- **First launch:** the app is not verified by Apple: on macOS 15 or later, try to open it and then go to *System Settings → Privacy & Security → Open Anyway*; on macOS 14 or earlier, right-click → *Open*. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/XML Conformer.app"`. [Step by step](../README-EN.md#install)
- **Updates:** automatic, from the app menu → *Check for Updates…*
- **Support:** like the app? [A coffee via Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — optional, the app stays free
- **Terms:** free and provided as is, without warranty; reports are supporting checks and the trademarks mentioned belong to their owners. [Terms of use and trademarks](../README-EN.md#terms-of-use-and-trademarks)

The `.dmg` contains the app, the Applications shortcut, the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
`appcast.xml` in this folder is the feed the app checks for updates.
