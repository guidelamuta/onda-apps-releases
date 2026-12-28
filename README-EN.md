# Onda Apps

Post-production finishing tools for macOS: DCP, accessibility, DVD, timeline
conforming, delivery QC, rolling credits and media technical sheets. Free, with automatic updates.
And, for Linux, writing archives to LTO tape.

[Português](README.md)

| | App | What it does | Requirements |
|---|---|---|---|
| <img src="assets/better-info-icone.png" width="40" alt=""> | [BetterInfo](better-info/README-EN.md) | The technical sheet of any media file: summary, file comparison, loudness and PDF report, built on MediaInfoLib. | Apple silicon Mac · macOS 13 (Ventura) or later |
| <img src="assets/dcp-tools-icone.png" width="40" alt=""> | [DCP Tools](dcp-tools/README-EN.md) | Prepares DCP accessibility: the sign language window for channel 15 (ISDCF Doc 13), audio description for channel 8 and .srt/.vtt/.ass/.scc/.stl subtitles as SMPTE XML, with Verify and Check. | Apple silicon Mac · macOS 13 (Ventura) or later |
| <img src="assets/dcp-validator-icone.png" width="40" alt=""> | [DCP Validator](dcp-validator/README-EN.md) | Tests a finished DCP with more than 40 checks and writes a PDF report. | Apple silicon Mac · macOS 13 (Ventura) or later |
| <img src="assets/dcpomatic-acessibilidade-icone.png" width="40" alt=""> | [DCP-o-matic Player Patcher](dcpomatic-acessibilidade/README-EN.md) | Adds sign language and audio description to the DCP-o-matic 2 Player. | Apple silicon (macOS 11+) or Intel (macOS 13+) Mac |
| <img src="assets/dvd-digitizer-icone.png" width="40" alt=""> | [DVD Digitizer](dvd-digitizer/README-EN.md) | Digitizes and archives DVDs: MP4 for viewing or a ProRes/FFV1 master, with NTSC/PAL and 3:2 detected automatically. | Apple silicon Mac · macOS 14 (Sonoma) or later (optional engines: macOS 15) |
| <img src="assets/quality-control-icone.png" width="40" alt=""> | [QC Validator](quality-control/README-EN.md) | Checks film and TV deliveries, flags errors and attention points and produces the report and the validation certificate as PDF. | Apple silicon Mac · macOS 13 (Ventura) or later |
| <img src="assets/rolling-creator-icone.png" width="40" alt=""> | [Rolling Creator](rolling-creator/README-EN.md) | Rolling end credits with no judder from a tall image: suggests the speeds with the least judder or hits a fixed duration, and renders the ProRes. | Apple silicon Mac · macOS 13 (Ventura) or later |
| <img src="assets/tar-to-tape-icone.png" width="40" alt=""> | [TARtoTAPE](tar-to-tape/README-EN.md) | Writes a folder to LTO tape as a single standard TAR file, checks the tape by reading it back and produces the reading sheet. | Linux (Ubuntu 24.04 or newer) · LTO tape drive (tested on LTO-9, IBM ULTRIUM-HH9, SAS) |
| <img src="assets/xml-conformer-icone.png" width="40" alt=""> | [XML Conformer](xml-conformer/README-EN.md) | Converts Premiere, Final Cut, Avid, Resolve and EDL timelines into an XML that DaVinci Resolve imports without getting scale, speed and transitions wrong. | Apple silicon Mac · macOS 14 (Sonoma) or later |

## Install

1. Download the `.dmg` from the app's page (or from [Releases](https://github.com/guidelamuta/onda-apps-releases/releases)), open it and drag the app into
   **Applications**. Each `.dmg` includes the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
2. **First launch (app not verified by Apple).** The apps have no paid Apple signature, so the first time macOS
   blocks them, saying it cannot verify the developer. To allow it:
   - **macOS 15 (Sequoia) or later:** try to open the app once and close the warning. Go to **System Settings →
     Privacy & Security**, scroll to the bottom and click **Open Anyway** next to the app's name. Confirm with
     **Open** (and your Mac password, if asked).
   - **macOS 14 (Sonoma) or earlier:** right-click the app in Applications → **Open** → **Open**.
   - **Or, once and for all, in Terminal** (use the app's name):
     ```
     xattr -dr com.apple.quarantine "/Applications/DCP Tools.app"
     ```
   This is only needed once. After that the app opens normally and updates arrive without the warning.

**TARtoTAPE** is for Linux and installs differently (`bash instalar.sh`): see [its page](tar-to-tape/README-EN.md).

## Updates

The apps update themselves: they look for a new version once a day (or from the app menu → *Check for
Updates…*). Every update is signed (EdDSA) and the app only installs what carries Onda's signature. Each app's
folder holds the `appcast.xml` it checks and the version history.

TARtoTAPE (Linux) does not update itself: it only tells you when there is a new version; download it and run `bash instalar.sh` again.

## Support

The apps are free. If they help your work, you can support their development with a coffee:
[buymeacoffee.com/guidelamuta](https://buymeacoffee.com/guidelamuta) (BetterInfo, DCP Tools, DCP Validator, DVD Digitizer, QC Validator, Rolling Creator, TARtoTAPE and XML Conformer).
DCP-o-matic Player Patcher builds on DCP-o-matic, which is free and made by volunteers: for it, support the
Player's author at [dcpomatic.com/donate](https://dcpomatic.com/donate).

## Issues and suggestions

Open an [issue](https://github.com/guidelamuta/onda-apps-releases/issues/new/choose) with the app, its version, your macOS and what happened.

## Licences

The apps are free software, under the [GNU Affero General Public License version 3](LICENSE) or (at your option) any
later version: you may use, study, modify and redistribute them under that licence. The source code of each
version is published with it, on the Releases page (`…-source.zip` file). Each app shows, in **Help → Licences**,
its own licence and the licence texts of the third-party software inside it. FFmpeg, the DVD Digitizer
engines and QC Validator's Whisper (MIT) are downloaded separately with their licences, and their source is published in the
[componentes](https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes) release. The DCP-o-matic
Player Patcher plugin is GPL 2.0 or later, with its source published with each release. The apps do not
collect personal data; downloads and update checks go to GitHub, under its privacy policy.

## Terms of use and trademarks

The apps are free and provided as is, without warranty of any kind, express or implied; you use them at your
own risk. Reports, validations and certificates produced by the apps are supporting technical checks: they
do not replace the destination platform's QC, the deliverer's own review or certifications required by
regulation, and the final check of each delivery is the responsibility of whoever makes it. The rights to
the films, discs and files you process belong to their owners: use the apps only with material you have the
right to use.

DaVinci Resolve is a trademark of Blackmagic Design; Premiere Pro, of Adobe; Final Cut Pro, Mac, macOS and
ProRes, of Apple; Avid and Media Composer, of Avid Technology; DVD, Netflix, Dolby and the other company,
product and format names mentioned belong to their owners and appear only to say what the apps work with.
The apps are independent projects, not affiliated with, certified or endorsed by those owners or by the
DCP-o-matic project.
