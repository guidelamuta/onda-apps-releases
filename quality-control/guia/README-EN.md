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
   it is an Error ("Missing version"). A not-ordered one leaves the findings list at once. Several
   deliveries for overnight? **Delivery queue…** (next to "Open a single file…") queues the folders: each
   is opened, analysed with the current preset and, with **Make the reports** on, gets the reports ticked
   on the Report page; each one's _QC stays in its own folder. Speech without Whisper downloaded is left
   out, without asking. On the same card, **Watch a folder…**: each new subfolder arriving inside it, once
   it stops growing (copy finished), joins the queue and runs on its own while the app is open. What was
   already there when you chose the folder is left out. Have the
   client's delivery spreadsheet? **Import spreadsheet…** (CSV, TSV or XLSX) reads the rows that name a
   format (codec or DCP, with resolution) and the language (PT-EN, "EN subs", "textless") and fills in the
   matrix, with what the sheet doesn't name as not ordered; check it and tick **Matrix confirmed**. A row with no
   language, for a trailer or with a specification is left out. Loudness, true peak, LRA, characters
   per second and per line written there go into the preset (it becomes Custom; save it with a name in
   the Presets tab). The master's row is left out, as in the matrix. Click **Analyse** (⌘↩).
3. **Presets (⌘2):** choose what the analysis checks, with which values, and what goes in the report.
   Each group of checks has two switches, **Check** and **In the report**. Under **Values** you adjust
   the group's limits (required loudness and true peak, maximum chroma, macroblocking, blur, silence,
   CPS and characters per line, the funding call's minimum bitrate and delivery media — FAT32 and pen
   drive or disk capacity…) and read the fixed values, which don't change. Under Format sits the
   destination's **file policy**: codec, minimum ProRes, maximum GOP, chroma, bit depth, resolution (exact or minimum), frame
   rate and sound tracks of the versions and the master; each item outside it is an Error. The master is left out only when
   it is the reference for another version that meets the request, or when another codec is asked for (the ProRes next to the
   H.264 versions). The **timecode where the film starts** and the **slate before the film** sit there too: with 01:00:00:00 and
   10 s, the file has to start at 00:59:50:00 with a slate (read by OCR). Under Subtitles, **subtitles without formatting** warns
   about SRT or WebVTT with italics, bold, colour or position. Under Inventory, **characters in the file name** gives an
   Error on names with spaces, accents or periods (Prime Video), or with spaces only (Apple TV). Under Events, **require a black
   frame at the start and end** is on by default in Apple TV. Netflix and Disney already carry ProRes 422 HQ, the usual ask for file delivery (outside IMF);
   check the client's spec. Under DCP, **KDM: minimum validity from today**: the delivery's KDMs (XML) are
   found on their own and checked against the DCP's CPL (opens the right CPL and has every key), the date
   (expired is an Error) and, with the server certificate (.pem/.crt) in the delivery, the recipient. An
   encrypted DCP has no picture and sound measured. Under Comparison, **Require textless at the end of the master**: no textless at
   the end and no textless file is an Error. With or without it, textless at the end of the master is found
   on its own and listed with each shot's place in the programme; textless shorter than its shot, or with no
   match in the programme, is a Warning. Presets with ★ come
   with the app: Complete, Fast, File and format only and one per destination (Netflix, EBU, Brazil
   free-to-air TV, Cinema…), which already carry that destination's required loudness and rules. There
   is no separate "target": the destination is the preset itself. **Prime Video**, **Apple TV** and
   **Brazilian broadcast TV (1080i 29.97 file)** come from what is public: the first two only set the file (ProRes 422
   HQ and the name; for Apple, also the black frame at each end), because the public page gives no loudness; the TV one follows a delivery company's guide, and each broadcaster
   has its own rules. Always check the client's spec. **Read document…** reads the funding call or the distributor's
   spec (PDF, even scanned, DOCX, RTF, TXT or XLSX) and proposes the values and requested versions, each with the page
   and sentence it came from; untick what doesn't apply and apply. Change what you like and use
   **Save…** to keep yours in `Documents/QC Validator/Presets`, one file per preset.
