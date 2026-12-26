<img src="../assets/rolling-creator-icone.png" width="96" align="right" alt="">

# Rolling Creator

**Rolling end credits with no judder, from a tall image: suggests the speeds with the least judder or hits a fixed duration, and renders the ProRes.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![Rolling Creator](../assets/rolling-creator.png)

## Features

- Drop the credits artwork (PNG, JPEG, TIFF or PSD): the app reads its size and picks the format by width (DCI 4K/2K Scope and Flat, UHD, HD or custom)
- The roll always moves a whole number of pixels per frame: the text stays sharp and never judders
- **Ideal cadence:** three ready choices (Smoothest, Recommended and Shortest), with the reading time of each
- **Fixed duration:** type the length (4:00, 00:04:00:00 or 240s) and choose a whole speed with a hold, or alternating steps
- Preview with each frame's exact position; in and out, in and stop, or starts on screen
- Artwork at another width by an exact multiple (HD in UHD, 2K in 4K) fitted to the frame; a warning for thin strokes that twinkle; guides and a full-screen preview at real size and speed
- ProRes 422 HQ, or ProRes 4444 with alpha when the artwork has transparency, in Rec. 709
- After rendering, it reads the finished video and checks the artwork's position on every frame; artwork saved again is reloaded by itself, with the same settings
- With DaVinci Resolve Studio open, places the file on the timeline, at the playhead, on a new track

## Download and install

- **Download:** [version 2026.12.25-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/q-rolling-creator-v2026.12.25-2/rolling-creator-2026.12.25-2.dmg) · [release page](https://github.com/guidelamuta/onda-apps-releases/releases/tag/q-rolling-creator-v2026.12.25-2)
- **Requirements:** Apple silicon Mac · macOS 13 (Ventura) or later · to place on the timeline: DaVinci Resolve Studio with external scripting on
- **First launch:** the app is not verified by Apple: on macOS 15 or later, try to open it and then go to *System Settings → Privacy & Security → Open Anyway*; on macOS 14 or earlier, right-click → *Open*. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/Rolling Creator.app"`. [Step by step](../README-EN.md#install)
- **Updates:** automatic, from the app menu → *Check for Updates…*
- **Support:** like the app? [A coffee via Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — optional, the app stays free
- **Terms:** free and provided as is, without warranty; use it only with material you have the right to use, and the trademarks mentioned belong to their owners. [Terms of use and trademarks](../README-EN.md#terms-of-use-and-trademarks)

The `.dmg` contains the app, the Applications shortcut, the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
`appcast.xml` in this folder is the feed the app checks for updates.

Rolling Creator is not affiliated with Blackmagic Design or Apple. DaVinci Resolve is a trademark of Blackmagic Design; ProRes is a trademark of Apple.
