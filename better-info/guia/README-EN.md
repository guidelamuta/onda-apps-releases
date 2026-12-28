# BetterInfo

**The technical sheet of any media file, the way finishing people read it.**

*macOS 13 or newer · Apple Silicon Mac*

BetterInfo reads video, audio, subtitles and packages (DCP and IMF) with MediaInfoLib and shows what
matters in finishing in plain words: codec and profile (ProRes 422 HQ, H.265 Main 10…), resolution, exact
frame rate (23.976 = 24000/1001), scan, sampling, colour (Rec.709, Rec.2020 PQ…), HDR, timecode and reel,
the audio map channel by channel, and the subtitles. Underneath it all, the complete MediaInfo is still
there, field by field, along with the classic text to copy.

It also reads many files at once into a table, treats an image sequence (DPX, EXR, TIFF…) as one item, compares files
side by side, measures loudness (EBU R128), calculates checksums and saves the report as PDF, HTML, CSV, JSON or text.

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
files; a DCP or IMF folder is read through its CPL, with the reels
joined: the Sheet shows the length of the programme and how many reels there are, and warns when they are not all
alike (Tree and Text show each file of the package). The window has four pages in the sidebar (⌘1 to ⌘4),
in work order:

1. **Files:** the table, one file per row. **Columns** picks what shows (codec, resolution, fps, colour,
   timecode, audio, loudness…). Double-click opens the sheet; ⌘ and ⇧ pick several.
   Click a column title to **sort** (another click reverses it, the third goes back to the order the files
   were added). The **filter** shows only the files that have every word, in the name or in the sheet:
   `prores 25 fps`, `1920x1080`, `rec.709`. The total duration and size are shown below.
2. **Sheet:** one file in three views (⌥⌘1 to ⌥⌘3):
   - **Summary:** frames from the file, notes (variable frame rate, video without colour tags, audio
     shorter than the video, audio not at 48 kHz…) and the cards: File, Timecode, Video, HDR, Audio map,
     each audio track with its channels (L R C LFE Ls Rs), Subtitles, Chapters and Loudness.
     The **Fields** menu picks the lines the cards show (the report follows the same choice);
     right-click a line → **Hide this field**. **Back to default** shows everything again.
     Click one of the **frames** to see it large, with its timecode; ← and → go to the others.
     **Copy short summary** (⌥⌘C, also in the right-click menu of the Files list) copies the name and a line
     like “ProRes 422 HQ · 1920×1080 · 23.976p · PCM 5.1 · 00:00:03.003 · TC 01:00:00:00”, ready to paste
     in an e-mail or a spreadsheet; with several files selected, one line each.
   - **Tree:** every MediaInfo field, one section per track that opens and closes with a click
     (**Expand all** / **Collapse all**). The search filters and highlights. **Complete** shows every
     parameter. Right-click a field to copy its value.
   - **Text:** MediaInfo's classic text, one section per track, to copy whole, by section or as JSON.
3. **Compare:** two or more files side by side (the ones picked in the table, or all), with the
   differences in orange. **Summary** compares the cards; **All fields**, the whole MediaInfo. **Only
   differences** hides what matches.
4. **Report:** saves the sheet as PDF or HTML and the data as CSV, JSON or text.

**Save report…** (⌘↩), at the bottom, saves the PDF from any page.

## Image sequences

A folder of numbered frames (DPX, EXR, TIFF, JPEG 2000, PNG or JPEG) comes in as **a single row**, named
`scene_[0086400-0086423].dpx`: size and duration of the whole sequence, and a warning with the numbers **missing** in the
middle and with empty frames (0 bytes). Five numbered images are enough (12 for PNG and JPEG, so photos are not mistaken
for one). An image opened alone is still an image.

- **Frame rate:** when the files tell it, theirs is used. When they don't, choose it on the Sheet (or by right-clicking
  the list, for several at once); the last choice is used for the next ones. The duration counts only the frames that exist.
- **Timecode:** shown when it is written in the DPX or EXR frames. Missing frames count in the timecode of frames and black.
- **Separate the images**, on the Sheet, puts each image on its own row, for when they are not frames of a film.
- Tree and Text show the first frame.

## Right-click in Finder

With the app in **Applications**, right-click a video (or a folder) in Finder and choose **Quick Actions →
Show in BetterInfo** (on some macOS versions it is under **Services**). If it isn't there, turn it on in
**System Settings → Keyboard → Keyboard Shortcuts → Services → Files and Folders**.


## Loudness

**Measure loudness** (⌘L, or the button on the Loudness card) measures integrated loudness (LUFS), loudness
range (LRA) and true peak (dBTP) of every audio track, per EBU R128 / ITU-R BS.1770. When the audio comes
as separate mono tracks (2 or 6), the app also measures the programme together, as stereo or 5.1
(L R C LFE Ls Rs).

## Black and silence

**Find black and silence** (⌘B, or **Analyse** on the Black and silence card) runs the file through FFmpeg
and shows, in the file's own timecode:
- **Picture in** and **Picture out**: the first and last frame with picture (after the black at the head and
  before the black at the tail). A leftover frame before or after the black counts as picture;
- **Black inside**: black frames inside the programme, from 1 frame (⚠︎). Only a frame with nothing lit counts as black:
  a title, a logo, credits, a dark scene or a burnt-in timecode is picture;
- **Silence**: stretches with every track below −60 dBFS for half a second or more;
- **Picture area**: the size of the picture without the black bars, like “1920 × 804 · 2.39:1”, and the width of each
  bar. If the film changes format midway, the other size is shown too.

If the file ends before the length it declares (a cut copy or a damaged file), **Partial analysis** appears, with the point
it was read up to. Loudness warns the same way.

The result goes into the report (PDF, HTML, JSON) and can be a column of the table and the CSV.

## Checksum

**Calculate checksum** (⇧⌘K, or **Calculate** on the Checksum card) reads the whole file and gives its **MD5** and
**SHA-256**: two identical copies have the same codes. In **Compare**, the **Calculate checksum** button tells whether the
files' content is identical. The codes go into the report and can be columns of the table and the CSV. For an image
sequence they cover all the frames together, in order. For DCP and IMF, open the package's MXF files.

## Saved measurements

Loudness and black and silence are kept: open the same file again and the result is already there, with the date
it was measured. Moving the file to another folder loses nothing; if it is saved again or renamed, measure it once more.
To read again a file that changed and is already in the list, open it again.
The checksum is kept too, but only for the file in that place: a copy in another folder or disk is always read.

## From Terminal

The same app works without the window:

```
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --summary file.mov
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --json files…
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --csv folder/*.mxf > table.csv
```

It takes files and folders: a DCP or IMF folder is read through its CPL, as in the window; other folders are
searched for media files. `--text` gives MediaInfo's text (`--complete` with every field), `--lang en` prints in English.

## Where files are kept

- **FFmpeg** (loudness): in the Onda Apps' shared folder, `~/Library/Application Support/Onda Apps/Componentes`.
  Settings shows and deletes it.
- **Measurements:** in `Documents/BetterInfo/Measurements`, one small file per media file. Delete them whenever you like.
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
