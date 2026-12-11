# DCP Tools

**Prepares DCP accessibility: the sign language window for channel 15 (ISDCF Doc 13) and .srt/.vtt subtitles as SMPTE XML.**

*macOS 13 (Ventura) or later · Apple silicon Mac*

Two tedious DCP accessibility jobs, without memorising command-line parameters. The window
sidebar holds the tools:

- **Sign Language** — takes the sign language window video and produces the WAV that goes on
  channel 15 of the sound, as the ISDCF spec requires.
- **Subtitles** — takes an `.srt` or `.vtt` subtitle, fixes timing and line breaks, and writes the
  DCP subtitle XML.
- **Check** — plays, frame by frame, a sign language WAV (channel 15) or an already converted
  VP9 video.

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

1. Pick the tool in the sidebar: **Sign Language** (⌘1) or **Subtitles** (⌘2).
2. Add files to the list: drag from Finder anywhere onto the window (videos go to Sign Language,
   `.srt`/`.vtt` to Subtitles, by themselves), use **Add…** (⌘O) or **Recent**, or drop them on
   the Dock icon.
3. Click **Convert** (⌘↩). Files are converted one after the other with the same options, and
   each row shows its status (queued, converting 40 %, ✓ done, ✕ error). A file with a problem
   does not stop the others.

Outputs go to the **Save to** folder (empty = the default folder from Settings, or next to each
file) with automatic names; **double-click a row** to choose another name for that file.

Every field has an **ⓘ** next to it explaining what it does, and the advanced options are
collapsed. While converting, **Convert** turns into **Cancel** (⌘.); the footer shows the time
left and the Dock icon shows the percentage.

**Shortcuts:** ⌘1 Sign Language · ⌘2 Subtitles · ⌘O Add · ⌘↩ Convert · ⌘. Cancel · ⌘, Settings ·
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
minutes:seconds:frames (24 fps).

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

Point it at the `.srt` (or `.vtt`), choose the output format and the app:

- snaps times to the film's frame grid;
- enforces a minimum duration and a minimum gap between subtitles;
- never lets two subtitles be on screen at once;
- makes sure no subtitle starts before 4 s (only the early ones move);
- **enforces** the line limits: a line that doesn't fit becomes two consecutive subtitles, with
  the time shared, keeping italics, bold and colour;
- flags (or extends) subtitles that are too fast to read.

Output: the XML plus a text report listing **everything** that was changed and what is worth reviewing.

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

## Check

To watch a file that is **already converted**: drag the channel 15 sign language WAV or a VP9 video
(`.mkv`/`.webm`) to the **Check** tab (or use **Open…**). The app builds an H.264 copy just for
viewing (the macOS player can't play VP9) — the original file is untouched. The same player bar as
the preview lets you find the exact spot, frame by frame. A WAV opened from the Finder or dropped
on the Dock icon goes straight to this tab.

---

## Command line

Both tools also run from the source code, without a window:

```
python3 slvs.py   encode  window.mp4  -o window_ch15.wav  -l bzs
python3 slvs.py   encode  green.mp4   -o window_ch15.wav  -l bzs --chroma
python3 dcpsub.py convert subtitle.srt -o subtitle.xml --standard smpte2014 --rate 24 --type ccap --lang pt-BR
```

## Where files are kept

What the app keeps is in **Documents/DCP Tools**, easy to find, change or delete:

- **Presets/Libras** and **Presets/Legendas:** your own presets, one .json file each. You can copy them to another Mac or delete them in the Finder; the app reads the folder again when it comes back to the front.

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
