# QC Validator

**Checks film and TV deliveries, flags errors and attention points and produces the report and the validation certificate as PDF.**

*macOS 13 (Ventura) or newer · Mac with Apple silicon*

You drop the delivery folder (master, versions, DCPs, sound, subtitles). The app recognises each
file, picks the master and compares everything with it and with each other: duration, frame rate,
timecode, colour, channels, black, freeze, flash frames, levels, loudness, true peak, phase, sync,
gain, burned-in subtitles and subtitle files. It doesn't tie the delivery to a rigid standard: it
flags **errors** and **attention points**, and you decide on each one (fix, tell the client or
intentional). When nothing is left open, the delivery is **validated** and the certificate is unlocked.

Everything runs on your Mac: no file is sent anywhere. The only connection is the update check.

---

## Install

1. Open the `.dmg` and drag **QC Validator** to the **Applications** folder. If there's already
   a version there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature:
   go to **System Settings → Privacy & Security** and click **Open Anyway**.
   On macOS 14 or earlier, just right-click the app → **Open** → **Open**.
   After that it opens normally.

   Or, in one go, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/QC Validator.app"
   ```

On first launch the app downloads the FFmpeg shared by the Onda apps (once per Mac).

## Updates

The app checks for a new version once a day. When it finds one, it shows what changed and asks
whether to install; it updates itself and reopens. To check right away: **QC Validator → Check
for Updates…**. To turn automatic checking on or off: **QC Validator → Settings…** (⌘,).

The app was called **Quality Control** up to version 1.8. Updating from inside the app gets you
QC Validator, but the file keeps its old name in Applications. If you like, rename it to
**QC Validator** in the Finder: settings and updates keep working.

---

## How to use

1. **Settings (⌘,), once:** your company's name and logo, the reviewer and the picture and sound
   environments. They go in the header of every report.
2. **Delivery (⌘1):** drag the delivery folder onto the dashed card (or ⌘O). Check the inventory: the
   ★ marks the master, the reference for comparisons, and each file has a role (version, DCP, sign
   language, sound, subtitle…) you can change. Right-click a file and **Re-analyse this file** reads just that
   one again, without the cache. A DPX/EXR/TIFF sequence is the master of its content (the app reads every
   frame: header, size and MD5 of each);
   the sound for comparisons comes from the ProRes (or another file with sound) of the same content. Sound,
   audio description and subtitles appear inside the content they belong to (by the reel in the name or
   folder, the FTR/TLR type in the name, or the duration); the rest goes to Sound, Subtitles, Documents,
   Other and Junk. To fix it, drag the row to another content or category, or use *Move to content* and
   *Change the category* in the right-click menu. The analysis follows these groups: each subtitle is checked
   against its own content (duration, speech, burned-in subtitles), AD and sign language against theirs, and a
   separate WAV only against the content it is in. You can also open **a single file** (the *Open a single
   file…* button, or drop the file on the window): the app analyses just that file, with no master.
   Below each content, the **expected versions matrix** crosses language × format (h264 2K, h264 HD,
   DCP 2K…) of what was delivered, leaving out the reference master. Click an empty cell to mark that
   version as **not ordered**; add a language or format that was ordered and did not come; and turn on
   **Matrix confirmed**. Unconfirmed, each empty cell is Attention ("Possible missing version"). Confirmed,
   it is an Error ("Missing version"). A not-ordered one leaves the findings list at once. Click
   **Analyse** (⌘↩).
3. **Presets (⌘2):** choose what the analysis checks, with which values, and what goes in the report.
   Each group of checks has two switches, **Check** and **In the report**. Under **Values** you adjust
   the group's limits (required loudness and true peak, maximum chroma, macroblocking, blur, silence,
   CPS and characters per line, the funding call's minimum bitrate and delivery media — FAT32 and pen
   drive or disk capacity…) and read the fixed values, which don't change. Presets with ★ come
   with the app: Complete, Fast, File and format only and one per destination (Netflix, EBU, Brazil
   free-to-air TV, Onda…), which already carry that destination's required loudness and rules. There
   is no separate "target": the destination is the preset itself. Change what you like and use
   **Save…** to keep yours in `Documents/QC Validator/Presets`, one file per preset.
4. **Findings (⌘3):** each finding has a level (**Error**, **Attention**, **Info**), file, TC, what it
   is and why it matters. Decide: **Fix**, **Tell client** or **Intentional**, with a note if you
   like. The ▶︎ opens the finding in the player. A decision you repeat on every delivery (say, the DCP
   3 dB lower on purpose)? Mark it Intentional and click the bookmark: it becomes a **house rule** and,
   in later analyses, that kind of finding comes in already marked Intentional. The list is in Settings.
   With the keyboard: ↑ ↓ pick a finding and **1**, **2** and **3** decide (Fix, Tell client,
   Intentional), moving to the next. An alert that doesn't apply (false positive, a file that isn't part
   of the delivery)? Delete it with the trash button; **Restore deleted** brings it back. Right-click on
   findings and files for Show in Finder, Copy TC, Copy path, Decide and more. With BetterInfo installed,
   **Show in BetterInfo** opens the full technical sheet of a media file.
5. **Review (⌘4):** the player opens paused on the finding's file and frame; when you play, the section loops, starting 2 s early.
   Review, decide and move to the next with ⌥→. Press **M** to note what only eyes and ears catch:
   the note is tied to the TC (or to the section between I and O), with the frame, and joins the
   findings list. The side list shows the file's findings, with filters (Error, Attention, Info, notes;
   open or decided); a click goes straight to the TC. **Safe areas** shows the action (93%) and title
   (90%) guides, and **Out of range** paints red, with the player paused, the pixels outside legal range.
6. Fixed something? **Re-analyse**. The app only reads again what changed and keeps your decisions. See
   **Rounds** just below.
7. **Colour tags (⌘5):** after the analysis the page already lists the delivery's videos; SDR files with
   the wrong tag (for example 1-2-1) are set to 1-1-1 without re-encoding. It also works on its own,
   with no delivery or analysis (see below).
8. **Rename (⌘6):** names outside the convention, with the suggestion; renames in a batch and undoes (see below).
9. **Report (⌘7):** choose what to generate and click **Generate reports**.

### Rounds

When the vendor sends the corrected delivery, the app compares the new round with the previous one and shows,
in the **Round 2 vs round 1** card on the Findings page:

- **fixed:** what was in the previous round and is gone. Anything that disappeared without being marked to fix
  shows as "not requested";
- **requested, not fixed:** what was marked **Fix** and is still there, with a "not fixed" tag in the list;
- **new:** what was not there before;
- **files:** the replaced, added and removed files, and new versions (the same name with another _v02 or
  another date).

Click a number to show only those in the list; the **Round** filter does the same. Decisions and notes follow
the finding, even if it moved up to 1 s (a re-exported subtitle) or the file came back with another version
number.

There are two ways to get there:

- **Same folder:** replace the files and click **Re-analyse**. The round only moves on if a file changed;
  re-analysing with nothing changed (another preset, for example) keeps the round.
- **New folder:** analyse the new folder and click **Compare with the previous round…** in the Findings
  summary. Choose the previous delivery's folder (or its _QC); the previous one is not changed.

The error report opens with the round summary, tags each new or not-fixed finding and lists the fixed ones
with the decision they had. The CSV gains a "round" column.

To try it without a delivery at hand: **Help › Open the sample delivery** generates a synthetic 40 s
delivery with known errors and opens it. With notifications on in Settings, macOS tells you when the
analysis and the reports are done.

### Where the QC project lives

In the delivery folder itself, in `_QC/`: `analise.json` (measurements and findings), `qc.json`
(decisions, notes, header), `checksums.md5`, `frames/` and `relatorios/`. If the delivery is in a synced
folder (Dropbox, iCloud), `_QC/` syncs with it. For clients who forbid cloud storage, turn on **Keep the
QC on this Mac only** in the *QC project* card on the Delivery page. The project moves to a folder named
after the delivery inside `Documents/QC Validator/` (or the folder chosen in **Folder on this Mac**), and
what already existed is moved. If your Documents folder syncs with iCloud, the app warns you: choose another folder.

The player plays straight from the file, with no preview: ProRes and H.264/HEVC through macOS itself, and
DCP, MXF and MKV decoded while playing (4K DCP at half resolution, 2K; at 2× and 4×, at 1K). Note frames
always come from the original, at full resolution. The analysis reads up to two light files (H.264, WAV)
per drive at once; a heavy file (ProRes master, DCP, DPX) reads the drive alone, because two large reads on the
same RAID are several times slower. Versions on different drives are read together. The queue also holds between
the analysis and the copy check, and between two analyses running at the same time; a queued file shows as
"waiting for the drive".

### Review keys

| Key | Does |
|---|---|
| Space | play / pause |
| J · K · L | back · pause · forward (each press speeds up) |
| ← → | one frame |
| ⇧← ⇧→ | one second |
| ⌥← ⌥→ | previous / next finding |
| I · O | mark in / out |
| M | new note at the TC |
| Esc | clear in, out and loop |

## Colour tags (1-1-1)

Colour tags tell players how to show the picture: primaries, transfer and matrix, written as "1-1-1"
(Rec.709). A **1-2-1** file has an untagged transfer, and QuickTime and other players show it with a
different gamma (lighter or more washed out).

The **Colour tags** page reads the tag of every MOV/MP4 you drop (files or folders, with or without an open
delivery) and sets the SDR ones to 1-1-1:

- **No re-encoding:** the picture doesn't change (the frames stay identical). The tag is changed in the video
  (H.264, HEVC, ProRes) and in the container (the MOV/MP4 `colr` box).
- **Checked:** before it counts, the app checks frames, audio tracks and TC, and reads the 1-1-1 back. If
  anything doesn't match, nothing changes.
- **Where it goes:** a copy next to the original, with the `_709` suffix, or in place of the original, which
  goes to the Trash.
- HDR files are left out (1-1-1 is for SDR only).

After the analysis the page already opens with the delivery's videos, and the button on colour-tag findings takes you there.

## Rename

The **Rename** page lists names outside the delivery convention, with the app's suggestion next to them:

- **QBP → PT:** outside a DCP the code is PT (QBP is an ISDCF code, for DCP names only).
- **Spaces, accents and symbols:** removed (platforms and labs ask for A–Z, 0–9, `_ - .` only).
- **Version with no type, language or resolution:** the app builds the name from the technical read, following
  the other versions (TITLE_FTR_ASPECT_LANG-SUB_SOUND_RES_CODEC). It comes unticked, marked "check": fix language and subtitles.

Edit the name if you like, tick it and click **Rename**. Role, master, content and decisions follow the new name,
and the measurements are not redone. **Undo the last batch** restores the names. Nothing inside a DCP is renamed
(the CPL points to the files by name), nor sequence frames.

## Reports

Everything goes to `_QC/relatorios/`, in English or Portuguese (independent of the window language):

- **Error report** (PDF): open points first, then those reported to the client and the intentional
  ones, with TC, level, description, note and evidence frame. It comes with a **CSV** and, in
  `relatorios/markers/` (`marcadores/` in Portuguese), each file's **markers** for DaVinci Resolve (EDL:
  *Timeline › Import › Timeline Markers from EDL*), Premiere (XML: *File › Import*) and Avid (TXT:
  *Markers › Import*).
- **Client report** (PDF): only the points marked Tell client, with TC, note and frame.
- **Technical validation certificate** (PDF): only when the delivery is validated. Lists the files
  with MD5, the notes reported to the client, what was checked and what was not.
- **Annexes**: technical sheet (with bitrate, GOP, a bitrate graph and the hashes) and loudness (with
  market references for comparison).
- **Storyboard** (PDF): one frame per shot of the master, with the TC.
- **Chapters**: the file's own chapters or, without them, points suggested at scene cuts every 10 min,
  with TC (`chapters.txt` and `.xml`) and a picture of each.
- **Burned-in subtitles per version** (PDF): the same subtitle at 4 moments in every version and DCP, with
  the language the OCR read; what doesn't match is marked "to check". The same grid is on the Findings page.
- **Findings as JSON and XML**, for spreadsheets and other systems.
- **Hash files** (optional): an md5sum-format `.md5` next to each video, sound and subtitle file, as
  funding calls and archives ask for, plus `.sha1` and `.xxhash` if turned on. For a DCP, next to the
  folder, listing the MXF and XML (nothing is written inside the DCP).
- **Speech (Whisper)**: the app listens to the master's sound on this Mac, offline, and flags speech without a
  subtitle (with the text heard), late or early subtitles (delay measured), subtitles with no speech nearby and
  sound in another language. It also finds a subtitle timed for another frame rate, which slides through the
  film (a 25 or 23.976 SRT on a 24 film: it says which fps it came from and how far off it ends; an Error from 1 s, a
  Warning below, and nothing under 0.5 s, as in a 10-min short at 23.976), and a stretch
  out of place while the rest is right (a subtitle from another cut), with the TC where it starts and ends.
  Short stretches (under about 3 min) or under 1.5 s off are below Whisper's accuracy. The app also finds the
  lines in another language (the English or French of a scene in a Brazilian film) and shows them with the text in
  the original language. A foreign line with neither a forced subtitle nor a subtitle burned into the master is an
  Error in the forced subtitle that misses it when the full subtitle in the film's language has a subtitle there
  (if not even the full one translates the song lyrics, the radio in the background or the T-shirt, the forced one
  needn't either); with no full subtitle in the film's language it is a Warning. A delivery with no forced subtitle
  is a Warning. A forced subtitle with the same timing error as the full one (another fps, a delay) is checked
  already corrected, with a Warning; a forced
  subtitle that falls on speech in the film's language (the full subtitle delivered as forced) is a Warning. The
  transcription language comes from the master's name (PT-XX → Portuguese); without it, Whisper picks one itself.
  On-screen text counts too: the app reads the master's picture (2 frames per second, macOS OCR) and finds cards,
  signs, letters and phone messages in another language. Foreign text with neither a forced subtitle nor a
  translation burned into the master follows the same rule as the lines. Credits, logos, window
  burn-in TC, proper names, short words ("STOP") and text in the film's language are left out. The reading runs
  alongside Whisper and takes about 6 min on a 4K feature on the first analysis (then it is cached).
  On the first analysis with the Speech group, the app asks before downloading the
  Whisper component (≈ 540 MB, once only); "Not now" skips Speech until you reopen the app.
- **★ Cinemateca Brasileira (legal deposit)**: checks the delivery against the 2025 legal deposit manual:
  per-reel DPX/EXR/TIFF sequence master (or FFV1 MKV for TV), DCI container, 24 fps, start picture
  86400 × reel, 48/96 kHz 24-bit WAV, unencrypted SMPTE 5.1/7.1 DCP at 150–250 Mbit/s, mono AD,
  MXF/ProRes sign language without alpha, per-reel SRT/XML subtitles, folder and file naming, drive up to 80%.
- **Refresh the list (⌘R) and pick up later**: the project saves itself in `_QC/`. When reopened or refreshed,
  the app shows what was added, removed or changed since the analysis; re-analysis only reads those files and
  keeps the decisions. A renamed or moved file (same size and date) is recognised: role, master and decisions follow
  the new name and the measurements are not redone. A stopped analysis continues where it left off. ⌘S saves at once; if saving fails, the app warns on close.
- **File listing** (PDF and TXT): the delivery's folder tree with what each file is — OV/VF DCP and what is
  selectable, burned-in subtitles or clean, codec, sound and channels, reel, accessibility — to send along with
  the material. **Edit listing…** lets you fix each item's description, hide what is not going and split
  "for screening" and "for storage"; edits are kept in the project. The TXT can be edited too.
- **Hash per folder** (optional): one `.md5` inside each first-level folder, covering everything in it
  (documents and DPX frames included), for funding calls that want one per medium (HD1, HD2, pen drive).
  Loose files at the root go into `<delivery>.md5`. The two hash items are the only ones written outside
  `_QC`.

**Check the copy:** after copying the delivery to the client's drive (or when receiving one), *Check*
recomputes each file and compares it with the `.md5`, `.sha1` and `.xxhash` files in the folder, with
the ASC MHL and with the analysis hashes. The result shows on screen and in a `.txt` in
`_QC/relatorios/`.

The certificate states what the app checked and does not replace the destination platform's QC or
certifications required by regulation.

## What the app checks

| Area | Checks |
|---|---|
| Inventory | DPX/EXR sequences frame by frame (missing, empty or cut frames, header or size that changes, reel frame total against the master), empty files, cloud-only files, files that won't open, duplicates (same size), files written later, non-standard names, versions that seem missing, junk (temporary files, copies and hidden items that would be copied along, like Resilio's .sync folder and .VolumeIcon.icns) |
| Format | container vs essence (extension that doesn't match the format, MP4 with a .mov extension, header frames vs counted frames, variable frame rate, disabled picture or sound track), sound track language tag vs the name, long GOP, bitrate far below sibling versions, duration and frames vs the master, frame rate (23.976 × 24 is recorded, not an error), start TC, invalid, conflicting or non-continuous TC, resolution, aspect ratio, interlacing (read in the picture, not just the tag: an interlaced picture with no tag or tagged progressive is an Error when the three samples, at 25, 50 and 75 % of the film, agree, and a Warning when only part is interlaced, such as archive footage in a documentary; an interlaced tag on a progressive picture is just Info), colour tags (missing, different, contradictory), HDR without metadata, audio channels, audio shorter or longer than the video |
| Picture | Textless frame by frame against the texted master (where it differs: text is Info with the stretches; different picture, an isolated swapped or corrupt frame and a Textless identical to the master are Error; different colour is Attention), black and freeze of 2 s or more (a very dark shot with some bright point becomes Info), flash frames, flicker (brightness pulsing frame to frame), levels outside the EBU R103 range (5–246 in 8-bit, up to 1% of the frame), active area, black borders from a wrong scale (black on all four sides, thin edge line, unequal bars, non-standard ratio) |
| Sound | integrated loudness (ITU-R BS.1770; with a dialogue-measured target such as Netflix, Disney and ATSC, being outside it is Attention rather than Error, because the app measures the whole programme), LRA, true peak, silent channel, silent LFE, inverted phase, silence, 1 kHz tone left in the programme, sync pop (one-frame 1 kHz beep) at the head or tail, dual mono, DC offset, repeated stems (two files with bit-identical audio under different names, even with different headers); sound in a separate file (WAV) vs the master track with the same channels: gain, channels (swapped in a pair or in any order, like L←R, R←C, C←L) and sync |
| Comparison with the master | frames added or missing at head and tail, different picture, burned-in subtitles (measured by the white fraction in the bottom band and counted against the SRT: missing, extra, or in a version without subtitles), burned-in subtitle language (read by macOS OCR and compared with each SRT), sync, gain, swapped channels, loudness different between sibling versions, different active area |
| Subtitles (SRT, WebVTT) | encoding, overlaps, subtitles outside the film, readability (CPS, lines, duration), style guide per language (Netflix reference: CPS, 42 characters, 5/6 s to 7 s, 2 frames between subtitles), typos (macOS spell checker), proper names spelled differently across languages, SDH without sound descriptions or speaker identification |
| DCP (bitrate) | picture bitrate peak above 250 Mbit/s (error) or between 230 and 250 Mbit/s (warning, as in DCP Validator) |
| DCP | Interop, encryption, non-DCI container, DCP Validator report missing, older or for another CPL (different UUID in the JSON), the report's result (With errors becomes an error), subtitles by the ISDCF name (lowercase = burned into the picture, uppercase = track in the CPL), 5.1 channels vs the master, AD on channel 8 and sign language on channel 15 (named and carrying signal), AD level vs the delivered WAV |
| DCP (subtitles and CCAP) | subtitles and CCAP inside the DCP (Interop or SMPTE, per reel) against the delivery SRT in the same language (CCAP against the SDH): fixed shift, missing or extra events and different text are Error; in or out more than 1 frame apart is Attention; encrypted subtitles are not checked (Info) |
| Other frame rate (24 ↔ 25) | a 25 fps version of a 24 or 23.976 master joins its family by frame count. Speed-up (same frames) is Info; keeping the length (repeated frames) is Attention; sound not sped up is Error; sped-up sound without pitch correction (+0.71 semitone) is Attention, preserved pitch is Info; the version SRT with an event off the master SRT frame is Attention, and no own SRT is Info |
| 2.0 × 5.1 | every 2.0 track in the family (in videos and separate WAVs; M&E, AD and sign language left out) against the folded-down 5.1, on the waveform: a channel with inverted phase, L and R swapped, centre dialogue missing and an offset 2.0 are Error; a correct Lo/Ro or Lt/Rt downmix and a separate stereo mix are Info |
| Stems × printmaster | null test: the family's stems (DX, MX, FX, Foley, BG, narration; M&E only when there is no MX and FX), as interleaved WAVs or one mono WAV per channel (…_DX_L.wav), summed against the printmaster in the same format, channel by channel and without resampling. A stem with inverted phase, a stem not in the printmaster, a stem at another level, an offset stem or printmaster and a sum that does not close (missing stem) are Error; a small unexplained difference (processing on the master) is Attention; a correct sum is Info |
| Sync pop across reels | delivery in 2+ reels: the head (2-pop) and tail pop of every reel sound file, searched in the 12 s at each edge and measured to the millisecond. A pop out of place against the other reels (1 frame or more) and sound out of sync with the "2" flash in the same reel's picture are Error; a missing pop in a reel, a pop at another level (reel gain) and an offset under one frame are Attention; identical pops in every reel are Info |
| Accessibility | sign language and audio description with duration or frame rate different from the master, sign language with alpha, AD mix out of sync with the master (searched up to ±10 s); on the narration-only AD track: narration after the end of the film (Warning: the AD track may have a head the master does not) and a track that is actually the AD mix (Info); SDH that ends more than 1 min before the film's sound, such as credits with music and no subtitle (Warning); with the Speech group, the list of narrations that fall over clear dialogue, word by word with Whisper, with the narration's and the dialogue's text (Info, to listen to in the player: crowds and background chatter are acceptable, and without the dialogue-only track the app cannot tell the main dialogue from the background) |

Black, freezes and silences that are already in the master at the same point belong to the film:
the app flags them only in the master and, in the versions, only what differs.

**Not covered:** PSE (flash and pattern) certification requires an approved tool; DCP package
validation is done in DCP Validator; translation and editorial content are left to the review in the
player (for spelling the app only flags likely typos).

## Credits and notices

- Finding codes follow the idea of the MovieLabs QC Vocabulary; the descriptions are our own. Some
  checks are inspired by the EBU QC catalogue ([QC.EBU.IO](https://qc.ebu.io), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- Company and product names mentioned (Netflix, Disney, Dolby, Harding, DaVinci Resolve…) belong to their
  owners and appear only as references. QC Validator is not affiliated with them.

## Where files are kept

Each delivery's QC is kept next to it, in the `_QC` folder (or in `_QC/<file>` when you analyse a single file). Everything else the app keeps is in **Documents/QC Validator**, easy to find, change or delete:

- **Presets:** your own check presets, one .json file each. You can copy them to another Mac or delete them in the Finder (the app reads the folder when you open the Presets tab).
- **Projects:** the QC of deliveries with "Keep the QC on this Mac only" turned on. You can pick another folder on the project card; avoid iCloud or Dropbox folders, which would send the QC to the cloud.
- **Sample delivery:** the one the app creates from Help › Open the sample delivery.

Downloaded programs (FFmpeg) are kept in `~/Library/Application Support/Onda Apps/Componentes`, because they serve all the Onda Apps. **Settings › Files** shows or deletes those folders.

The first time the app uses Documents, macOS may ask for permission: click **Allow**.

## Requirements

- macOS 13 (Ventura) or newer, Mac with Apple silicon (M1 or newer).
- Internet only on first launch (FFmpeg) and for updates.

## Licences and privacy

The app is free software, under the GNU Affero General Public License version 3 or (at your option) any later version: you may use, study, modify and redistribute it under that licence. The source code of each version is published with it, at https://github.com/guidelamuta/onda-apps-releases/releases ("…-source.zip" file), and the licence text is in **Help → Licences**.

The app includes third-party software, each under its own licence (Sparkle, ReportLab, xxHash, PyInstaller,
Python); the list and full texts are under **Help → Licences**. FFmpeg is downloaded separately,
on first launch, with its licences folder; its source code is published at
https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes.

QC Validator collects and sends no personal data and none of your files: the analysis, the player and
the reports run on your Mac (reading burned-in subtitles uses macOS's own OCR, offline). It only goes online to check for updates and download FFmpeg (from GitHub).

## Terms of use and trademarks

The app is free and provided as is, without warranty of any kind, express or implied; you use it at your own
risk. The reports, the certificate and the checks it produces are technical support: they do not replace the
destination platform's QC or the deliverer's own review, and the final check of each delivery is the
responsibility of whoever makes it. Use the app only with material you have the right to use. Trademarks
mentioned follow the non-affiliation notice in **Credits and notices**.

## Support

Like the app? You can support its development with a coffee: https://buymeacoffee.com/guidelamuta (also in **Help → Support with a coffee**). It is optional: the app is and stays free.
