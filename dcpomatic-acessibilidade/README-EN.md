<img src="../assets/dcpomatic-acessibilidade-icone.png" width="96" align="right" alt="">

# DCP-o-matic Player Patcher

**Adds sign language and audio description to the DCP-o-matic 2 Player.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![DCP-o-matic Player Patcher](../assets/dcpomatic-acessibilidade.png)

## Features

- Downloads the DCP-o-matic 2 Player from the official site, checks its signature and applies the accessibility plugin
- In the Player: sign language window (channel 15) and audio description mixed in or on its own, with volume; HI track, audio description meter and navigation between the parts with sign language; saves the interpreter frame as a PNG
- Notifies you when a new Player version is out; restores the original Player in one click
- 23 languages, the same as the Player

## Download and install

- **Download:** [version 2026.12.25-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/v-dcpomatic-acessibilidade-v2026.12.25-2/dcpomatic-acessibilidade-2026.12.25-2.dmg) · [release page](https://github.com/guidelamuta/onda-apps-releases/releases/tag/v-dcpomatic-acessibilidade-v2026.12.25-2)
- **Requirements:** Apple silicon (macOS 11+) or Intel (macOS 13+) Mac
- **First launch:** the app is not verified by Apple: on macOS 15 or later, try to open it and then go to *System Settings → Privacy & Security → Open Anyway*; on macOS 14 or earlier, right-click → *Open*. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/DCP-o-matic Player Patcher.app"`. [Step by step](../README-EN.md#install)
- **Updates:** automatic, from the app menu → *Check for Updates…*
- **Support DCP-o-matic:** the Player is free and made by volunteers; donate to its author, Carl Hetherington: [dcpomatic.com/donate](https://dcpomatic.com/donate)
- **Terms:** free and provided as is, without warranty; not affiliated with the DCP-o-matic project, and the trademarks mentioned belong to their owners. [Terms of use and trademarks](../README-EN.md#terms-of-use-and-trademarks)

The plugin installed in the Player is free software (GNU GPL 2.0 or later); its complete source ships with each release, inside `…-source.zip`. DCP-o-matic is free software by Carl Hetherington (https://dcpomatic.com); this app is not affiliated with or endorsed by the DCP-o-matic project.

The `.dmg` contains the app, the Applications shortcut, the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
`appcast.xml` in this folder is the feed the app checks for updates.
