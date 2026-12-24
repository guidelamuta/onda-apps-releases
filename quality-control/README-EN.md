<img src="../assets/quality-control-icone.png" width="96" align="right" alt="">

# QC Validator


**Checks film and TV deliveries, flags errors and attention points and produces the report and the validation certificate as PDF.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![QC Validator](../assets/quality-control.png)

## Features

- Drop the delivery folder: the app recognises the master, versions, DCPs, sound and subtitles and compares everything with the master
- Format, picture and sound measured on every file: duration, frame rate, TC, colour, black, freeze, flash frames, loudness, true peak, phase
- Comparison with the master: frames added or missing, different picture, burned-in subtitles, sync, gain and channels
- DCP colour against the master: XYZ conversion, levels and gamma
- Burned-in subtitles outside the safe area, and masters that look upscaled from a lower resolution
- Speech and accessibility: subtitle sync against the speech (drift and shifted stretches), forced subtitles against speech and on-screen text in another language, audio description with narration only, and interlacing read from the picture
- Speech, credits and visual risk: dialogue against music and effects, lip sync, credits against the official list, and a flash pre-check for photosensitive epilepsy (not a replacement for the official report)
- HDR, Atmos and IMF: HDR10 metadata, Dolby Vision XML, Atmos (ADM BWF and DAMF) and IMF packages with hashes, durations and languages, with the picture and sound inside measured (Atmos as IAB is not read)
- Derived versions: textless frame by frame, 24↔25 fps versions (duration, pitch and SRT), 2.0 against the downmixed 5.1, DCP subtitles against the SRTs, stems against the printmaster (null test), and the sync pop in reels
- Rounds: compares the fixed delivery with the previous analysis (fixed, not fixed, new) and checks the grid of expected versions (language × format)
- Corrected copies that never touch the original: loudness (gain only), levels and gamut, pixel aspect and field order
- More formats and checks: EBU STL, SCC and TTML subtitles, embedded closed captions, TV MXF (XDCAM and AS-11), KDM, burned-in TC and watermark, slate, bars and tone, cadence, gamut and stuck pixel
- Deliveries in series: the client's spreadsheet, house rules, the destination's file policy, a delivery queue and a watched folder
- Read document: proposes the preset values from the specification or tender, with the page and sentence they came from
- No rigid standard: you decide on each finding (fix, tell the client or intentional) until the delivery is validated
- Player with real timecode: each finding opens at the right TC, and the M key adds notes with the frame; A/B wipe against the master, with DCP, MXF and image sequences too
- ASC MHL of the delivery, a ready-made message for the vendor or client, and a history of the errors that come up most (only on your Mac)
- Error report (PDF, HTML, CSV, JSON/XML and DaVinci Resolve markers) and a verifiable validation certificate, with your company's name and logo; digital signing of the PDF and export to QCTools

## Download and install

- **Download:** [version 2026.12.24-3 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/s-quality-control-v2026.12.24-3/quality-control-2026.12.24-3.dmg) · [release page](https://github.com/guidelamuta/onda-apps-releases/releases/tag/s-quality-control-v2026.12.24-3)
- **Requirements:** Apple silicon Mac · macOS 13 (Ventura) or later
- **First launch:** the app is not verified by Apple: on macOS 15 or later, try to open it and then go to *System Settings → Privacy & Security → Open Anyway*; on macOS 14 or earlier, right-click → *Open*. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/QC Validator.app"`. [Step by step](../README-EN.md#install)
- **Updates:** automatic, from the app menu → *Check for Updates…*
- **Support:** like the app? [A coffee via Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — optional, the app stays free
- **Terms:** free and provided as is, without warranty; reports are supporting checks and the trademarks mentioned belong to their owners. [Terms of use and trademarks](../README-EN.md#terms-of-use-and-trademarks)

The `.dmg` contains the app, the Applications shortcut, the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.
`appcast.xml` in this folder is the feed the app checks for updates.