4. **Findings (⌘3):** each finding has a level (**Error**, **Attention**, **Info**), file, TC, what it
   is and why it matters. Decide: **Fix**, **Tell client** or **Intentional**, with a note if you
   like. The ▶︎ opens the finding in the player. A decision you repeat on every delivery (say, the DCP
   3 dB lower on purpose)? Mark it Intentional and click the bookmark: it becomes a **house rule** and,
   in later analyses, that kind of finding comes in already marked Intentional. With **Client /
   destination** filled in the delivery header, the rule applies only to that client; with no client, to
   all. The list is in Settings, where each rule switches between "one client only" and "all".
   With the keyboard: ↑ ↓ pick a finding and **1**, **2** and **3** decide (Fix, Tell client,
   Intentional), moving to the next. An alert that doesn't apply (false positive, a file that isn't part
   of the delivery)? Delete it with the trash button; **Restore deleted** brings it back. A wrong measured
   value (loudness measured on another system, a count you checked)? The **pencil** corrects it by hand: the
   report shows "Edited: value — measured: …", with who and when in qc.json. Right-click on
   findings and files for Show in Finder, Copy TC, Copy path, Decide and more. With BetterInfo installed,
   **Show in BetterInfo** opens the full technical sheet of a media file.
   **Copy message** (next to the filters) copies ready-made text for e-mail or WhatsApp with everything marked Fix
   (a request to correct) or Tell client (a notice), in Portuguese or English, by file, with TC and your note.
   The note goes as you wrote it, untranslated.
   **Client notes…** (in the summary, next to History…) reads the list of comments the client sent and puts each one at its timecode,
   as a note: Resolve (EDL), Premiere and Avid (TXT) markers, Frame.io CSV, a spreadsheet (CSV or XLSX, with a timecode
   column and a comment column) or text, DOCX and PDF where the line starts with the time. The app works out whether the
   list counts from the file's timecode, from zero or from another whole hour and says which; check the list, untick what
   you don't want and import. Times outside the file are shown apart and left out. It also reads a distributor's quality
   control report in XLSX; informational rows (logo, title card) come unticked and, if imported, enter as Info.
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

### Player tools

On the row under the file name, each tool turns on and off with a click:

- **Waveform and vector:** luma waveform (code values 0–255, lines at 16 and 235) and vectorscope (Cb × Cr,
  with the 75 % bar targets) of the frame on screen, paused or playing.
- **Meters:** momentary loudness (400 ms, BS.1770, the same numbers as ffmpeg), true peak and the level of each
  channel in the file, not of the mix the Mac plays. Click a channel name (L, R, C, LFE…) to hear only it
  (**solo**); again to hear all. A sound finding about one channel (DC offset, silent channel…) opens with that
  channel soloed.
- **Four corners:** the four corners of the frame magnified, at full resolution, over the video: edges, logos,
  misplaced subtitles, dead pixels.
- **Wipe A/B:** on a version, the master is left of the divider and the version on the right, on the same frame
  (the offset measured by Comparison is already taken out, stretch by stretch when the edit differs; where the
  version has extra picture, the master waits). Drag the divider. Works with MOV, MP4, MXF,
  image sequences and DCP, on both sides; on a DCP, the master shows at its exact place inside the frame (1.78 in a
  1.85 DCP, for example). When paused, both sides show the same frame; when playing, they may differ by 1 or 2. Needs
  an analysis with Comparison.
- **Graphs:** under the timeline, minimum and maximum luma (red tick = outside 16–235), saturation and brightness
  change between frames along the whole file, from the last analysis. Click to go there.

**Check** (top right) opens the visual QC checklist for the file: picture, sound, subtitles and accessibility,
each item OK, Problem or N/A, in linear or sampling mode. It is kept in the QC project and goes into the errors
report, in the "Visual check" block, with who marked it and when.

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
- **Checked:** before it counts, the app checks frames, audio tracks, subtitles and TC, and reads the 1-1-1 back. If
  anything doesn't match, or the file has a track that would be lost in the copy, nothing changes and the app says why.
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

## Fix loudness

