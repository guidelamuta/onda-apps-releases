<img src="../assets/better-info-icone.png" width="96" align="right" alt="">

# BetterInfo

**The technical sheet of any media file: summary, file comparison, loudness and PDF report, built on MediaInfoLib.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![BetterInfo](../assets/better-info.png)

## Features

- A summary in finishing terms: codec and profile, exact frame rate, scan, colour and HDR, timecode and reel, the audio map channel by channel, and subtitles
- The Fields menu picks what shows in the Summary; the Tree has every MediaInfo field in sections, with search, plus the classic text
- Many files in one table with the columns you pick, with sorting and a filter; DCP and IMF folders read through the CPL, with the reels joined into one programme
- Compare files side by side, with the differences highlighted
- Black and silence: where the picture starts and ends, black inside the programme and silent stretches, in timecode
- EBU R128 loudness (integrated, LRA, true peak), with the programme measured together when the audio comes as mono tracks
- Measurements are kept for next time; the frames on the info page enlarge with their timecode
- Report as PDF (one A4 page per file), HTML, CSV, JSON or text
- Right-click in Finder: *Quick Actions → Show in BetterInfo*; it also works from Terminal

## Download and install

- **Download:** [version 2026.12.25-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/zz-better-info-v2026.12.25-2/better-info-2026.12.25-2.dmg) · [release page](https://github.com/guidelamuta/onda-apps-releases/releases/tag/zz-better-info-v2026.12.25-2)
- **Requirements:** Apple silicon Mac · macOS 13 (Ventura) or later
- **First launch:** the app is not verified by Apple: on macOS 15 or later, try to open it and then go to *System Settings → Privacy & Security → Open Anyway*; on macOS 14 or earlier, right-click → *Open*. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/BetterInfo.app"`. [Step by step](../README-EN.md#install)
- **Updates:** automatic, from the app menu → *Check for Updates…*
- **Support:** like the app? [A coffee via Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — optional, the app stays free
- **Terms:** free and provided as is, without warranty; use it only with material you have the right to use, and the trademarks mentioned belong to their owners. [Terms of use and trademarks](../README-EN.md#terms-of-use-and-trademarks)

The `.dmg` contains the app, the Applications shortcut, the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
`appcast.xml` in this folder is the feed the app checks for updates.

BetterInfo is an independent project, not affiliated with MediaArea or Apple. MediaInfo is a trademark of MediaArea; ProRes is a trademark of Apple.
