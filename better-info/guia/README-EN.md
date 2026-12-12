# BetterInfo

**The technical sheet of any media file, the way finishing people read it.**

*macOS 13 or newer · Apple Silicon Mac*

BetterInfo reads video, audio, subtitles and packages (DCP and IMF) with MediaInfoLib and shows what
matters in finishing in plain words: codec and profile (ProRes 422 HQ, H.265 Main 10…), resolution, exact
frame rate (23.976 = 24000/1001), scan, sampling, colour (Rec.709, Rec.2020 PQ…), HDR, timecode and reel,
the audio map channel by channel, and the subtitles. Underneath it all, the complete MediaInfo is still
there, field by field, along with the classic text to copy.

It also reads many files at once into a table, compares files side by side, checks them against a delivery
spec, measures loudness (EBU R128) and saves the report as PDF, HTML, CSV, JSON or text.

---

## Install

1. Open the `.dmg` and drag **BetterInfo** into the **Applications** folder. If a version is
   already there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature: go
   to **System Settings → Privacy & Security** and click **Open Anyway**. On macOS 14 or earlier,
   just right-click the app → **Open** → **Open**. After that it opens normally.

   Or, once and for all, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/BetterInfo.app"
   ```

To measure loudness (and show frames of MXF and MKV files), the app downloads the FFmpeg shared by the Onda
Apps the first time it needs it (once, about 27 MB). Reading the sheets needs nothing.

## Updates

BetterInfo checks for new versions by itself once a day and tells you when there is one. To check
right away, use **BetterInfo → Check for Updates…**. The version shows next to the name, at the top
of the window.

---

## How to use

Drag files or folders into the window or onto the Dock icon, or use **⌘O**. Folders are searched for media
files; a DCP or IMF folder is read through its CPL. The window has five pages in the sidebar (⌘1 to ⌘5),
in work order:

1. **Files:** the table, one file per row. **Columns** picks what shows (codec, resolution, fps, colour,
   timecode, audio, loudness…). Double-click opens the sheet; ⌘ and ⇧ pick several.
2. **Sheet:** one file in three views (⌥⌘1 to ⌥⌘3):
   - **Summary:** frames from the file, notes (variable frame rate, video without colour tags, audio
     shorter than the video, audio not at 48 kHz…) and the cards: File, Timecode, Video, HDR, Audio map,
     each audio track with its channels (L R C LFE Ls Rs), Subtitles, Chapters and Loudness.
   - **Tree:** every MediaInfo field, searchable. **Complete** shows every parameter. Right-click a field
     to copy its value or make a check rule from it.
   - **Text:** MediaInfo's classic text (and the JSON), to copy.
3. **Compare:** two or more files side by side (the ones picked in the table, or all), with the
   differences in orange. **Summary** compares the cards; **All fields**, the whole MediaInfo. **Only
   differences** hides what matches.
4. **Check:** checks the files against a spec (see below).
5. **Report:** saves the sheet as PDF or HTML and the data as CSV, JSON or text.

**Save report…** (⌘↩), at the bottom, saves the PDF from any page.

## Right-click in Finder

With the app in **Applications**, right-click a video (or a folder) in Finder and choose **Quick Actions →
Show in BetterInfo** (on some macOS versions it is under **Services**). If it isn't there, turn it on in
**System Settings → Keyboard → Keyboard Shortcuts → Services → Files and Folders**.

## Check

A spec is a list of rules on MediaInfo fields: "Video · Width equal to 1920", "Audio · SamplingRate equal
to 48000", "General · Loudness_Integrated between −24 and −22". Turn on **Check the files** and pick a preset:

- **★ ProRes 422 HQ 1080p 23,976**, **★ ProRes 4444**, **★ Web H.264 1080p**, **★ HDR10 UHD**,
  **★ XDCAM HD422 1080i 29,97**, **★ Som BWF 48 kHz / 24 bits**: what the format defines.
- **★ Loudness EBU R128 (−23 LUFS)** and **★ Loudness ATSC A/85 (−24 LKFS)**: measure loudness first.

Change, delete or add rules (or make them from the Tree) and click **Save…** to keep your own. When the
rules no longer match the chosen preset, it shows as **Custom**. Each rule is an **Error** or a **Warning**
and checks **every track**, **the first track** or **any track** of that kind.

The result shows on the Check page, in a table column, at the top of the Summary and in the report.

## Loudness

**Measure loudness** (⌘L, or the button on the Loudness card) measures integrated loudness (LUFS), loudness
range (LRA) and true peak (dBTP) of every audio track, per EBU R128 / ITU-R BS.1770. When the audio comes
as separate mono tracks (2 or 6), the app also measures the programme together, as stereo or 5.1
(L R C LFE Ls Rs); the check uses that measurement.

## From Terminal

The same app works without the window:

```
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --summary file.mov
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --json files…
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --csv folder/*.mxf > table.csv
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --check "ProRes 422 HQ 1080p 23,976" files…
```

It takes files and folders: a DCP or IMF folder is read through its CPL, as in the window; other folders are
searched for media files. `--text` gives MediaInfo's text (`--complete` with every field), `--lang en` prints in English. `--check`
takes a preset name or a `.json` file and exits with code 1 when any file has an error, for scripts.

## Where files are kept

- **Check presets:** `Documents/BetterInfo/Presets`, one `.json` file each (you can copy, send and edit
  them). **Open the folder**, on the Check page, opens it.
- **FFmpeg** (loudness): in the Onda Apps' shared folder, `~/Library/Application Support/Onda Apps/Componentes`.
  Settings shows and deletes it.
- Reports and exports go wherever you choose (or to the output folder in Settings).

## Requirements

- macOS 13 or newer, Apple Silicon Mac.
- Internet only for updates and to download FFmpeg the first time you measure loudness.

## Licences and privacy

The app is free software, under the GNU Affero General Public License version 3 or (at your option) any later
version: you may use, study, modify and redistribute it under the terms of that licence. The source code of
each version is published with it, at https://github.com/guidelamuta/onda-apps-releases/releases (the
"…-source.zip" file), and the licence text is in **Help → Licences**.

Reading is done by MediaInfoLib (MediaArea.net SARL, BSD 2-Clause licence) and ZenLib (zlib licence),
built into the app. BetterInfo collects and sends no data: files are read only on your Mac. It only goes
online to check for updates and to download FFmpeg (from GitHub). The component licences are in
**Help → Licences**.

## Terms of use and trademarks

The app is free and provided as is, without warranty of any kind, express or implied; you use it at your own
risk. Use the app only with material you have the right to use.

MediaInfo is a trademark of MediaArea.net SARL. BetterInfo is an independent program that uses MediaInfoLib;
it is not made, endorsed or maintained by MediaArea. ProRes is a trademark of Apple; Dolby, of Dolby
Laboratories.

## Support

Like the app? You can support its development with a coffee: https://buymeacoffee.com/guidelamuta (also in **Help → Support with a coffee**). It's optional: the app is and stays free.