On a loudness finding outside the preset's target, the speaker button makes a **copy with corrected loudness**:
gain only, track by track, up to the target (ITU-R BS.1770), with no compressor or limiter, so the mix doesn't
change. If the full gain would push the true peak above the preset's maximum (−1 dBTP when the preset has none), it
stops at the limit and the app says how far short it is: reaching the target needs a limiter in the mix. The
picture is copied without re-encoding; the sound is rewritten in the same format (same PCM; AAC, AC-3 and E-AC-3
at the same bitrate, one more generation of loss). The copy goes to `_QC/copias/` (outside the delivery, so the next scan doesn't count it as a version), with the target in its
name (e.g. `_-27LUFS`), and is measured again before it counts; the original is not touched. Targets measured on
dialogue only (Netflix, Disney 5.1) are left out: the whole-programme reading can't set the gain.

## Fix levels, gamut, pixel aspect, field order and subtitle timing

Findings with a mechanical fix get the **wand** button, which makes a corrected copy in `_QC/copias/` (the
original is not touched):

- **Out-of-range levels and gamut** (ProRes, H.264, H.265; SDR, no alpha): the picture goes through RGB and back,
  whatever was outside 0–100% in R, G or B is clipped and levels end up in 16–235 (chroma 16–240), like a broadcast
  legalizer: blown highlights don't come back. The picture is re-encoded in the same codec (ProRes in the same
  profile; H.264 and H.265 at high quality); sound, subtitles and TC are copied. The copy (suffix `_LEGAL`) is
  measured before it counts: in H.264/H.265, noise and grain can go slightly over the limit again in the re-encode,
  and the app says how much is left. Saturation above the QCTools limit is not included: saturated colour inside
  valid RGB is not a gamut error.
- **Non-square pixels** in a standard frame size (MOV and MP4) and **field order** tagged wrong (ProRes in MOV):
  only the tag changes, with no re-encode (suffix `_TAG`), and the copy is read back before it counts. In H.264 the
  field order lives in the video itself and can't be changed without re-encoding.
- **Out-of-sync subtitles** (SRT and WebVTT): fixed delay, subtitles made for another frame rate and stretches out of
  place, using what the analysis measured from the speech, and subtitles that count from 01:00:00 for a video that starts at 00:00:00. Only the times change: text, numbering, italics and position
  stay as they are, and the copy (suffix `_CORRIGIDA`) comes out in UTF-8, also for subtitles in another encoding. The
  measurement is accurate to ±0.5 s: in the window you can adjust the shift and turn a stretch off before making it. Check the copy in the player.

## Reports

Everything goes to `_QC/relatorios/`, in English or Portuguese (independent of the window language):

- **Error report** (PDF and HTML, with the same content): it opens with a dark band with the icon, the
  delivery's name and the result seal (Passed, With warnings or With errors), and the general information with
  the counts table beside it. Then the open points, those reported to the client and the intentional ones,
  grouped by the check that found them (Format, Loudness, Subtitles…), with TC, level seal, description, note
  and evidence frame; at the end, the checks that ran and passed with no problem. The other reports (client,
  certificate, technical sheet, loudness, storyboard and subtitles) open with the same band. It comes with a **CSV** and, in
  `relatorios/markers/` (`marcadores/` in Portuguese), each file's **markers** for DaVinci Resolve (EDL:
  *Timeline › Import › Timeline Markers from EDL*), Premiere (XML: *File › Import*) and Avid (TXT:
  *Markers › Import*).
- **Client report** (PDF): only the points marked Tell client, with TC, note and frame.
- **Correction request** (PDF): only the points marked Fix, grouped by file, with TC, note and frame, to send to whoever
  will correct them. The other findings and the delivery's counts don't appear.
- **Technical validation certificate** (PDF): only when the delivery is validated. Lists the files
  with MD5, the notes reported to the client, what was checked (only what ran in this analysis) and what was not. It is **verifiable**: it
  carries the delivery fingerprint (SHA-256 of the MD5 manifest of every file) and a QR with title, date, number
  of files and the fingerprint; the manifest (`…_manifesto.md5`) comes next to the PDF. The recipient checks each
  file with `md5sum -c` (on macOS, `md5 -r` gives the hash in the same format) and the manifest with `shasum -a 256`; a file with no hash (DCP, image sequence) is left out, and the certificate says which. **Sign…**, next to
  the PDF, makes a signed copy with a digital certificate on this Mac (ICP-Brasil or other, in Keychain Access); macOS
  itself asks for the password or PIN, and any later change to the PDF shows up in the reader.
  The certificate chain goes along; if it is not in Keychain Access, the app warns you.
