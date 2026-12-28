# DCP Tools

**Prepares DCP accessibility: the sign language window for channel 15 (ISDCF Doc 13), subtitles and closed captions as SMPTE XML and audio description for channel 8 — and checks it all before you close the DCP.**

*macOS 13 (Ventura) or later · Apple silicon Mac*

The tedious DCP accessibility jobs, without memorising command-line parameters. The window
sidebar holds the tools:

- **Sign Language** — takes the sign language window video and produces the WAV that goes on
  channel 15 of the sound, as the ISDCF spec requires.
- **Subtitles** — takes an `.srt`, `.vtt`, `.ass`, `.scc`, `.stl` subtitle or another DCP's XML,
  fixes timing and line breaks, and writes the DCP subtitle XML.
- **Audio description** — takes the narration audio and produces the channel 8 (VI-N) WAV, mono,
  48 kHz, 24 bit, measuring the level without touching the sound.
- **Verify** — checks what came finished from elsewhere, changing nothing: the subtitle XML
  (DCP-o-matic's verifier rules and the XML schema) and the sign language or audio description WAV.
- **Check** — plays the film with the sign language window in the corner and the subtitle drawn
  over it, frame by frame, with the audio description alongside.

FFmpeg is downloaded by itself on first launch. The interface is in Portuguese and English (**DCP Tools → Settings…**
(⌘,) → Idioma / Language), which also applies to the generated `.txt` reports.

---

## Install

1. Open the `.dmg` and drag **DCP Tools** into the **Applications** folder. If a version is
   already there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature: go
   to **System Settings → Privacy & Security** and click **Open Anyway**. On macOS 14 or earlier,
   just right-click the app → **Open** → **Open**. After that it opens normally.

   Or, once and for all, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/DCP Tools.app"
   ```

The first launch after installing takes a few seconds (macOS checks the engine once; the bottom
of the sidebar shows "Preparing the engine…").

## Updates

The app looks for a new version once a day. When it finds one, it shows what changed and asks
whether to install it; it updates itself and opens again. To check right away: menu
**DCP Tools → Check for Updates…**. To turn automatic checking on or off:
**DCP Tools → Settings…** (⌘,).

---

## How to use

1. Pick the tool in the sidebar (⌘1 to ⌘6).
2. Add files to the list: drag from Finder anywhere onto the window, use **Add…** (⌘O) or
   **Recent**, or drop them on the Dock icon. Each file goes to the right page by itself: videos to
   Sign Language, subtitles to Subtitles, DCP XML to Verify, audio to Audio description, a finished
   sign language WAV to Check. A whole **folder** works too: the app sorts what's inside. On the
   Check and Verify (XML and WAV) pages, what you drop stays there.
3. Click **Convert** (⌘↩). Files are converted one after the other with the same options, and
   each row shows its status (queued, converting 40 %, ✓ done, ✕ error). A file with a problem
   does not stop the others.

Outputs go to the **Save to** folder (empty = the default folder from Settings, or next to each
file) with automatic names; **double-click a row** to choose another name for that file.

Every field has an **ⓘ** next to it explaining what it does, and the advanced options are
collapsed. While converting, **Convert** turns into **Cancel** (⌘.); the footer shows the time
left and the Dock icon shows the percentage.

**Shortcuts:** ⌘1 Sign Language · ⌘2 Subtitles · ⌘3 Audio description · ⌘4 Verify · ⌘5 Check · ⌘O Add · ⌘↩ Convert · ⌘. Cancel · ⌘, Settings ·
⌥⌘L full log.

## Presets

In the header, **Preset → Save…** stores all the page settings (e.g. "Closed caption for client
X") to apply again later. When a setting stops matching every preset, the list shows **Custom**,
and **Back to the preset** undoes it.

The ones marked **★** come with the app, follow the current standards and can't be deleted. They
only set what the standard defines — **language, frame rate, title and appearance stay as they are**.

| Preset | What it sets |
|---|---|
| ★ DCP standard — Subtitle (SMPTE Bv2.1) | SMPTE ST 428-7:2014 · regular subtitle · 2 lines × 42 characters |
| ★ DCP standard — Open Caption (SMPTE Bv2.1) | same, as Open Caption (`-OCAP`) |
| ★ DCP standard — Closed Caption (SMPTE Bv2.1) | Closed Caption (`-CCAP`) · 3 lines × 32 characters · never burnt in |
| ★ ISDCF Doc 13 standard (sign language) | 2 s blocks · VP9 576 kbps · 24 fps · 480×640 · metadata guide |
| ★ DCP standard — Audio description (channel 8, VI-N) | mono WAV, 48 kHz, 24 bit · sums the channels to mono |
| ★ DCP-o-matic rules (SMPTE Bv2.1) | Verify: type from the file name · 24 frames/s for Interop |

In the three subtitle presets: 15-frame minimum duration, 2-frame gap, nothing before 4 s, never
two subtitles on screen at once and up to 20 characters per second — the rules of the **SMPTE RDD
52:2020 (Bv2.1)** profile, the same ones DCP-o-matic's verifier checks.

## Sign Language

Re-encodes the video to VP9 at 480×640, 24 fps, cuts it into 2-second chunks and embeds everything
in a 48 kHz / 24-bit / mono WAV. That WAV goes on **channel 15** of a 16-channel Main Sound. Next
to the WAV comes a `.txt` with ready-to-paste CPL snippets, the channel's MCA label and KDM
guidance. Videos with an alpha channel (e.g. ProRes 4444) work directly: transparent areas become black.

**Green screen (chroma key).** Turn on *Key out green screen (chroma key) and center the interpreter*
when the video was shot on green or blue — e.g. a 1920×1080 with the interpreter in a corner. The
app reads the background colour at the edges, keys it out (black), finds the area the interpreter
moves in over the whole video and crops around it, centred in the 480×640 window. The framing is
fixed — it doesn't follow the interpreter.

- **Key sensitivity** (1 to 50, default 15): raise it if green is left at the edges; lower it if
  clothes, hair or hands start to disappear.
- **Background colour**: `auto` (default) or a hex colour like `00B140`.

The **Framing preview** shows the video fitted into the 480×640 window — before converting
(**From video**) or from the finished WAV (**From result**, which runs by itself when it ends).
Always check before converting. Under the video is the player bar: play/pause (or click the
video), one frame back/forward, back to start, a track to drag to the spot, and the time in
minutes:seconds:frames (24 fps). On the keyboard: space plays and pauses; the arrows move one frame
(with ⇧, one second). Click the time to type a point and go straight to it.

**Offset.** When the sign language video doesn't start with the film's first frame (it came with a
slate, a countdown or extra black, or it starts later), type how much to offset it: a negative number
**advances** it (cuts the start of the video), a positive one **delays** it (adds black at the start).
In seconds (`-10`, `2.5`) or hours:minutes:seconds:frames at 24 fps (`-00:00:10:12`); what will happen
is shown next to it. It applies to every video in the list and isn't saved: it goes back to zero when
the app opens.

Speed: on an M3 Ultra Mac, about 35–45× real time at 1080p (a 2-hour feature in roughly 3
minutes). Based on ISDCF Document 13, *Sign Language Video Encoding for Digital Cinema*.

### Finishing in DCP-o-matic

1. **DCP** tab → **Channels = 16**.
2. **DCP** tab → **Sign language video language** = the language code (e.g. `bzs`).
3. **Add file(s)…** → add the WAV as sound.
4. **Audio** tab → route **channel 1** of the file to the **Sign** column (channel 15). Route
   nothing else there.
5. **Gain = 0 dB**, no fade in / fade out (untick *Use same fades as video*), no audio processors.
6. Project at **48 kHz** (default) — do not enable 96 kHz.

That way the samples pass untouched and the embedded VP9 video is not altered. The step-by-step
also goes in the `.txt` next to the WAV.

## Subtitles

Point it at the subtitle, choose the output format and the app:

- snaps times to the film's frame grid;
- enforces a minimum duration and a minimum gap between subtitles;
- never lets two subtitles be on screen at once;
- makes sure no subtitle starts before 4 s (only the early ones move or get shorter; if they don't fit
  before the next one, the report says which others were delayed);
- **enforces** the line limits: a line that doesn't fit becomes two consecutive subtitles, with
  the time shared, keeping italics, bold and colour;
- flags (or extends) subtitles that are too fast to read.

Output: the XML plus a text report listing **everything** that was changed and what is worth reviewing.

**Input formats:** `.srt` (SubRip), `.vtt` (WebVTT), `.ass`/`.ssa` (SubStation, with italics, bold
and colour), `.scc` (Scenarist, US TV CEA-608, with accented characters), `.stl` (EBU, European TV)
and another DCP's subtitle XML (SMPTE or Interop), to rewrite it within the standard. TV subtitles
that start at 01:00:00:00 (or 10:00:00:00) are brought back to the film's zero, and the report
says so; in `.stl`, the programme start written in the file is what counts. Subtitles the original places
at the top, center or side (DCP XML, `{\an8}` in `.srt`/`.ass`) stay there unless you choose another
position on the page; closed captions don't use position. Image (PNG) subtitles in Interop XML are left out: only text is read.

- **Subtitle made for:** the speed the subtitle was timed for. A subtitle from PAL video (25 fps,
  where the film runs 4 % faster) or timed in real time on a 23.976 video drifts further over the
  film; pick the speed and the times are redone for the DCP frame rate. The report says where the
  last subtitle was and where it is now. `.scc` and `.stl` files are already read by timecode and
  don't need this.
- **Offset:** advances (negative) or delays (positive) every subtitle, after the speed correction —
  for a subtitle made on a cut with a different opening or with a head. In seconds or
  hours:minutes:seconds:frames. Those that end up before zero are dropped, and the report says how
  many. These two options aren't saved and don't go into presets: they go back to the default when
  the app opens.
- **Output format:** *SMPTE ST 428-7:2014* for current DCPs; *2010* or *Interop* only if the lab asks.
- **Subtitle type:** regular subtitle, *Open Caption* (on screen for everyone) or *Closed
  Caption* (only on the seat device; up to 3 lines of 32 characters). This changes the file name
  suffix (`-OCAP`, `-OPNCAP` or `-CCAP`) and the track marker in the CPL.

The XML already matches what **DCP-o-matic checks** (SMPTE Bv2.1).

In a **Closed Caption**, every line is written as a single run of text: a line that is all italic
stays italic, but formatting on part of a line (one word in italics, for instance) is removed. This
is on purpose: the DCP-o-matic verifier has a counting error that, with two runs on the same line,
reports "more than 32 characters in a closed caption line" when there aren't. Open subtitles keep
their formatting, and the report tells you when that false alarm may show up.

### Feature-length closed captions: splitting into reels

The spec limits closed caption XML to **256 KB per reel**. When a conversion goes over, the app
asks whether to **split into reels** (recommended). The reel files go into a subfolder; add them
**all at once, in order** in DCP-o-matic — every subtitle lands on its original TC, and the splices
are the reel cut points (**DCP → Reels… → Reel mode: Custom**, with the TCs shown on screen and in
the report). Cuts always fall in a gap between subtitles and on an even second.

### Finishing in DCP-o-matic

1. **Add file(s)…** → choose the `.xml`.
2. **Timed text** tab → tick **Use as** and choose **open subtitles** (regular and Open Caption)
   or **closed captions** (Closed Caption; then create/choose a *Track* with the language).
3. In **Fonts…** point to the font file; in **Appearance…** set colour/outline, if you like.
4. Set the track **Language**.

DCP-o-matic re-reads the subtitle and builds the MXF when it makes the DCP, so the result stays compliant.

## Audio description

The narration for blind people goes on **channel 8 (VI-N)** of the DCP sound. Point it at the
audio (WAV, AIFF, MP3, M4A, FLAC or a video with the track) and the app writes `…_AD_VI-N.wav`:
**mono, 48 kHz, 24 bit**.

- **Channels:** a stereo file can be summed to mono (default) or use only one side — handy when
  the narration came on one side and the mix on the other.
- **The sound is not processed:** no compressor, EQ or normalisation. The app only **measures**
  loudness (LUFS), true peak and LRA, and warns about clipping, peaks above -1 dBTP or an almost
  silent file.
- **Offset:** when the narration doesn't start with the film's first frame, a negative number
  **advances** it (cuts the start of the audio: slate, countdown, extra silence) and a positive one
  **delays** it (adds silence at the start). The cut lands on the exact sample and the sound itself
  doesn't change. In seconds or hours:minutes:seconds:frames at 24 fps; not saved.

In DCP-o-matic: add the WAV and, in the **Audio** tab, route it to channel 8 (**VI**). Use a
16-channel Main Sound.

## Verify

For a subtitle XML that **came from elsewhere** (a lab, another program or an old DCP): the app
checks it with the same rules as DCP-o-matic's verifier (libdcp, SMPTE Bv2.1) and against the
standard's XML schema, **changing nothing**, and shows **Passed**, **Passed with warnings** or
**Failed**, with each problem explained.

- **Check as:** from the file name (`CCAP`/`CC` in the name = closed caption, which has stricter
  rules: 3 lines of 32 characters, 256 KB per reel), or choose by hand.
- The app predicts DCP-o-matic's **false alarms** (its count goes wrong when a line has one word in
  italics) and says when the problem isn't real.
- **Fix in Subtitles** sends the XML to the Subtitles page with the same type and format, to
  rewrite it within the standard. **View in Check** opens the subtitle over the picture. **Save as
  SRT…** exports text and timings. **Save report…** writes the result as `.txt`.

It also takes a **finished WAV** someone sent:

- **Sign language WAV (channel 15):** checks ISDCF Doc 13 — mono, 48 kHz, 24-bit WAV, 2 s blocks
  and, inside them, VP9 video at 480 × 640, 24 frames/s, up to 1 Mbit/s — and whether the window
  lasts as long as the WAV. **View in Check** opens the window to watch.
- **Audio description WAV (channel 8, VI-N):** checks it is mono, 48 kHz, 24 bit and measures the
  level (loudness, true peak, LRA), warning about clipping or a nearly silent file. If it's off
  format, **Convert in Audio description** sends the file to that page.

The app tells the two apart by the sign language blocks inside the WAV.

## Check

To watch before closing the DCP. There are four slots, all optional:

- **Sign language:** the channel 15 WAV or the already converted VP9 video (`.mkv`/`.webm`).
- **Film:** the film (`.mov`, `.mp4`, `.mxf`…). With it, the sign language window shows in the
  bottom-right corner, as in a theatre player, so you can check sync. If macOS can't play the file
  (MXF, ProRes RAW…), the app makes a light H.264 copy just for watching.
- **Subtitle:** DCP XML, `.srt`, `.vtt`, `.ass`, `.scc` or `.stl`. It is **drawn over the
  picture** at the XML's position and size (the size follows DCP-o-matic's maths), to review line
  breaks, italics and reading time. Without a film it shows on black.
- **Audio description:** the channel 8 WAV (or the narration audio). It plays along from the start
  of the film, as in the DCP. Under **Sound** choose **Film and narration** (as in the theatre
  headphones), **Narration only** or **Film only** — it switches instantly, keeping your place. If
  the narration and the film have different durations, the app warns you: it may be another cut.

With the film open, the app also warns, on each file's row, when the sign language video runs a
different length from the film or when subtitles start after the film ends — signs of another cut.

Original files are untouched. The player bar finds the exact spot, frame by frame. From the
keyboard: **space** plays and pauses, **←** and **→** move one frame, **⇧←** and **⇧→** one second.
With subtitles, **Previous** and **Next** jump to the start of the subtitle before or after.

- **Go to:** click the time on the bar, type the point (minutes:seconds:frames, as the bar shows it,
  hours:minutes:seconds:frames or seconds) and press Enter; Esc gives up. Handy for checking a spot
  noted in QC.
- **Full screen:** the button next to the bar (or the **F** key) shows the film on the whole screen,
  with the sign language window in the corner and the subtitle at its real size. The bar hides while
  the mouse is still and comes back when it moves; **F** or **Esc** leave.

A sign language WAV opened from the Finder or dropped on the Dock icon goes straight to this page.

---

## Command line

The tools also run from the source code, without a window:

```
python3 slvs.py   encode  window.mp4  -o window_ch15.wav  -l bzs
python3 slvs.py   encode  green.mp4   -o window_ch15.wav  -l bzs --chroma
python3 dcpsub.py convert subtitle.srt -o subtitle.xml --standard smpte2014 --rate 24 --type ccap --lang pt-BR
python3 engine.py verify  subtitle_CCAP.xml
python3 engine.py to-srt  subtitle.xml  subtitle.srt
```

## Where files are kept

What the app keeps is in **Documents/DCP Tools**, easy to find, change or delete:

- **Presets/Libras**, **Presets/Legendas**, **Presets/Audiodescrição** and **Presets/Verificar:** your own presets, one .json file each. You can copy them to another Mac or delete them in the Finder; the app reads the folder again when it comes back to the front.

Downloaded programs (FFmpeg) are kept in `~/Library/Application Support/Onda Apps/Componentes`, because they serve all the Onda Apps. **Settings › Files** shows or deletes those folders.

If you had presets in an earlier version, the app moves them to the new folder by itself. The first time it uses Documents, macOS may ask for permission: click **Allow**.

## Requirements

- Mac with Apple silicon and macOS 13 (Ventura) or later.
- **On first launch**, the app downloads FFmpeg (only once, about 27 MB; needs internet).
  It goes into a folder shared by the Onda Apps, so the other apps find it too.

References: ISDCF Document 13 · ISDCF open and closed captions · SMPTE ST 428-7 (2014) schema.

## Licences and privacy

The app is free software, under the GNU Affero General Public License version 3 or (at your option) any later version: you may use, study, modify and redistribute it under that licence. The source code of each version is published with it, at https://github.com/guidelamuta/onda-apps-releases/releases ("…-source.zip" file), and the licence text is in **Help → Licences**.

The app includes third-party software, each under its own licence; the list and full texts are in **Help → Licences**. FFmpeg is downloaded separately on first launch, with its licence folder; its source code is published at https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes.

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
