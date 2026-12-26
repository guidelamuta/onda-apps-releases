# DVD Digitizer

**Digitizes and archives DVDs: MP4 for viewing or a ProRes/FFV1 master, with NTSC/PAL and 3:2 detected automatically.**

*macOS 14 (Sonoma) or later · Apple silicon Mac · optional engines: macOS 15*

For home-made or unencrypted DVDs. It makes MP4s for everyday viewing, or a remastered archive
master (ProRes or FFV1) with the disc's original stream, checksums and a record of everything that
was done. It detects NTSC or PAL and the real kind of picture (3:2 film, interlaced video,
progressive or mixed) by itself and picks the right treatment for each.

---

## Install

1. Open the `.dmg` and drag **DVD Digitizer** into the **Applications** folder. If a version is
   already there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature: go
   to **System Settings → Privacy & Security** and click **Open Anyway**. On macOS 14 or earlier,
   just right-click the app → **Open** → **Open**. After that it opens normally.

   Or, once and for all, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/DVD Digitizer.app"
   ```

## Updates

The app looks for a new version once a day. When it finds one, it shows what changed and asks
whether to install it; it updates itself and opens again. To check right away: menu
**DVD Digitizer → Check for Updates…**. To turn automatic checking on or off:
**DVD Digitizer → Settings…** (⌘,).

---

## How to use

1. Put the DVD in the drive: it shows up in the sidebar by itself, one page per disc. You can also
   drag a VIDEO_TS folder onto the window or the Dock icon, or use **File → Open VIDEO_TS Folder**
   (⌘O). The first time, macOS asks whether the app may access the DVD. The drive's tray opens and
   closes with the **Open** and **Close** buttons at the bottom of the sidebar (or ⌘E and ⇧⌘E): with
   a disc inside, Open ejects it. **.iso** disc images (and .img, .cdr, .udf) open too (⌘O, drag and drop or Open With):
   the app mounts the image read-only, hidden from the Finder, and unmounts it when it quits. A
   saved queue with a disc from an image mounts the image again when the app opens.
2. Pick the title on the left and click **Analyze** (⌘R). The analysis says what kind of picture it is.
3. Choose the **Preset** (for example **Archive master**, ⌥⌘1) and click **Convert** (⌘↩), or
   **Add to Queue** (⌘K) to convert several titles and discs in one go.

Every option has an **ⓘ** explaining what it is for, and the advanced ones are collapsed. While it
works, the Dock icon shows the percentage.

## Preview: before and after

**Preview** (⌘Y) converts 10 s with the current settings and opens a window with a **curtain**: the
disc on the left, the result on the right. Drag the curtain to compare. The ‹ › buttons (or the arrow
keys) step one frame, and space plays and pauses. The **Start** field picks where the preview begins
(title time), and the ±10 s buttons move through the film; **Preview Here** converts from there, and
**Preview Again** redoes the same 10 s with the current settings.

### Stretches with lines

If lines are left at some moment (eyes, hair, moving edges), stop on that frame and click **Mark
Lines Here** (M). Every frame around it is rebuilt by QTGMC and cleaned, in the next preview and in
the conversion. Marks can also be typed in **Picture → Marked stretches**, with the time where you
saw the lines in a file already converted. They are kept per disc and title. A file already
converted is not patched: the mark applies to the next conversion. Needs the QTGMC engine.

## Presets

In the title header (and in the **View** menu, ⌥⌘1 to ⌥⌘9), in three groups. Presets that need an
engine that is not installed are greyed out.

| Preset | For |
|---|---|
| **Archive master** | ProRes 422 HQ at the DVD's resolution, original audio, subtitles, original stream and MP4 copy. |
| **Lossless archive (FFV1)** | The same set in FFV1 (MKV), with no loss at all: the film-archive standard. |
| **Remastered 1080p master** | Natural AI upscale in ProRes 422 HQ, original audio, original stream and MP4 copy. |
| **Best quality MP4** | High H.264, square pixels, every audio track in AAC. |
| **For editing (ProRes 422)** | Square pixels and PCM audio: cuts on any frame in Premiere, Resolve or Final Cut. |
| **Small and quick** | H.265 on the Mac's media engine, small file. |
| **1080p · Apple SR (natural)** | Apple super resolution, 50% AI detail, with fine film grain: the most natural. |
| **1080p · Real-ESRGAN general** | 45% AI detail, 20% denoise, with fine film grain. |
| **1080p · max detail (x4plus)** | 35% AI detail; about 1.5 frames/s (hours per feature). |
| **1080p · classic (Lanczos, no AI)** | Classic enlargement: nothing invented. |

The upscale values were measured on DVD film (a close-up face, foliage and a landscape): the point
where the gain in detail is visible (about 1.3–1.4× a Lanczos enlargement) without losing faithfulness
to the disc, with grain close to the original and no extra flicker. At 100%, every model made skin
look waxy and texture look plastic.

## What it detects

The analysis (whole title, or 24 stretches of 10 s in Fast mode) measures every frame:

1. **3:2 cadence**: a repeated field every 5 means pulldown, i.e. 24p film inside 29.97i video.
2. **Intra vs. inter**: if both fields of a frame are the same instant, the picture is
   progressive, even if it looks "combed".
3. **Shifted fields**: PAL 2:2 stored one field off.
4. **Whole-frame repeats**: 15 fps animation, slideshows.
5. **Field order** (TFF/BFF).

| Content | Output |
|---|---|
| Film with 3:2 pulldown (NTSC) | Inverse telecine → 23.976p |
| Progressive film with pulldown flags only (NTSC) | Original frames → 23.976p |
| Interlaced video NTSC / PAL | Deinterlaced at double rate → 59.94p / 50p |
| Progressive | No processing (29.97 / 25) |
| Field-shifted progressive (PAL) | Fields matched → 25p |
| Mixed (film, video and progressive) | Hybrid: each stretch its own way → 59.94p / 50p |

The mode can be changed by hand in the **Picture** card.

**Full or fast analysis.** *Full title* measures every frame and shows a timeline with the film,
video and progressive stretches (hover to see each point); it takes about 2 min per 20 min of
video, the speed of the drive. *Fast (24 × 10 s)* takes ~25 s. Only the full analysis allows the
hybrid mode.

## File names

By default the name says what is inside, in the style of DCP names: fields separated by `_`, in
capitals, with no spaces or accents, and the date at the end. Example:

`OSalDaTerra_T01_NTSC-IVTC-2398p_VFM-QTGMC_1080-169-ASR50G_H264_PT20-EN20-AC3_SUB-PT-EN_20261127.mp4`

| Field | What it says |
|---|---|
| `OSalDaTerra` | Disc name. |
| `T01` | Title; `T01-C05-08` when only some chapters are converted. |
| `NTSC-IVTC-2398p` | Disc standard, what was done (`IVTC` film rebuilt, `DEINT` deinterlaced, `HYBRID` stretch by stretch, `FM` field matching only, `ASIS` no processing) and the output frame rate. |
| `VFM-QTGMC` | Engine: `VFM-QTGMC`, `QTGMC`, `BWDIF` or `FIELDMATCH`. |
| `1080-169-ASR50G` | Lines and aspect (`480ANA` = 720 wide with the anamorphic flag). When upscaled: `ASR` Apple super resolution, `RESR` Real-ESRGAN general, `X4P` x4plus, with the AI detail in %, `D` the denoise in % and `G` the film grain; or `LANCZOS`. |
| `H264` | Video codec: `H264`, `H265`, `PRORESHQ`, `PRORES422` or `FFV1`. |
| `PT20-EN20-AC3` | Audio: language and channels (`51`, `20`), then the format (`AC3`, `DTS`, `PCM`, `AAC`, `ALAC`). |
| `SUB-PT-EN` | Extracted subtitles (`BURN-PT` when burned in). |
| `20261127` | Conversion date. |

The access copy has its own name (with `H264`, square pixels and `AAC`); the other files of the set
use the master's name. **Output › File names** can be set to **Simple (disc and title)**, the older
form; the name the conversion will make is shown right below.

## Archive master

The **Archive master** preset makes a complete set to keep:

| File | What it is |
|---|---|
| `… .mov` | **ProRes 422 HQ master** (10-bit 4:2:2): remastered picture at the DVD's native resolution, with the aspect flagged. Original audio, text subtitles and chapters. |
| `… .mp4` | **Access copy** in H.264, made in the same pass as the master. |
| `… .original.mpg` | **Original DVD stream**, a bit-exact copy of the title, for future re-processing. |
| `… .PT-51.ac3` … | **Separate audio files** (the tracks with "Separate" on in Audio and subtitles): each track in a file of its own. |
| `… .xx.srt` / `… .idx/.sub` | Subtitles as text (read by macOS text recognition) and the original bitmaps (VobSub). |
| `… .record.json` | **Record**: disc, title, chapters, analysis, what was done, quality check and tool versions. |
| `… .sha256` | **Checksums** of every file. To verify years later: `shasum -a 256 -c "file.sha256"`. |

- **Codec**: *ProRes 422 HQ* (the post-production standard; ~33 GB for a 1h30 feature at
  23.976p), *ProRes 422* (about 2/3 the size) or *FFV1 in MKV* (mathematically lossless, the
  format film archives use).
- **Audio**: *Original from the disc* (the AC-3/DTS without re-encoding), *PCM 24-bit* or *AAC*.
- The **Archive** section shows the estimated size of each file and the free space in the output folder.
- **Access copy volume**: *As on the disc*, *TV (−23 LUFS)* or *Web and phones (−16 LUFS)*. The app
  measures each whole track and applies one gain, so the film keeps its dynamics, with a limiter on
  the peaks. The master keeps the disc's sound.

## Disc image (.iso)

**File → Save Disc Image (.iso)…** copies the whole DVD in the drive, sector by sector, with menus,
extras and the file system: the most faithful preservation copy, which opens in the app itself, in
VLC or in any DVD program. A `.sha256` comes beside it for checking later
(`shasum -a 256 -c "disc.iso.sha256"`). A scratched disc is read carefully, as in a conversion: what
stays unreadable becomes zeros, and those sectors are listed in a `… .unreadable.txt` beside it. If
almost nothing can be read (copy protection the Mac cannot open, or a badly damaged disc), or
if the tries on damaged parts pass 1 hour, the copy stops and no image is saved. It is offered only for a disc in the drive; a VIDEO_TS folder or an
image already are files.

## Black bars

**Remove black bars** (in Picture) measures the black bars at the top and bottom (a widescreen film
recorded in 4:3) or at the sides, and cuts them off without distorting the picture. It looks at the
whole title and keeps the narrowest bar, so no picture is ever cut. Dark scenes and fades don't count,
and a dark area on one side only (a night sky) is not taken for a bar. With no bars the picture stays
whole. With subtitles burned into the picture, or the disc's own subtitles inside an MKV, the bars stay
(the subtitles may sit in them). The record gives the final size. For an archive master that should keep
the disc's frame, leave it off.

## Camera angles

Discs with several angles (concerts, making-ofs) show each angle as a title of its own:
**Title 3 · angle 1**, **Title 3 · angle 2**. Each one converts only its own picture and sound, and the file name gets
`-A2`. The first time an angle is analysed or converted, the app reads the map of that angle's
pieces on the disc, which takes a few seconds more. If a scratch stops that read, the conversion
stops and says so, instead of coming out with a piece missing.

## Audio and subtitles

- **Audio**: each DVD track is shown on its own line, with the language read from the disc (for
  example "Portuguese · AC-3 5.1") and two switches: **In the file** (goes inside the video) and
  **Separate** (also comes out as a file of its own). They are chosen one by one: for example only
  Portuguese in the video and English only as a separate file. With nothing on in "In the file",
  the video has no sound.
- **What each format takes inside the video** (checked with macOS): with *Original* audio, MP4
  (H.264/H.265) cannot carry DTS or MPEG and MOV (ProRes) cannot carry DTS; there the **In the file**
  switch is greyed with the reason in its tooltip, and the track can still come out **Separate** (or use
  AAC/PCM). MKV (FFV1) takes everything. Subtitles go inside any format.
- **Subtitles** (DVD subtitles are pictures): each track on its own line, with three switches:
  - **In the file**: goes inside the video as a selectable text track (read by macOS text
    recognition); in MKV the original picture track goes in too.
  - **Separate**: comes out next to the video as `.srt` plus the original `.idx/.sub`.
  - **In the picture**: drawn into the picture itself, with the disc's colours. Only one at a time:
    turning on another turns off the previous one.
  Timings were checked against the disc, within less than 1 frame.
- **Closed captions (CC)**: many American NTSC DVDs carry captions for the deaf hidden inside the
  picture itself ("line 21"). The app looks for them when the disc opens and, when it finds them,
  shows a **Closed captions (CC)** line in the table. They already are text: **In the file** as a
  selectable track and **Separate** as `… .cc.srt`, with no text recognition. They cannot be burned
  in. They stay off until you turn them on. On discs that store the captions per group of pictures,
  the timing can be up to half a second early.
- **Forced subtitles**: the lines shown even with subtitles off (a sign, a line in another
  language). A track the disc marks as all forced shows as "English · forced" and comes out flagged
  so in MP4 and MKV (in MOV, only by the track's name), and its separate `.srt` ends in `.forced.srt`.
  With **Forced lines apart** on, when a normal track mixes in forced lines, they also come out as a
  track of their own, flagged forced, and as a `… .forced.srt`.
- **Review Subtitles** (in the footer after converting, or **File → Review Subtitles…**): shows each
  recognised subtitle beside the disc's original picture, so you can correct the text. The **Only
  likely misreadings** switch keeps just the suspicious ones. **Save** (⌘S) writes the `.srt`; the
  text first recognised is kept in `… .ocr.txt`. It applies to the separate `.srt`: text tracks inside
  the video do not change.
- **Separate**: the track comes out in a file of its own next to the video, aligned with the picture, in the chosen format: *Original* as `.ac3`, `.dts` or
  `.mp2` with no recompression (LPCM becomes 24-bit `.wav`), *PCM* as 24-bit `.wav`, *AAC* as
  `.m4a`. The name ends with the language and channels, e.g. `… .PT-51.ac3` and `… .EN-20.ac3`.
  They are included in the checksums and the record.

## Quality check

After each conversion the app scans every frame and counts **combed frames** and **duplicate
frames with motion around them** (a sign of judder). The list shows the time of each one, and
**Show Flagged Frames** opens them for a visual check. Fine horizontal textures (water, checks,
text) may cause false alarms. The file is only kept if the picture has the expected duration and
the same duration as the sound.

With [BetterInfo](https://github.com/guidelamuta/onda-apps-releases) installed, the footer also shows
**Show in BetterInfo**, which opens the full technical sheet of the converted file.

## Optional high-quality engines

Without them, the app uses FFmpeg. With them, the picture is better:

- **QTGMC**: the reference deinterlacer, with motion compensation. The app uses EEDI3 to rebuild the
  missing lines (clean diagonals, no staircase) and source matching, which keeps the disc's own lines
  in the output instead of redrawing them (measured: 41 → 44 dB fidelity).
- **Colour-only lines**: on film encoded as interlaced, each field keeps its own colour and fine
  colour stripes appear on dark and saturated areas; the app removes them without touching brightness.
- **Frames rescued by the cadence**: when field matching comes out combed but the surrounding 3:2
  pattern points to another, clean match, the app uses that one: the frame keeps all its detail
  instead of being rebuilt from one field.
- **No leftover interlacing (restoration)**: on film, besides rebuilding with QTGMC the whole frames
  that come out combed, the app builds a "combed and moving" mask on every frame and rebuilds only
  those pixels, at the same instant: a blinking eye or a turning head comes out clean even when the
  rest of the frame matched perfectly, and still areas stay untouched. The 3:2 repeated frame is
  chosen on the original frames, and vinverse still runs wherever faint combing is left.
- **Real-ESRGAN**: AI upscaling to 1080p, on the GPU.
- **Apple super resolution** (macOS 26 or later): temporal upscaling that keeps detail steady from
  frame to frame. The model is downloaded once by macOS itself, with the **Download Model** button.
- **"Natural" upscale**: AI is used only as seasoning over a faithful enlargement, and only on
  brightness (the colour stays that of the faithful enlargement, no colour smears); the detail is
  soft-limited so it cannot make halos on edges. **AI detail** sets how much goes in, and **Keep the
  film grain** adds fine film grain at the new size, as strong as the disc's own (instead of the DVD's
  grain enlarged into soft blobs). The value can be dragged or typed in the field beside it (the same
  for **AI denoise**). Below the control, the value measured for the chosen upscaler is shown, with
  **Use** to go back to it.

To get the engines: **DVD Digitizer → Settings… → Engines → Download Engines…**. The app downloads
everything by itself, in one package (about 325 MB, once), with no Homebrew or Terminal. Needs
macOS 15 or later. If you downloaded the engines with an earlier version of the app, the new package
is downloaded once (the old one is deleted by itself).

The engines are free software (VapourSynth, plugins, FFmpeg, PyTorch and others), each under its own
licence; the list is in the package's `LEIA-ME.md` and `LICENCAS/` folder. The source code of the
GPL/LGPL parts is published beside it, on the same downloads page (`dvd-engines-3-sources.zip`).

## Queue

- **Add to Queue** stores the title, the chapters and the settings; **Start Queue** (⇧⌘↩)
  processes everything. An item with an error does not stop the others.
- The queue is saved when the app quits. Items from a disc that is not in the drive show as
  "Insert the disc · NAME" and come back by themselves when the disc is inserted.
- **At the same time (1, 2 or 3)**: how many items convert together. The disc is read by one item at a time.
- The full analysis keeps a local copy of the title; the conversion uses it, so the disc is read
  only once and you can swap discs while the queue runs.
- **Clear Queue** removes every item (also those waiting for a disc), after asking; **Clear
  finished** removes only the ones that are done. Converted files are not deleted.
- **Export Report…** saves a CSV with what was done to each file.
- **Time left**: each item shows how long it has to go, and the queue shows the total. The estimate
  learns from earlier conversions with the same settings; before that, it shows only while working.
  When it finishes, the Mac posts a notification.
- **Open the tray after reading** (on by default): once the queue has read everything it needs from a
  disc, the tray opens so you can put in the next one. The conversion goes on from the copy on the Mac.

## Scratched discs

If a stretch can't be read, the app tries again, sector by sector. What still can't be read is filled
with blank, so the rest of the title comes out whole. The conversion ends with a warning, and the log
says near which time each unreadable stretch is and how long it is. At those points the last
good picture stays on screen and the sound may drop out; after them, picture and sound go on in sync.
The list is kept with the local copy: the warning comes back in later conversions and, with the disc
in the drive, the app tries again to read only what was missing.

## Speed

H.264/H.265 and ProRes use the Mac's own video encoder, with almost no CPU, and the access copy is
made in the same pass as the master. On an M3 Ultra Mac, hardware ProRes HQ runs above 390 frames
per second in SD.

## Command line

```
"/Applications/DVD Digitizer.app/Contents/MacOS/DVD Digitizer" --info "/Volumes/MY_DVD"
"/Applications/DVD Digitizer.app/Contents/MacOS/DVD Digitizer" --analyze "/Volumes/MY_DVD" 1
"/Applications/DVD Digitizer.app/Contents/MacOS/DVD Digitizer" --convert "/Volumes/MY_DVD" 1 ~/Movies 60
```

In `--convert`, the last number limits the conversion to that many seconds. An `.iso` image can take
the disc's place. Angle 2 of a title is its number plus 1000 (title 3, angle 2 = `1003`).
`--save-image "/Volumes/MY_DVD" ~/Movies/MY_DVD.iso` saves the disc's 1:1 image.

## Where files are kept

Everything the app keeps is in **Documents/DVD Digitizer**, easy to find, change or delete:

- **Presets:** your own, one .json file per preset. You can copy them to another Mac or delete them in the Finder.
- **Cache:** the local copies of discs, to convert again without reading the drive. Its size shows in the sidebar, with the **Clear** button.
- **QC:** the frames the quality check set aside for you to look at.

Downloaded programs (FFmpeg and the high-quality engines) are kept in `~/Library/Application Support/Onda Apps/Componentes`, because they are large and serve all the Onda Apps. **Settings › Files** shows or deletes those folders.

If you had presets in an earlier version, the app moves them to the new folder by itself. The first time it uses Documents, macOS may ask for permission: click **Allow**.

## Requirements

- Mac with Apple silicon and macOS 14 (Sonoma) or later.
- **On first launch**, the app downloads FFmpeg (only once, about 27 MB; needs internet).
  It goes into a folder shared by the Onda Apps, so the other apps find it too.
- Optional engines: macOS 15 or later (downloaded by the app). Apple super resolution: macOS 26 or later.
- Unencrypted DVDs only.

## Licences and privacy

The app is free software, under the GNU Affero General Public License version 3 or (at your option) any later version: you may use, study, modify and redistribute it under that licence. The source code of each version is published with it, at https://github.com/guidelamuta/onda-apps-releases/releases ("…-source.zip" file), and the licence text is in **Help → Licences**.

The app includes third-party software, each under its own licence; the list and full texts are in **Help → Licences**. FFmpeg is downloaded separately on first launch, with its licence folder; its source code is published at https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes.

The high-quality engines are also downloaded separately, with licences and source code published in the same place. The app only reads unencrypted DVDs and does not break copy protection: use it only with discs you have the right to copy.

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