- **Annexes**: technical sheet (with bitrate, GOP, a bitrate graph and the hashes) and loudness (with
  market references for comparison).
- **Technical Analysis Sheet** (PDF), in the layout of the Cinemateca Brasileira report (legal deposit): one
  block per material (picture master, sound copy, DCP, exhibition and access copies, audio description, sign
  language, subtitles), with file and picture resolution, mask, bit depth, colour space, TC in and out, sound and,
  for the DCP, the channel-by-channel assignment with the measured level of each channel (AD on 8, sign language
  on 15). It is for checking before sending; it does not replace the Cinemateca report.
- **Storyboard** (PDF): one frame per shot of the master, with the TC.
- **Chapters**: the file's own chapters or, without them, points suggested at scene cuts every 10 min,
  with TC (`chapters.txt` and `.xml`) and a picture of each.
- **Burned-in subtitles per version** (PDF): the same subtitle at 4 moments in every version and DCP, with
  the language the OCR read; what doesn't match is marked "to check". The same grid is on the Findings page.
- **Findings as JSON and XML**, for spreadsheets and other systems.
- **Measurements for QCTools** (optional): one `.qctools.xml.gz` per video in `_QC/qctools`, to open in QCTools without
  it reading the file again. It is one more pass per video, so it takes a while.
- **Hash files** (optional): an md5sum-format `.md5` next to each video, sound and subtitle file, as
  funding calls and archives ask for, plus `.sha1` and `.xxhash` if turned on. For a DCP, next to the
  folder, listing the MXF and XML (nothing is written inside the DCP). A hash file that already exists and does not
  match is never replaced: the app warns you and leaves it as it was.
- **Speech (Whisper)**: the app listens to the master's sound on this Mac, offline, and flags speech without a
  subtitle (with the text heard), late or early subtitles (delay measured), subtitles with no speech nearby and
  sound in another language. It also finds a subtitle timed for another frame rate, which slides through the
  film (a 25 or 23.976 SRT on a 24 film: it says which fps it came from and how far off it ends; an Error from 1 s, a
  Warning below, and nothing under 0.5 s, as in a 10-min short at 23.976), and a stretch
  out of place while the rest is right (a subtitle from another cut), with the TC where it starts and ends.
  Short stretches (under about 3 min) or under 1.5 s off are below Whisper's accuracy; the exception is a subtitle in
  the sound's own language, where the app compares the text and finds as few as 3 subtitles in a row out of place, from 0.8 s. A translation made on top
  of it is compared with it, subtitle by subtitle, which works in films with little dialogue.
  Without one, the translated subtitle is compared with the speech by the meaning of the sentences, with macOS's own text
  model (14 or newer; Latin-script languages, no network): it finds most stretches out of place from about 20 subtitles
  up, with an approximate shift, so the warning says "probably" and does not go into the corrected copy. Short stretches
  and scenes with little dialogue slip by more often. On macOS 13 only the English subtitle is checked, against the speech
  translated by Whisper (a few more minutes on a feature, first analysis only), and it finds less. The app also finds the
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
  More speech checks: the language of every sound track of every version (3 stretches of 20 s per track, a
  Warning when 2 of the 3 speak another language than the file name's or the track's tag: a swapped dub, PT × ES);
  speech in the M&E that is also in the master's dialogue at the same point (a Warning, with the list of
  stretches: leaked dialogue stays under the dubbed voice; songs with lyrics are normal in an M&E); and each
  dubbed version against the original by where the lines start (the mouth opens when the line starts), with
  the whole dub late or early or a stretch out of place (a dub cut against another edit), always as a Warning; when the
  file name has a single language (FILM_EN), the sound's language is the one Whisper hears. A
  subtitle in the sound's own language (SDH, LSE, PT over PT) is compared word by word with what Whisper hears,
  and runs of 3 or more subtitles that don't match go to a review list (Info: Whisper gets overlapping dialogue
  and crowds wrong).
  On the first analysis with the Speech group, the app asks before downloading the
  Whisper component (≈ 540 MB, once only); "Not now" skips Speech until you reopen the app.
