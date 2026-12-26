# DCP-o-matic Player Patcher

**Adds sign language and audio description to the DCP-o-matic 2 Player.**

*macOS 11 (Big Sur) or later on Apple silicon · macOS 13 (Ventura) or later on Intel*

The app downloads the DCP-o-matic 2 Player from the official site, applies the accessibility
plugin and installs the ready Player. The Player gets an **Accessibility** menu, with the sign
language window and audio description. The plugin is free software (GPL), like DCP-o-matic itself.

The app opens in Portuguese and speaks the same 23 languages as the Player (**Settings…** (⌘,)).

---

## Install

1. Open the `.dmg` and drag **DCP-o-matic Player Patcher** into the **Applications** folder.
   If a version is already there, choose **Replace**.
2. Open the app. The first time, macOS blocks it because the app has no paid Apple signature: go
   to **System Settings → Privacy & Security** and click **Open Anyway**. On macOS 14 or earlier,
   just right-click the app → **Open** → **Open**. After that it opens normally.

   Or, once and for all, in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/DCP-o-matic Player Patcher.app"
   ```

## Updates

The app looks for a new version once a day. When it finds one, it shows what changed and asks
whether to install it; it updates itself and opens again. To check right away: menu
**DCP-o-matic Player Patcher → Check for Updates…**. To turn automatic checking on or off:
**DCP-o-matic Player Patcher → Settings…** (⌘,).

If the new version of the app brings a newer plugin, the window says the Player's plugin is out of
date; click **Install** to update just the plugin.

---

## How to use

1. Open the app, choose the Player version (stable or beta) and the destination, and click
   **Install**. The app downloads the Player, applies the patch and installs it.
2. You can also drop the Player `.dmg` (downloaded from the site) onto the window or the app icon.
3. Run the app again whenever a new Player version comes out — or turn on **Notify me when a new
   Player version comes out**, which checks the site every 6 hours.

Before replacing the Player, the app opens the new one hidden for a few seconds to check that it opens
and that the plugin loaded. If it doesn't open on this Mac, nothing is replaced: the Player you already had
stays in place. If an earlier installation was left half done, the app tells you, and **Install** or
**Restore** repairs it.

To go back to the original Player, use **Restore the original Player**.

## In the Player

In the DCP-o-matic 2 Player, open the **Accessibility** menu:

- **Sign language window** (⌥⌘L); if it was open when the Player quit, it opens again by itself;
- **Save sign language frame…** (⇧⌥⌘S): saves the interpreter frame on screen as a PNG, with the film
  title and the time in the file name (for a QC report or to send to the interpreter);
- **Opacity** of the sign language window (size and position are remembered);
- **Sign language window size:** 1/4, 1/3 or 1/2 of the screen height, to always check at the same size;
- **Sign language window position:** one of the four corners of the Player's screen, or **Full screen
  on the other display** (⇧⌥⌘F), for a room with a projector or a second monitor;
- **Next part with sign language** (⌥⌘→), **Previous part with sign language** (⌥⌘←) and **Next part
  without sign language** (⇧⌥⌘→), to find where the interpreter comes in and out without searching by hand, and **First part with
  sign language** (⌥⌘↑) and **Last part with sign language** (⌥⌘↓), to check sync at the start and end of the film;
- **Audio description:** off (⌥⌘0), mixed with the film sound (⌥⌘1) or audio description only (⌥⌘2);
- **Audio description volume** (−6 to +12 dB) and its level at the current point (also on a meter at the
  bottom of the sign language window), to see whether the channel has sound even with audio description off;
- **Hearing impaired (HI):** off (⌥⌘7), mixed with the film sound (⌥⌘8) or the HI track only (⌥⌘9).

Audio description and HI stay as you left them the last time you used the Player. One exception: if the DCP
doesn't say which channels are which, "audio description only" and "HI track only" come back as mixed, so the
film isn't silent; choose it again in the menu if you want.

The Accessibility menu follows the Player's own language. Encrypted DCPs work once the KDM is
loaded in the Player.

## Requirements

- Mac with Apple silicon and macOS 11 (Big Sur) or later, or an Intel Mac with macOS 13 (Ventura)
  or later.
- Internet to download the Player (or the Player `.dmg` already downloaded).

## Licences and privacy

The app (the installer) is free software, under the GNU Affero General Public License version 3 or (at your option) any later version: you may use, study, modify and redistribute it under that licence. The source code of each version is published with it, at https://github.com/guidelamuta/onda-apps-releases/releases ("…-source.zip" file), and the licence text is in **Help → Licences**.

The app includes third-party software (Sparkle, for updates); the texts are in **Help → Licences**.

The plugin the app installs inside the Player is free software under the GNU GPL version 2 or later (the same licence as DCP-o-matic), without any warranty. Its complete source code is published with each release, at https://github.com/guidelamuta/onda-apps-releases/releases ("…-source.zip", folder "DCP-o-matic Acessibilidade/src", with the licence in COPYING).

DCP-o-matic is free software by Carl Hetherington (https://dcpomatic.com). This app and the plugin are not affiliated with or endorsed by the DCP-o-matic project; the name only says which program they work with. The app downloads the Player from the official site and modifies it on your Mac; it does not redistribute DCP-o-matic.

The app does not collect or send personal data or your files. It only goes online to check for updates on GitHub and to look up and download the Player from the DCP-o-matic site.

## Terms of use and trademarks

The app is free and provided as is, without warranty of any kind, express or implied; you use it at your
own risk. The reports and checks it produces are technical support: they do not replace the destination
platform's QC or the deliverer's own review, and the final check of each delivery is the responsibility of
whoever makes it. Use the app only with material you have the right to use.

The company, product and format names mentioned in this guide and in the app belong to their owners and
appear only to say what the app works with. The app is an independent project, not affiliated with,
certified or endorsed by those owners.

## Support DCP-o-matic

DCP-o-matic is free and made by volunteers. To support its author, Carl Hetherington: https://dcpomatic.com/donate (also in **Help → Support DCP-o-matic**).
