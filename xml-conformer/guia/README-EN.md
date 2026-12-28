# XML Conformer

**Converts Premiere, Final Cut, Avid, Resolve and EDL timelines into an XML that DaVinci Resolve imports without getting scale, speed and transitions wrong.**

*macOS 14 (Sonoma) or later · Apple silicon Mac*

It takes timelines from **Premiere Pro** (FCP7 XML or the **.prproj** project itself), **Final Cut
Pro** (FCPXML or .fcpxmld), **Avid Media Composer** (AAF), **DaVinci Resolve** (**.drt** timeline)
and **CMX3600 EDL**. Next to the XML comes a report with the settings the Resolve project needs and
the list of what to check. With the **Open in Resolve** button, the app imports everything into the
open project. The interface is in Portuguese and English (**Settings… ⌘,** → Idioma / Language).

---

## Install

1. Open the `.dmg` and drag **XML Conformer** into the **Applications** folder. If a version is
   already there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature: go
   to **System Settings → Privacy & Security** and click **Open Anyway**. On macOS 14 or earlier,
   just right-click the app → **Open** → **Open**. After that it opens normally.

   Or, once and for all, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/XML Conformer.app"
   ```

## Updates

The app looks for a new version once a day. When it finds one, it shows what changed and asks
whether to install it; it updates itself and opens again. To check right away: menu
**XML Conformer → Check for Updates…**. To turn automatic checking on or off:
**XML Conformer → Settings…** (⌘,).

---

## How to use

1. On the **Files** page (⌘1), drag the files onto the window (or onto the app icon in the Dock) or click **Add…** (⌘O). Accepted: XML timeline, .prproj project, FCPXML, AAF, Resolve .drt or EDL; optionally the Premiere .txt and the sequence's exported video, to check the conversion (see below).
   - The queue shows each file's type, the details (FPS, resolution, start TC) and, after converting, the **Status** (✓ Done, with warnings or ✕ Error).
   - **Recent** and File → Open Recent bring back the last timelines. Delete (or ⌘⌫) removes the selection from the queue; **Clear** empties it.
   - The **Log**, below the queue, is a collapsible section with the step-by-step (errors in red, warnings in orange); it opens by itself when there is an error.
2. The settings are on the other sidebar pages (⌘2 to ⌘7 in the View menu):
   - **Conversion:** where to save, sequence, Resolve Input Scaling and Premiere scale.
   - **Output format:** resolution, window in the offline, masks and FPS.
   - **Originals:** folder with the camera originals.
   - **Export check:** points per clip, 100% of frames, rebuild framing and OCR.
   - **Generated files:** markers, audio, EDL and report formats.
   - **Result:** one row per converted timeline, with clips, speed, framing, transitions and what to check. Double-click opens the report.

   The header holds the **Preset**: the ones marked ★ come with the app (Default, DCP 24 fps, Full check); **Save…** keeps the current settings under a name and **Delete** removes one of yours. A preset keeps format, FPS, export check and generated files, not the folders. When the settings match no preset, the box shows **Custom**; if they match one again, its name comes back.

   The “Will generate” line in the footer sums up what is on without opening each page. The Input Scaling default is "Scale entire image to fit". The app saves the settings on every change (in `~/Library/Application Support/XML Conformer/`) and always opens the way you left it. In **Settings… ⌘,** you can also turn on the system notification when a conversion ends with the app in the background, and reveal the result in Finder.
3. Click **Convert** (⌘↩). The footer shows the step, the percentage and the time left, and the Dock icon shows the percentage (and a ✓ if it ends with the app in the background). During the conversion the button becomes **Cancel** (⌘.): it stops right away, ends the running ffmpeg processes and keeps what was already written (the timeline in progress is not written). Next to the source (or in the chosen folder) you get:
   - `<name>_RESOLVE.xml`, the file to import into Resolve;
   - `<name>_RESOLVE_relatorio.html` / `.json` / `.txt`, with the project settings, the import step-by-step and the list of what to check.
   If two files in the queue (or two sequences) have the same name and the same output folder, the second one is saved as `<name> 2_RESOLVE…`.

   The footer's **Open** button goes to the report, the XML in Finder or the output folder. With BetterInfo installed, **Show the media in BetterInfo** (on the result page) opens the technical sheet of each media file of the timeline (above 20 files it asks first).
4. Click **Open in Resolve** (⇧⌘R, also in the footer, the Result page and the row's context menu), or do it by hand following the report's step-by-step: project settings and then File > Import > Timeline.

### Open in Resolve

Imports the generated XML into the open DaVinci Resolve project with the right settings. Resolve must be open with **Preferences > System > General > External scripting using: Local**.

- **Project without timelines:** the app sets resolution, FPS, Input Scaling and **Mixed frame rate format = Final Cut Pro 7** before importing.
- **Project with timelines at the same FPS:** the timeline gets its own settings (the XML's resolution and Input Scaling); the project resolution is put back. A repeated name gets “ 2”, “ 3”…
- **Project at another FPS:** Resolve can't change the FPS of a project that has timelines, and the edit would come out wrong. The app asks to create a new project named after the timeline (saving the current one first).
- **Media not reachable:** when importing by script, Resolve drops clips whose media doesn't exist (they don't come in offline). So the app lists the missing media and asks first:
  - **Search a Folder…** looks for the files by name, in subfolders too. With two of the same name (the C0001.MP4 on every card), it keeps the one in the same parent folders as the original (card, reel). Two identical copies of the same file (same size and content) are both fine; different files with no way to tell which is right are not relinked, and the log says so. The generated XML doesn't change: Resolve gets a copy with the paths found.
  - Project gathered by Premiere's **Project Manager**: the trimmed copies get another name (`X.mov.mov`, `X.mov_001.mov`) and another TC, and a search by name can't find them. When the search finds only those copies, the app offers **Convert again and open**: it sets the folder as the **Originals folder**, converts again (linking each clip to the right copy by TC) and opens it in Resolve.
  - **Import without them:** those clips are left out, and the log names them.
- **Rendering:** if Resolve is rendering, the app touches nothing and asks you to try later.
- **Project never saved** (the “Untitled Project” of a freshly opened Resolve): the app imports but doesn't save (Resolve would ask for a name in a window); the log reminds you to save.

After importing, the app also:

- **Turns on flip and frame blending** on the clips that need them (the XML doesn't carry flip). This includes a flip the check found in the export.
- **Adds colored markers** to the timeline:
  - **red:** the image doesn't match the export;
  - **yellow:** item to check;
  - **purple:** title or generator;
  - **cyan:** approximated transition (Zoom and others with no equivalent become Cross Dissolve; Push, Slide and Morph Cut only when Resolve refused the swap).
  
  A marker from the original edit is not replaced: the new one goes on the next frame.
- **Swaps the transitions the XML can't carry:** Push, Slide (and Split) and Morph Cut go in the XML as Cross Dissolve and, after the import, become Resolve's Push, Slide, Split and Smooth Cut, with the same duration and the same place relative to the cut. The direction is Resolve's default: check it in the Inspector. Zoom has no Resolve equivalent and stays a Cross Dissolve.
- **Sets Pixel Aspect Ratio 1.33** on HDV 24p media (.m2t), which Resolve reads as 1.778 (squashed image).
- **Checks the source** of each clip in Resolve. A clip that came in at the wrong frame gets a red marker. Media that Resolve reads at another FPS (HDV 24p comes in at 29.97) is left out of this check.

With the reference export in the conversion, it also does the following (each one can be turned off in **When opening in Resolve** on the Result page):

- **Export on a reference track:** the export goes on a “REF export” track on top, in **Difference** mode and disabled. Enable the track: where the edit matches the export the image goes black, and whatever doesn't match shows up bright.
- **Cover titles with the export:** where there was a title or generator, that stretch of the export goes on a “Titles (export)” track. The timeline comes out complete for review; swap in Resolve titles later.
- **Check in Resolve:** the app grabs one frame of each clip from Resolve itself and compares it with the export (up to 400 points, away from transitions and titles). The footer shows the progress, and **Cancel** stops the check; the imported timeline stays. An offset point gets a red marker with the slip to make, and a similar but not equal one (framing, color, effect) gets a yellow one. Meanwhile Resolve goes to the Edit page and the playhead moves on its own.

The export only counts while the timeline still matches it: with a different output FPS or resolution, these three are skipped and the log says so.

**Drop on the Dock icon:** with an empty queue, dropping a timeline on the app icon (or using Finder's “Open With”) converts with the current settings and, if one timeline comes out, opens it in Resolve. With a busy queue, the file just joins the queue. Turn it off in **Settings**.

### Premiere project (.prproj), Resolve timeline (.drt) and EDL

- **Premiere project (.prproj):** each sequence becomes a timeline (sequences that only appear nested inside others are left out). The project keeps what the XML loses: the real scale and position, flip, exact speed, the pixel aspect and original size when the edit was done on proxies, and the names of effects that do not carry over.
- **Resolve timeline (.drt):** reads cuts, source, TC, transitions, speed (ramp, reverse, freeze), zoom, position, rotation, crop, opacity and fades. The .drt does not store the timeline resolution: the most-used media's is taken and the report says so. Resolve 21.2 fractional frames ("integer|fraction") are read.
- **Several sequences:** a project, AAF or FCPXML with several sequences converts all of them; type part of the name in **Sequence** to choose.
- **CMX3600 EDL:** reads cuts, dissolves and speed (M2). The EDL carries no scale or path, so use the Originals folder to link the media.

### Premiere scale

Premiere's XML does not say whether a clip uses **Scale to Frame Size** or **native pixels**, and does not even write the scale when it was not changed. In **Automatic** mode the app decides clip by clip (the reading that makes the image cover the frame; otherwise the rule the sequence itself shows) and the report gives each decision. You can force either one in the options.

### Premiere XML + "FCP Translation Results" .txt

When exporting the XML, Premiere saves a `.txt` named "FCP Translation Results <date>". It is the only record of what it **did not export**: flip, burn-in, effects, swapped transitions. Add both together: the `.txt` is paired with the XML in the same folder (and is added by itself if it is there). Each item not exported becomes a line in "Items to check" and a marker on the timeline.

### Check against the reference export (Premiere video)

Add the sequence video exported from Premiere (.mp4/.mov, from the start of the sequence) next to the XML. If it has the same name as the XML, it is added by itself.

- Each video clip is compared with the export at up to 3 points (or as many as you set, up to 20): the original media, with the XML's scale, position, rotation and crop, against the export frame.
- It searches ±30 frames and tests the mirrored image: it finds **flips** the XML did not carry and **sources offset in time**, and gives the "slip" in media frames.
- Each finding becomes a yellow marker and a line in "Items to check"; the report gets a "Check against the reference export" section.
- **100% of frames** compares every frame of each clip and shows the stretches where the source is offset (slower).
- **Rebuild framing** measures, against the export, the zoom and position that make the media match for clips whose framing the XML/.drt did not carry (Transform, punch-in, push-in) and writes them to the clip, animated when it changes.
- **Read burnt-in timecode (OCR)** reads the export's burn-in with macOS text recognition: the timeline TC tells where the export starts, and each clip's source TC is compared with the XML's.

### Output FPS

Choose 23.976 / 24 / 25 / 29.97 / 30 / 47.952 / 48 / 50 / 59.94 / 60. **Frame by frame** keeps the same frames and changes the duration (23.976 → 24 for DCP; audio changes pitch, redo it in Fairlight). **Keep duration** moves cuts to the nearest frame and keeps media in real time.

### Originals folder (relink to camera originals, including RAW)

Point **Originals folder** at the camera originals (subfolders allowed): R3D, BRAW, ARRIRAW, Canon RAW, Nikon N-RAW, MXF, MOV, MP4. Matches by clip, file or reel name; when the original starts at another timecode, the source is adjusted; with the original's resolution read, the scale is converted to keep the framing. Audio stays on the XML's file when it exists.

### Output resolution (offline with a mask → final window)

Choose a preset or type a resolution (UHD, DCI 4K Full/Flat/Scope, 2K, UHD 2.39/1.85 or Custom). The area inside the offline's mask becomes the whole frame and every clip's scale, position, anchor and keyframes are recalculated to keep exactly the same framing. **Remove mask/letterbox layers** removes the mask clips.

## What Resolve gets wrong by itself and the conformer fixes

Checked in Resolve frame by frame with test media that has the frame number in the image:

- media at a different resolution from the timeline (the Premiere scale applied on top of Input Scaling);
- Premiere transitions without an FCP7 name (Dip to Black, Film Dissolve, Morph Cut…), and Push/Slide/Zoom that Resolve does not import from XML (they go as Cross Dissolve and are flagged);
- FCPXML speed ramps with the wrong source; 25p/30p media on a 24p timeline;
- horizontal position of media with a different aspect ratio; clips glued to a transition;
- position of media at a different resolution from the sequence; iPhone variable-frame-rate video;
- reverse starting one frame early and freezes that "walk"; paths with "#";
- Premiere constant speed read from the rounded graph instead of the exact ticks; reversed clips;
- nested sequences used in more than one place; media collected by Premiere's Project Manager;
- HDV 24p (.m2t, 2:3 pulldown); non-uniform Premiere scale (Distort).

## Current limits

- **Titles, graphics and effects** (Essential Graphics, Lumetri, plug-ins) do not carry over: each one becomes a marker and a report line.
- **Avid:** FrameFlex/Reformat and Resize/PIP/3D Warp are converted approximately; the blanking mask and SubCap subtitles come in as warnings.
- **Final Cut:** multicam uses the active angle (picture and sound); compound clips go as nested sequences.
- **Speed on a nested sequence or compound clip** does not go through the XML: the clip goes at 100% with a warning, to redo in Resolve.
- **Smooth (bezier) ramps** are sampled frame by frame. The curve is the same, but Resolve shows many points. Removing points isn't worth it: Resolve picks the media frame by hundredths of a frame, and a curve with fewer points (within 1/20 of a frame of the original) already showed another frame in a test.

## Command line

The app accepts these arguments (automation):

```
open -a "XML Conformer" --args --lang pt|en --add <files…> --convert
```

The conversion engine also runs on its own from the source code:

```
python3 xml_conformer.py --cli timeline.xml ["FCP Translation Results ….txt"] [export.mp4] [--brutas pasta] [--ocr] [--edl] [--pontos 3] [--todos-quadros] [--reenquadrar] [--sequencia nome] [--fps-saida 24 --fps-modo quadro|duracao] [-o pasta] [--escala-premiere auto|native|fit]
        [--resolucao "DCI 4K Scope 4096×1716" | --resolucao 3840x2160] [--janela 1920x804] [--manter-mascaras]
```

## Where files are kept

What the app keeps is in **Documents/XML Conformer**, easy to find, change or delete:

- **Presets:** your own presets, one .json file each. You can copy them to another Mac or delete them in the Finder (the app reads the folder when it opens).

Downloaded programs (FFmpeg) are kept in `~/Library/Application Support/Onda Apps/Componentes`, because they serve all the Onda Apps. **Settings › Files** shows or deletes those folders.

If you had presets in an earlier version, the app moves them to the new folder by itself. The first time it uses Documents, macOS may ask for permission: click **Allow**.

## Requirements

- Mac with Apple silicon and macOS 14 (Sonoma) or later.
- **On first launch**, the app downloads FFmpeg (only once, about 27 MB; needs internet).
  It goes into a folder shared by the Onda Apps, so the other apps find it too.
- **Open in Resolve**: DaVinci Resolve open, with **Preferences > System > General > External
  scripting using: Local**.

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