- **★ Cinemateca Brasileira (legal deposit)**: checks the delivery against the 2025 legal deposit manual:
  per-reel DPX/EXR/TIFF sequence master (or FFV1 MKV for TV), DCI container, 24 fps, start picture
  86400 × reel, 48/96 kHz 24-bit WAV, unencrypted SMPTE 5.1/7.1 DCP at 150–250 Mbit/s, mono AD,
  MXF/ProRes sign language without alpha, per-reel SRT/XML subtitles, folder and file naming, drive up to 80%.
- **★ Brazilian cinema (distribution and funding)**: requires the three accessibility features that ANCINE and
  publicly funded calls ask for (audio description, Libras sign language and Portuguese SDH; a separate file, an AD
  track in a version, DCP channels 8 and 15 or a Portuguese CCAP all count) and reads the master's credits looking
  for the CPB (Brazilian Product Certificate) number, ANCINE, FSA and the age rating. No CPB read is a warning:
  small type can escape OCR, so check in the player.
- **Head: bars and tone** (Presets tab, Black, freeze, flash and flicker group): the app finds standard colour bars
  (SMPTE, EBU, ARIB) and the 1 kHz tone at the head, measures the tone level and looks for the slate. With nothing
  chosen, it shows a summary of the head. With **require**, missing bars, tone outside the bars, bars shorter than
  asked, tone off the asked level (±1 dB) and bars after the slate are errors. With **forbid** (★ Netflix comes set
  that way), bars or tone at the head are errors. Black right after the bars counts as head, not as black in the
  programme.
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
  Loose files at the root go into `<delivery>.md5`. The two hash items and the ASC MHL are the only ones written
  outside `_QC`.

**Check the copy:** after copying the delivery to the client's drive (or when receiving one), *Check*
recomputes each file and compares it with the `.md5`, `.sha1`, `.sha256` and `.xxhash` files in the folder, with
the ASC MHL and with the analysis hashes. A line that can't be read is listed as not checked. The result shows on screen and in a `.txt` in
`_QC/relatorios/`.

**Make an ASC MHL:** the *Make ASC MHL…* button writes the hash list in the ASC standard, which other copy programs can
check. The app shows where first: an `ascmhl` folder inside the delivery (with the two hash items above, it is all
the app writes outside `_QC`, always at your request). Every file is included, except `_QC` and hidden system files. Asking again
adds a generation: everything is read again and compared with the first hashes, and what changed or is gone shows in the log.
If an old manifest was changed, or a subfolder has its own ASC MHL, the app does not write.

**History:** *History…*, on the Findings page and in the View menu, shows the errors that come up most per client or per
vendor, counting Errors not marked as intentional and Warnings marked to fix or report. The client comes from the
report header; the vendor is typed there. It stays on this Mac, in `Documentos/QC Validator/Histórico`: it goes
neither into the reports, the certificate nor the delivery folder. You can turn it off, remove a delivery or delete everything.

The certificate states what the app checked and does not replace the destination platform's QC or
certifications required by regulation.

## What the app checks

