# DCP Validator

**Tests a finished DCP with more than 40 checks and writes a PDF report.**

*macOS 13 (Ventura) or later · Apple silicon Mac*

Point it at a DCP folder and it checks integrity, digital signature, XML schemas, JPEG 2000 frame
by frame, sound, subtitles, accessibility (sign language, audio description, closed captions) and
ISDCF naming. The report comes out as PDF and, if you want, also HTML and JSON. The official
SMPTE/Interop schemas are inside the app, and FFmpeg is downloaded by itself on first launch.

The window and the report can each be in Portuguese or English, independently (for example, the
window in Portuguese and the report in English for a foreign distributor).

---

## Install

1. Open the `.dmg` and drag **DCP Validator** into the **Applications** folder. If a version is
   already there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature: go
   to **System Settings → Privacy & Security** and click **Open Anyway**. On macOS 14 or earlier,
   just right-click the app → **Open** → **Open**. After that it opens normally.

   Or, once and for all, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/DCP Validator.app"
   ```

## Updates

The app looks for a new version once a day. When it finds one, it shows what changed and asks
whether to install it; it updates itself and opens again. To check right away: menu
**DCP Validator → Check for Updates…**. To turn automatic checking on or off:
**DCP Validator → Settings…** (⌘,).

---

## How to use

1. On the **Analyse DCP** page, drag the DCP folder (with the `ASSETMAP`, the PKL and the `.mxf`
   files) onto the dashed card, or click it (⌘O). You can also drop the folder on the Dock icon.
2. **Save in** empty = the report goes **next to** each DCP folder, never inside it.
3. Choose the **Preset** (or the tests and formats) and click **Generate report** (⌘↩).

The file name carries the result:
`<DCP name> - DCP Validator (Passed).pdf` (or *With warnings* / *With errors*). In Portuguese:
*(Aprovado)*, *(Com avisos)*, *(Com erros)*.

Every option in the window has an **ⓘ** next to it: hover over it for an explanation. The window
language is in **Settings…** (⌘,); the report language in **Report → Report language**.

How long it takes: with everything on, practically **the time it takes to read the whole DCP from
disk** (a 2 h 4K feature, some 100 GB, about 3 minutes on a ~500 MB/s RAID). With *Hashes: small files
only* (or on a VF), about 1 minute for the same film.

## The tests

Each test result is **OK**, **Warning**, **Error**, **Bv2.1** (a SMPTE-RDD-52 Bv2.1 profile
rule), **N/A** (does not apply) or **Skipped**. The report is *Passed*, *With warnings* or *With
errors* by the worst result. **Recommendations** are listed separately and do not change the result.

| Group | Tests |
|---|---|
| Integrity | package files (missing, empty, extra, no VOLINDEX), size against the PKL, **SHA-1 hash** of every file against the PKL and CPL, CPL × PKL |
| Authenticity | **digital signature** of the CPL and PKL (digest and RSA), certificate chain, validity, dnQualifier, **KDM** (see below) |
| Conformance | official **XML schema (XSD)**, XML format, **JPEG 2000** — header of every frame by the DCI rules (profile, tile, 12 bits, CPRL, levels, code-blocks, precincts, POC, TLM, tile-parts), frame decoding, bitrate against 250 Mbit/s, **audio buffers**, sound format, **what DCP-o-matic will say** (see below) |
| Composition | CPL structure, durations and entry points, frame rate, markers (FFOC/LFOC/FFEC/FFMC), Bv2.1 metadata, **metadata extensions** from the ISDCF registry (RDD 52 profile, IAB profile, sign language, D-BOX, Dolby EDR, EPIQ) and **DCI HDR**, RFC 5646 languages, encryption |
| Picture | DCI container size, 3D, HDR (ST 2084), **black bars in the picture** (informative) |
| Sound | declared × active channels, MCA labels CPL × MXF, **position of each channel** per ISDCF Doc 4 / RDD 52, even channel count (max. 16), MCA only in SMPTE, levels and clipping, loudness (informative), **channel content** (informative) |
| Subtitles | subtitles in every reel, language, Bv2.1 timing (start ≥ 4 s, ≥ 15 frames, gap ≥ 2 frames, nothing outside the reel), lines and characters, **position on screen** (outside the image, on the black bar, stuck to the edge, small font), size (CC ≤ 256 KB), fonts and images, **characters present in the font** |
| Accessibility | audio description (VI-N) with narration, HI track, **sign language (SLVS)** on channel 15 (480×640, 24 fps, VP9 4:2:0, 2 s blocks) |
| Name | ISDCF naming convention and **name × content** (resolution, aspect, audio, languages, CCAP, 3D, standard, OV/VF) |

Two tests measure the content and are **informative**: they never change the result, because what they
point out may be a choice of the film.

- **Black bars in the picture**: measures the part of the frame that really has picture and compares it with
  the aspect ratio in the name and the active area in the CPL (for example, a name with “F” and a 2.39:1
  picture). It also points out bars on all four sides and an off-center picture.
- **Channel content**: channels with the same sound, L and R with inverted phase, high-pitched sound in the
  LFE and sound in the voice range in L and R instead of the center.

The **Choose tests…** button turns tests on and off one by one.

**Standards checked:** SMPTE ST 429-2/-7/-8/-9/-16 (SMPTE DCP), SMPTE RDD 52:2020 (Bv2.1 profile,
incorporating ISDCF Doc 4 and Doc 13), ISDCF Doc 4 (16-channel map), the ISDCF CPL extensions
registry, DCI HDR Addendum 1.2.1, ISDCF naming and Interop. The **Completo** preset already turns
on everything these standards ask for; **Máximo** only adds decoding every frame. Not checked: the
sound descriptor's ChannelAssignment UL and the contents of IAB/Atmos streams.

## Window options

At the top, the **Preset** switches everything at once: *Completo* (recommended for checking a
delivery), *Rápido* (under a minute, without reading the whole DCP), *Máximo* (decodes every frame)
and *Só VF*. Changing any option makes it *Custom*. The ones marked ★ come with the app; *Save…*
stores your own (test options only, never folder or language). Everything is remembered.

**Tests card**

- **Hashes**: all files, small files only (XML, subtitles, fonts) or no check.
- **Disk**: RAID/SSD reads two files at a time; a plain or USB delivery drive, one at a time.
- **XML**: signatures and certificates; XSD schemas.
- **JPEG 2000**: header of every frame even without hashes; decode a sample (30 to 500 frames per
  reel), every frame or none.
- **Bv2.1**: *Require* (default), *Report only* (shown, but does not change the result — for
  festivals and venues that don't ask for Bv2.1) or *Ignore*.
- **Bitrate**: warn above 230 Mbit/s.
- **Picture**: thumbnails (3 to 12 per reel), also at the markers, with the subtitle drawn on top.
- **Sound**: channel levels and activity; loudness.
- **Sign language**: look on channel 15 and how many frames to show.
- **Subtitles**: fonts and characters.

**Report section**

- Formats (PDF, HTML, JSON), result in the file name and replacing the previous report.
- **PDF theme**: *Light* (for printing) or *Dark* (for reading on screen). The HTML follows the
  Mac's or the browser's light/dark mode.
- *Problems only*: the table shows only errors and warnings. *Description of each test*: the
  explanation under each name (by default it goes in a list at the end).
- **Sections**: turns each part of the report on and off; *Essentials only* keeps the basics.
- **Checked by** and **Comment**: shown in the general information.
- **Report language**: *Português* or *English* — for the PDF, HTML, JSON and the file name.
  Generating in another language does not delete the report in the previous one.

**After finishing section**

- Open the report, show in Finder, macOS notification and sound.
- Keep the Mac awake during the analysis.
- Batch summary as a spreadsheet (CSV), when the folder has several DCPs.
- **Watched folder**: with it on and the window open, every new DCP that finishes copying into
  that folder is analysed by itself.

## Shortcuts

- ⌘O chooses the DCP folder, ⌘↩ generates the report (or compares, or verifies the copy, depending on the page), ⌘. cancels,
  ⇧⌘O opens the last report, ⌘1/⌘2/⌘3 switch pages.
- **File → Open Recent** and the *DCP folder* field bring back the last folders analysed.
- While it works, the Dock icon shows the percentage; with the app in the background, a “✓” says
  it finished.
- **Compare reports** (⌘2): choose the JSON report from before and from after a fix; you get an
  HTML with only what changed. To get the JSON, turn on *JSON* in Report → Formats.

## Verify the copy on the delivery drive

On the **Verify copy** page (⌘3), choose the **original** folder and the **copy** and click **Verify** (⌘↩).
The app reads both sides in full, compares them byte by byte and writes a **PDF receipt** with the hash of
each file, next to the original folder (or in *Save to*). It only reads: nothing changes in either folder.

- You can **drag** the folders: drop each one on its own field or, outside the fields, first the original
  and then the copy.
- For the copy you can choose the **whole drive**: the app uses the folder with the same name inside it.
- The result is *Identical*, *Different* (with the list of what is missing, extra or changed) or *Identical,
  with a note*, when the copy is right but the original itself no longer matches the hash in the PKL.
- **Shortcuts (links)** are not followed: if a folder is only a shortcut, or if the file in the copy is a
  shortcut to the original itself, the result is *Not fully verified*. A missing empty folder is only mentioned.
- **Before verifying, eject the drive and plug it in again.** Right after copying, the Mac may answer with
  what is still in memory, not with what was written to the disk.
- The receipt shows only the names of the folders and disks, not the full path.

## VF (version file)

A VF only carries what changed — usually subtitles, sometimes new sound — and uses an OV's picture
and sound. By the standards, a VF's name and CPL describe the **whole composition**. So:

- The app **finds the OV by itself** in the folders next to the VF (and one level down). If it is
  somewhere else, point to it in the **OV (for VF)** field. Once found, what lives in the OV is
  tested as part of the VF, and the report says which OV was used.
- With the OV, it also checks that each VF track's **hash** matches the OV's PKL and that both use
  the **same standard** (SMPTE × Interop).
- Without the OV, whatever depends on it shows as “in the OV, which was not found” — never as an
  error. With the **Só VF** preset, those tests leave the table.
- In a batch with several VFs of the same OV, the OV is read **only once**.

## Several DCPs at once

When you point to a folder with several DCPs, the app shows the list and asks:

- **One report per DCP** — each with its own PDF, next to each DCP folder.
- **A single report with every DCP** — it starts with the **batch summary** (worst result, how
  many passed, with warnings and with errors, with a link to each) and then has each DCP's full
  report, each on a new page. Name: `DCP Validator batch report <date time> (Passed).pdf`.

## What to fix

When there is an error or a warning, the report starts with **What to fix (and how)**: each problem, from
most to least serious, with the fix in simple language, ready to send to whoever made the DCP. Below it,
**Worth checking** lists what the informative tests found. In a DCP with nothing to point out, this part
does not appear. You can turn it off in Report → Sections.

## What else is in the report

- Composition: IDs, duration in TC and frames, reels, tracks, markers, decoded ISDCF name.
- Picture: J2K code stream parameters, frame-by-frame bitrate with a chart and thumbnails with the
  subtitle drawn on top.
- Sound: channel map, peak/RMS, loudness and an activity map of each channel across the film.
- Subtitles: fonts, first and last subtitle, frames with the subtitle on the picture.
- Sign language: where the interpreter appears (timeline) and a few frames.
- Integrity: hash table, signatures, certificates and schema validation.
- File list and folder snapshot.

Encrypted DCPs work: whatever needs a KDM shows as *N/A*, and the rest is tested normally.

## KDM

Point to the KDM in the **KDM** field (the `.xml`, or a folder with several), drop it on the app
icon or leave it inside the DCP folder, where it is picked up automatically. The **Key (KDM)** test
says:

- whether it is **for this CPL** (in a batch, KDMs for other DCPs are only mentioned);
- whether it carries the **key for every encrypted track**, with the right type;
- the **validity window**: valid now (and for how long), not started yet or expired;
- whether the **signature** checks out and whether the ContentAuthenticator belongs to a
  certificate that signs the CPL (if not, the cinema may reject it);
- **which device** it was made for (the target certificate name) and the forensic marking.

The keys themselves are encrypted for the cinema's device, so nobody else can open them.

## What DCP-o-matic will say

If DCP-o-matic 2 is installed on the Mac, the app runs its verifier (libdcp, which many
distributors use) and shows its verdict in the **What DCP-o-matic will say** test. It takes a second
or two, because it runs without hashes and without reading the frames (DCP Validator already checks
both). It points out:

- the **known false alarms**, such as “more than 32 characters” in a closed caption when the text
  has italics (a libdcp counting bug);
- where DCP Validator uses **a different criterion**, such as a closed caption without LoadFont (it
  plays normally, but DCP-o-matic marks it as an error).

It helps you answer when a client or lab sends you DCP-o-matic's report.

## Command line

```
"/Applications/DCP Validator.app/Contents/MacOS/DCP Validator" --cli "/path/to/DCP"
```

Accepts several folders (or a folder with several DCPs). Main options: `-o <folder>`, `--html`,
`--json`, `--csv`, `--relatorio-unico` (single report), `--vf`, `--ov <folder>`, `--kdm <file or folder>`,
`--hash rapido|nao`, `--disco hd`, `--decodificar todos|nao`, `--amostra N`,
`--bv21 informar|ignorar`, `--so-problemas`, `--pdf-escuro`, `--idioma en`,
`--conferido-por "Name"`, `--pular <IDs>`, `--comparar BEFORE.json AFTER.json`, `--conferir-copia ORIGINAL COPY`,
`--listar-testes`, `--ajuda`. The exit code is 1 if any DCP has an error
or if the copy is different.

## Where files are kept

What the app keeps is in **Documents/DCP Validator**, easy to find, change or delete:

- **Presets:** your own test presets, one .json file each. You can copy them to another Mac or delete them in the Finder (the app reads the folder when it opens).

Downloaded programs (FFmpeg) are kept in `~/Library/Application Support/Onda Apps/Componentes`, because they serve all the Onda Apps. **Settings › Files** shows or deletes those folders.

If you had presets in an earlier version, the app moves them to the new folder by itself. The first time it uses Documents, macOS may ask for permission: click **Allow**.

## Requirements

- Mac with Apple silicon and macOS 13 (Ventura) or later.
- **On first launch**, the app downloads FFmpeg (only once, about 27 MB; needs internet).
  It goes into a folder shared by the Onda Apps, so the other apps find it too.

## Licences and privacy

The app is free software, under the GNU Affero General Public License version 3 or (at your option) any later version: you may use, study, modify and redistribute it under that licence. The source code of each version is published with it, at https://github.com/guidelamuta/onda-apps-releases/releases ("…-source.zip" file), and the licence text is in **Help → Licences**.

The app includes third-party software, each under its own licence; the list and full texts are in **Help → Licences**. FFmpeg is downloaded separately on first launch, with its licence folder; its source code is published at https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes.

The XML schemas (XSD) used to validate packages are those published by SMPTE and for Interop, redistributed unmodified.

The app does not collect or send personal data or your files. It only goes online to check for updates and download components from GitHub.

## Terms of use and trademarks

The app is free and provided as is, without warranty of any kind, express or implied; you use it at your
own risk. The reports and checks it produces are technical support: they do not replace the destination
platform's QC or the deliverer's own review, and the final check of each delivery is the responsibility of
whoever makes it. Use the app only with material you have the right to use.

The company, product and format names mentioned in this guide and in the app belong to their owners and
appear only to say what the app works with. The app is an independent project, not affiliated with,
certified or endorsed by those owners.

## Support

Like the app? You can support its development with a coffee: https://buymeacoffee.com/guidelamuta (also in **Help → Support with a coffee**). It is optional: the app is and stays free.
