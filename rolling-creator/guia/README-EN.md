# Rolling Creator

**Rolling end credits with no judder, from a tall image.**

*macOS 13 or newer · Apple Silicon Mac*

Rolling Creator turns the credits artwork (a tall image, in PNG, JPEG, TIFF or PSD) into a ProRes file
that already rolls, in the format and frame rate of the delivery. The roll always moves a whole number
of pixels per frame: the text stays sharp and steady, unlike a regular keyframe, which resamples the
image at fractional positions.

The app suggests the best speeds for the chosen artwork or hits a fixed duration, shows a preview and,
if you want, places the credits on the timeline open in DaVinci Resolve Studio.

---

## Install

1. Open the `.dmg` and drag **Rolling Creator** into the **Applications** folder. If a version is
   already there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature: go
   to **System Settings → Privacy & Security** and click **Open Anyway**. On macOS 14 or earlier,
   just right-click the app → **Open** → **Open**. After that it opens normally.

   Or, once and for all, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/Rolling Creator.app"
   ```

On first launch, the app downloads the FFmpeg shared by the Onda Apps (once, about 27 MB).

## Updates

Rolling Creator checks for new versions by itself once a day and tells you when there is one. To check
right away, use **Rolling Creator → Check for Updates…**. The version shows next to the name, at the top
of the window.

---

## How to use

The window has four pages in the sidebar (⌘1 to ⌘4), in working order:

1. **Artwork:** drag the credits image onto the window (or click the dashed area). The app reads its
   size and picks the format with the same width (for example, 4096 px → DCI 4K Scope).
2. **Frame:** check the format, the frame rate and how the credits come in and go out.
3. **Speed:** choose between **Ideal cadence** and **Fixed duration** (see below).
4. **Output:** the file only, or the file and the Resolve timeline.

Check the preview and click **Create**, at the bottom (the button is on every page).

Under the preview, next to the time:

- **Guides** (the dashed square): shows the centre of the screen, the 90 % safe area and, on frames taller
  than Scope, where a 2.39 crop would fall.
- **Full screen** (the arrows): plays the roll on a whole screen, at real size (1 pixel of the file = 1
  pixel of the screen, when it fits) and real speed, from the full-resolution artwork. With a second
  screen, it opens there. **Esc** closes, **Space** pauses, **← →** steps one frame. On a 60 Hz screen,
  24 fps has an uneven cadence (the file does not): on a 120 Hz or 48 Hz screen the motion matches the
  cinema. The motion blur is not shown here.

Hover any ⓘ to see what the option does.

## Speed

### Ideal cadence

The length follows from the speed. The app shows three choices, all at whole speeds:

- **Smoothest:** the slowest motion that still reads well (a line takes up to 16 s to cross the screen).
- **Recommended ★:** comfortable reading (7 to 11 s to cross the screen) with the calmest motion.
- **Shortest:** the shortest roll that still reads comfortably.

**All speeds** lists the others, with the length and reading time of each.

### Fixed duration

Type the length the credits must have (`4:00`, `00:04:00:00` or `240s`). The app shows:

- **Whole speed ★:** the perfect roll that fits the time; whatever is left over becomes a hold (at the
  end, at the start or half at each end);
- **Alternating steps:** alternates two step sizes (for example, 6 and 7 px) to fill almost all the
  time. Nearly smooth, but not quite as perfect as a whole speed.

Below them, the app says how much to change the **artwork's height** to fill the exact time at a whole speed,
with nothing left over (for example, `+212 px`). Add or remove that space between the blocks of text, not only
at the bottom of the artwork, and save over the file: the app reloads it and confirms when the height fits. It
only shows when the change is up to a quarter of the height.

### Motion blur

The **Motion blur** switch, on the Speed page, starts off. On, it mimics a film camera with a 180°
shutter: while the text moves, every frame gets a short trail in the direction of motion (half the step:
2.5 px at 5 px/frame), which softens the judder at 24 fps. Still frames stay sharp. The preview shows the
position without the blur; the blur is in the file. Creating with motion blur takes about twice as long.

## Movement

- **In and out:** starts on an empty screen and ends empty.
- **In and hold:** starts empty and ends with the bottom of the artwork held on screen (good for ending
  on the logo).
- **Starts on screen:** the top of the artwork shows on the first frame and it ends with the bottom of the
  artwork held.

A line under the choice sums up the chosen movement.

### Stops

When the artwork stops on screen, right under Movement you choose where it sits still:

- **Stop at the end:** **Bottom on the edge** (the bottom of the artwork touches the bottom edge) or **Last
  block centred** (the app finds the artwork's last block of text, such as the logo, and puts it in the
  middle of the screen).
- **Stop at the start** (in "Starts on screen"): **Top on the edge** or **First block centred**.
- **Nudge:** moves the stop in pixels (positive moves up, negative down). The preview jumps to the stop
  frame on every change, so you can line it up exactly.
- **Curve:** **Sharp** stops at once; **Gentle** (about 1 s) and **Very gentle** (about 2 s) slow down one
  pixel per frame at a time until they stop. Every frame still moves a whole number of pixels, so the text
  never judders. At 1 px/frame the stop is already as gentle as it gets, and with alternating steps (exact
  duration) it stays sharp.
- **Hold at the start / end (s):** seconds with the artwork still before and after the roll.
  With a hold under 1 s at a stop, the app says so next to it: there is no time to read what stays on screen.

## Background

The empty screen at the start and end (and the side strips, when the artwork is narrower than the frame)
takes the **Background** colour, on the Frame page. When you open the artwork, the app reads its edge: if it
is a single colour, it uses that colour, so the artwork comes in and goes out without a seam. You can change
it with the colour picker (with the macOS eyedropper) or go back to **Black**; **Artwork colour** goes back
to the colour it read. In ProRes 4444 the background stays transparent.

Under **Output → Advanced** you'll find interlaced mode (even speeds only)
and the file format.

## The file

- **ProRes 422 HQ** when the artwork has no transparency; **ProRes 4444 with alpha** when it does (the
  credits go over the picture). You can choose under **Output → Advanced**.
- Rec. 709 colour, at the exact frame size. The artwork is only resized by the exact multiple (see
  **The artwork**).
- The file goes next to the artwork, with the format in its name (for example,
  `End Credits - 4096x1716 24p.mov`), or in the folder chosen in **Settings**.

### Check

After creating the file, the app reads the finished video and measures, on every frame, whether the artwork is
on the right row. At the end, the bottom bar says **checked: N frames in the right place**. If a frame is out of
place, repeated or missing, the app says how many, where the first one is and how many pixels it is off, and
does not place the file in Resolve.

It usually takes much less time than creating the file. You can skip it (the file stays) or switch it off in
**Output → Advanced → Check the file**. With motion blur, it measures from each frame to the next.

### Several versions

In **Output → Versions**, click **Add a version** to create the same artwork in other formats or frame rates in
one go (for example, 24 and 25 fps, or 4K and 2K). Each version is a file of its own, made one after the other,
at the best speed for it, or with the same fixed duration (4:00 at 24 fps is still 4:00 at 25). If you picked a speed by hand, the others use the one
that reads most like it. Movement, stops, holds and motion blur are the same, and the preview shows the main one.
If you cancel halfway, the versions already done stay. If the artwork is saved again midway, the app stops and tells
you, so two artworks are never mixed.

## In DaVinci Resolve

With **File and Resolve timeline**, the app creates the file and places it on the open timeline, at the
playhead, on a new track called **Credits**. The file also goes into the Media Pool, in a **Rolling
Creator** folder. Nothing is installed in Resolve.

- **It works only with DaVinci Resolve Studio** (the free version does not allow external scripting),
  open and with external scripting on: **Preferences → System → General → External scripting using:
  Local**. With the free version, use **File only** and import the .mov.
- **Creating again:** if the credits are already on the open timeline, the app asks whether to **update the
  clip** in place (its track, position and grade stay; its length follows the file) or put them on a new track.
  A clip trimmed by hand, on a locked track or with no room to grow is not updated: the credits go on a new
  track, and the app says why. On other timelines that use the same file the picture changes, but the clip's length does
  not: check them.
- With several versions, only the main one goes to Resolve.
- **Use the Resolve timeline** reads the format and frame rate of the open timeline. If they don't match
  the app's, it warns you before creating.

Rolling Creator is not affiliated with Blackmagic Design or Apple. DaVinci Resolve is a trademark of Blackmagic
Design; ProRes is a trademark of Apple. The ProRes file is written by FFmpeg.

## The artwork

- Make the artwork **at the exact frame width** (for example, 4096 px for DCI 4K, 1920 px for HD). The
  height can be whatever it takes.
- Artwork made for another width, by an exact multiple (2K in a 4K frame, HD in UHD, or 4K in a 2K frame):
  the app offers **Fit the frame width (2×, exact)** and resizes it once, before it rolls (Lanczos to
  enlarge, an exact average to reduce). Every frame still moves whole pixels. With no exact multiple, the
  artwork keeps its own size, centred, and the app warns you.
- 1 px horizontal strokes (thin serifs, hairlines) twinkle as they roll when the material is interlaced or
  the film is shown smaller (a 4K DCP on a 2K projector). The app warns you when it opens the artwork and
  gives the row of the first one; at 2 px or more it does not happen.
- Very small type is hard to read even in a slow roll. The app measures the lines of text and warns you when
  several are under 1.4% of the frame height (about 16 px in HD), with the position of the first one. It is an
  estimate: logos, unusual typefaces and staggered columns can mislead it.
- A transparent background (PNG, TIFF or PSD) puts the credits over the picture; a single-colour background
  (black or any other), over that colour.
- **Last-minute corrections:** save the artwork over itself, with the same name. The app notices, reloads it and
  keeps the format, speed, stops and nudges, and tells you if the height or the length changed. Then just create
  the file again.
- Prefer RGB. CMYK artwork is converted, but colours may shift.
- PSD: the app uses the flattened image (save with "Maximize compatibility"). If it is cut short or damaged, the app
  warns you and, when it can, says from which row: save the artwork again before creating the file.

## Requirements

- macOS 13 or newer, Apple Silicon Mac.
- To place in Resolve: DaVinci Resolve Studio with external scripting on.

## Licences and privacy

The app is free software, under the GNU Affero General Public License version 3 or (at your option) any later
version: you may use, study, modify and redistribute it under that licence. The source code of each
version is published with it, at https://github.com/guidelamuta/onda-apps-releases/releases
("…-source.zip" file), and the licence text is in **Help → Licences**.

Rolling Creator collects and sends no data. It only goes online to check for updates and download
FFmpeg (from GitHub). The component licences are under **Help → Licences**.

## Terms of use and trademarks

The app is free and provided as is, without warranty of any kind, express or implied; you use it at your
own risk. Use the app only with material you have the right to use.

## Support

Like the app? You can support its development with a coffee: https://buymeacoffee.com/guidelamuta (also in **Help → Support with a coffee**). It is optional: the app is and stays free.