| Area | Checks |
|---|---|
| Inventory | DPX/EXR sequences frame by frame (missing, empty or cut frames, header or size that changes, reel frame total against the master), empty files, cloud-only files, files that won't open, duplicates (same size), files written later, non-standard names, versions that seem missing, junk (temporary files, copies and hidden items that would be copied along, like Resilio's .sync folder and .VolumeIcon.icns) |
| Format | container vs essence (extension that doesn't match the format, MP4 with a .mov extension, header frames vs counted frames, a file that ends before its header says, variable frame rate, disabled picture or sound track), sound track language tag vs the name, long GOP, bitrate far below sibling versions, duration and frames vs the master, frame rate (23.976 × 24 is recorded, not an error), start TC, invalid, conflicting or non-continuous TC, resolution, aspect ratio, interlacing (read in the picture, not just the tag: an interlaced picture with no tag or tagged progressive is an Error when the three samples, at 25, 50 and 75 % of the film, agree, and a Warning when only part is interlaced, such as archive footage in a documentary; an interlaced tag on a progressive picture is just Info), colour tags (missing, different, contradictory), HDR without metadata, audio channels, audio shorter or longer than the video |
| Picture | Textless frame by frame against the texted master (where it differs: text is Info with the stretches; different picture, an isolated swapped or corrupt frame and a Textless identical to the master are Error; different colour is Attention), black and freeze of 2 s or more (a very dark shot with some bright point becomes Info), flash frames (a frame from another shot is an Error; a flash showing the same shot as its neighbours, such as a torch or lightning, is a Warning), flicker (brightness pulsing frame to frame), levels outside the EBU R103 range (5–246 in 8-bit, up to 1% of the frame), active area, black borders from a wrong scale (black on all four sides, thin edge line, unequal bars, non-standard ratio); window burn-in TC (Error) and work-copy marks ("TEMP", "WIP", "PREVIEW", "NOT FOR DISTRIBUTION": Warning) read by macOS OCR in 12 frames, and text fixed through the whole film (logo, watermark: Info), except in files with REF, PREVIEW, WIP or TC in the name; slate read at the head (up to 60 s) with title and duration against the name and the file (Warning); cadence (6 stretches of 10 s): 3:2 pulldown made by repeating frames, frame rate converted by repeating 1 frame every N (Warning), animation on 2s or stray repeated frames (Info); RGB gamut outside −5% to 105% on over 1% of the area (EBU R103, 16 downscaled frames) and a pixel always lit or dark in 16 frames spread through the film (Warning, with its position); TC where the end credits start and of the opening titles (light text on a dark, colourless background), which platforms ask for "Skip intro" and "Next episode" (Info, and in the technical sheet and the Cinemateca sheet; credits over picture are not recognised) |
| Sound | integrated loudness (ITU-R BS.1770; a 5.1 or 2.0 in mono WAVs, one per channel, is measured as a set; with a dialogue-measured target such as Netflix, Disney and ATSC, being outside it is Attention rather than Error, because the app measures the whole programme), LRA, true peak, silent channel, silent LFE, inverted phase, silence, 1 kHz tone left in the programme, sync pop (one-frame 1 kHz beep) at the head or tail, dual mono, DC offset, repeated stems (two files with bit-identical audio under different names, even with different headers); sound in a separate file (WAV) vs the master track with the same channels: gain, channels (swapped in a pair or in any order, like L←R, R←C, C←L) and sync |
| Comparison with the master | frames added or missing at head and tail, a different edit inside the programme (the points and how many frames; the rest is compared stretch by stretch; commercial-break black is a Warning), different picture, burned-in subtitles (measured by the white fraction in the bottom band and counted against the SRT: missing, extra, or in a version without subtitles; yellow or grey subtitles are found by reading the text, without a count), burned-in subtitle language (read by macOS OCR and compared with each SRT, also in Russian, Japanese, Chinese, Korean, Arabic, Thai and Hindi; macOS can't read Greek or Hebrew, and the app says so), sync, gain, swapped channels, loudness different between sibling versions, different active area, compression against the master (SSIM and PSNR in 10 stretches of 2 s, without the lower third: Warning below SSIM 0.93 or 32 dB on the median; one stretch much worse than the rest is Info), DCP colour (12 frames, without the lower third, against what each conversion would give from the master: no XYZ conversion or swapped levels is an Error; Rec.709 read as P3, DCI white, gamma outside 2.15 to 2.65 or colour that no conversion explains is a Warning; HDR or DPX/EXR-only masters and encrypted DCPs are left out) |
| Subtitles (SRT, WebVTT, EBU STL, SCC, TTML/IMSC/DFXP) | the tape and broadcast formats are read and checked like SRT (STL takes off the header's TCP; SCC and TTML, the 01:00:00:00 timecode; an SCC line over 32 characters is an Error; image IMSC only has its timing checked); encoding, overlaps, subtitles outside the film, readability (CPS, lines, duration), subtitles that come in or go out 1–11 frames from a shot change (Info, review list; shot changes from the master's picture analysis), style guide per language (Netflix reference: CPS, 42 characters, 5/6 s to 7 s, 2 frames between subtitles; Japanese, Chinese and Korean have lower limits: 4, 9 and 12 CPS, 13, 16 and 16 characters), typos (macOS spell checker), proper names spelled differently across languages, SDH without sound descriptions or speaker identification |
| Embedded closed captions | CEA-608 track (c608) in MOV/MP4, SMPTE 436M ANC in MXF or A53 inside the video (first 10 min only, since it needs decoding): present, empty, lines over 32 characters, text language against the version's sound and the track tag, sync and coverage against the sidecar subtitle in the same language (SDH first); with the preset option, a version with no closed captions and no .scc is an Error (a Warning in H.264, H.265 and MPEG-2, where A53 that only starts later doesn't show in the read) |
| Credits and cards | end credits read by OCR against the official list, a TXT, CSV, XLSX, DOCX, RTF or PDF in the delivery with "créditos", "credits" or "ficha técnica" in its name: names spelled differently and missing names (an institution, company or title that wasn't read is only Info, as it is usually a logo); with "cartelas" or "logos" in the name, required cards that are missing or out of order; and what changed in the credits since the previous round. Small type can escape OCR: check in the player |
| PSE (photosensitive epilepsy) | flashes, saturated red and stripes with the ITU-R BT.1702 and Ofcom maths, on the master only (a DCP is measured as if shown on a TV, with a 200 cd/m² white; for an image sequence, the video that goes with it or the frames themselves, if there is another version to compare with; on its own it is not measured), with TC; fast motion does not count as a flash; flashes just under the limit are listed as "close to the limit"; in PQ and HLG, by the signal's own light level. Always a Warning: the flash maths was compared with IRIS, Electronic Arts' open-source tool, but not yet with an official report, which is what fails a film |
| Subtitle safe area | burned-in subtitles less than 2.5% from the frame edge in 3 or more subtitles and a quarter of those read (Warning); reads up to 16 per version with OCR; DCPs are left out |
| Upscaling | a master that looks made from a lower resolution, such as 4K from HD (Info): the detail ends abruptly before the file's limit. It catches about half of the bilinear ones and one in four of the small ones (2.8K to 4K); it misses those with grain added afterwards |
| Banding and fine cadence | colour steps (Info; Warning in a version worse than the master); field-based 3:2 telecine and frames skipped at a regular interval (Warning) |
| HDR and Dolby Vision | HDR in the name of an SDR file (and the reverse), bit depth, gamut, MaxCLL and MaxFALL against the declared peak, different metadata between versions; Dolby Vision XML with gaps between shots, or a duration or frame rate that doesn't match the video or the IMF |
| Atmos (ADM BWF) | WAV with no ADM or cut short, non-standard bed, ADM tracks against the file's, 48 kHz, duration, Dolby metadata and declared loudness; loudness measured on a 5.1 render made by the app, with Dolby's automatic trim (±0.5 LU, never an Error; only for ADM with Cartesian positions, like Dolby's); level of each track, silent tracks and sync against the master's sound (an extra head is a Warning, or Info when the timecode or slate explains it). For the Renderer master (DAMF), checks that its three files are together |
| IMF | package read through ASSETMAP, PKL and CPL: missing file, wrong size or SHA-1, ranges outside the file, picture and sound of different lengths, language and supplemental version. Inside: loudness and silent channels of each sound track and, if there is a single master with the same duration and frame rate, picture stretches that differ and sound out of sync. Atmos (IAB) sound: bed channels, objects, loudness in an approximate 5.1 render (±0.5 LU margin) and sync against the package's first sound track. With Java and Photon installed by the user (the `.jar` files of Photon 4.10.8 and its libraries, in `~/Library/Application Support/Onda Apps/Componentes/photon`), Photon runs too |
| Sound: dropouts, codec and speech | digital dropouts and clicks; a single 8-channel track with 5.1 + 2.0 (each mix with its own loudness); compressed sound in a ProRes or DNx and sound codec or bit depth that differs between versions; sound that starts after the picture. With the Speech group: speech too low against music and effects (with the dialogue stem and the subtitle, also a line so buried that Whisper never heard it), loudness measured on speech only, AD over the main dialogue (with the dialogue stem) and lip sync from the mouth (needs some 60 stretches with a face talking to camera; accurate to 2–3 frames) |
| Subtitles across versions | full and partial (forced) subtitles swapped between files in the same language (an Error only when the names say both; a Warning otherwise; the gap must be 60 s and 20 subtitles), and numbers, dates and times that differ between languages at the same moment |
| Broadcast MXF | with the "Broadcast MXF" preset option: XDCAM HD422 50 (MXF OP1a, MPEG-2 4:2:2 at 50 Mb/s long GOP, 1920×1080 or 1280×720, 24-bit 48 kHz PCM in up to 8 mono tracks, timecode) or AS-11 UK DPP. AS-11 metadata is read from any MXF that has it: shim, titles and parts (Info); a missing required field, parts not numbered 1 to N, a part total or duration that doesn't add up, captions flagged but missing (or the other way round) are Errors; a primary language different from the name is a Warning |
| DCP (bitrate) | picture bitrate peak above 250 Mbit/s (error) or between 230 and 250 Mbit/s (warning, as in DCP Validator) |
| DCP | Interop, encryption, non-DCI container, DCP Validator report missing, older or for another CPL (different UUID in the JSON), the report's result (With errors becomes an error), subtitles by the ISDCF name (lowercase = burned into the picture, uppercase = track in the CPL), 5.1 channels vs the master, AD on channel 8 and sign language on channel 15 (named and carrying signal), AD level vs the delivered WAV. In a DCP with several reels, the picture and sound of every reel are measured, and play in the player, as one film; if a reel's file is missing (supplemental DCP) or a reel has another format, only one is measured, and the report says which and why.|
| DCP (subtitles and CCAP) | subtitles and CCAP inside the DCP (Interop or SMPTE, per reel) against the delivery SRT in the same language (CCAP against the SDH): fixed shift, missing or extra events and different text are Error; in or out more than 1 frame apart is Attention; encrypted subtitles are not checked (Info) |
| Other frame rate (24 ↔ 25) | a 25 fps version of a 24 or 23.976 master joins its family by frame count. Speed-up (same frames) is Info; keeping the length (repeated frames) is Attention; sound not sped up is Error; sped-up sound without pitch correction (+0.71 semitone) is Attention, preserved pitch is Info; the version SRT with an event off the master SRT frame is Attention, and no own SRT is Info |
| 2.0 × 5.1 | every 2.0 track in the family (in videos and separate WAVs; M&E, AD and sign language left out) against the folded-down 5.1, on the waveform: a channel with inverted phase, L and R swapped, centre dialogue missing and an offset 2.0 are Error; a correct Lo/Ro or Lt/Rt downmix and a separate stereo mix are Info |
| Stems × printmaster | null test: the family's stems (DX, MX, FX, Foley, BG, narration; M&E only when there is no MX and FX), as interleaved WAVs or one mono WAV per channel (…_DX_L.wav), summed against the printmaster in the same format, channel by channel and without resampling. A stem with inverted phase, a stem not in the printmaster, a stem at another level, an offset stem or printmaster and a sum that does not close (missing stem, or parts of the mix changed later, with the TC) are Error; a small unexplained difference (processing on the master) is Attention; a correct sum is Info |
| Sync pop across reels | delivery in 2+ reels: the head (2-pop) and tail pop of every reel sound file, searched in the 12 s at each edge and measured to the millisecond. A pop out of place against the other reels (1 frame or more) and sound out of sync with the "2" flash in the same reel's picture are Error; a missing pop in a reel, a pop at another level (reel gain) and an offset under one frame are Attention; identical pops in every reel are Info |
| Accessibility | sign language and audio description with duration or frame rate different from the master, sign language with alpha, total time with the interpreter off screen (Info), AD mix out of sync with the master (searched up to ±10 s); on the narration-only AD track: narration after the end of the film (Warning: the AD track may have a head the master does not) and a track that is actually the AD mix (Info); SDH that ends more than 1 min before the film's sound, such as credits with music and no subtitle (Warning); with the Speech group, the list of narrations that fall over clear dialogue, word by word with Whisper, with the narration's and the dialogue's text (Info, to listen to in the player: crowds and background chatter are acceptable, and without the dialogue-only track the app cannot tell the main dialogue from the background) |

A still shot that was really filmed (its grain keeps moving) is not a freeze, and a text card on black is Info.
Black, freezes and silences that are already in the master at the same point belong to the film:
the app flags them only in the master and, in the versions, only what differs.

**Not covered:** official PSE certification requires an approved tool (the app runs the standard's maths and flags the
stretches); Atmos loudness is an estimate (confirm it in the Dolby Atmos Renderer); DCP package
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
