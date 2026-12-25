# Speck Astro Satellite Trail Remover

Find and remove satellite trails from astrophotography light frames
before you stack them.

The app searches each frame in a folder for trails of satellites and
aircraft and shows you a mask of what it found. When you click
**Remove Trails**, it replaces the masked pixels with a value that your
stacking software (PixInsight WBPP, Astro Pixel Processor, Siril, etc.)
can reject. The original frame is kept, so nothing is lost.

## Features

- **Fast on an ordinary processor.** You don't need a graphics card or
  a model file.
- **Mono and color frames**, in FITS and XISF format.
- **Finds more than plain straight trails:** faint trails, trails close
  beside each other, and the flashes of blinking satellites and
  aircraft. An option also looks for the short trails of slow
  satellites on exposures of up to 15 seconds.
- **Masks that fit.** They cover the glow of bright trails and follow
  trails that bend.
- **Live threshold.** Raise it to hide the faintest trails, for one
  frame or for all of them. The change shows right away.
- **Mask editing.** Paint, erase or draw straight lines, with full
  undo, where detection missed a trail or marked something else. Your
  edits are saved in the file when you remove the trails.
- **Originals are kept,** both inside the cleaned file and as a `.bak`
  file beside it.
- **Update notices.** The app tells you when a new version is out. On
  Windows it can download and start the installer for you. On macOS and
  Linux it opens the download page.

## Download

Installers for Windows, macOS and Linux are on the
[Releases](https://github.com/speckastro/satellite-trail-remover-releases/releases)
page, together with the notes for each version. Releases are marked as
prereleases until version 1.0.

**Windows:** the installer is not signed, so SmartScreen may warn that
it is from an unknown publisher. Click **More info → Run anyway**.

**macOS:** the app is not notarized, so macOS blocks the first launch.
You only need to do this once:

1. Open the app, then click **Done** on the warning.
2. Go to **System Settings → Privacy & Security** and find the message
   about the blocked app.
3. Click **Open Anyway** and confirm on the dialog that follows.

**Linux:** make the AppImage executable
(`chmod +x Satellite-Trail-Remover-*.AppImage`), then run it.

## System requirements

- **Windows:** Windows 10 or later, 64-bit
- **macOS:** macOS 14 or later, on an Apple Silicon Mac
- **Linux:** Ubuntu 24.04, Debian 13, or newer, 64-bit Intel or AMD

Everything the app needs is in the installer. Leave free disk space for
your frames: with its backup, a cleaned frame takes about three times
the space of the original, or more if you choose a clip value that is
stored as 32-bit float.

## Tips

- Use linear (unstretched) frames.
- Put all the frames of a night in one folder. With several exposures
  of the same target, filter and exposure time, detection is more
  reliable.
- The **Clip** setting chooses the value written over a trail: zero,
  NaN, or a very low or very high number. If trails still show in your
  stack, try another value, or check your stacking software's rejection
  settings.

## Known limitations

- Very faint and very short trails can be missed.
- In extremely crowded star fields, a row of stars can be marked by
  mistake.

## License

Copyright © 2026 Speck Astro LLC. All rights reserved.

Speck Astro Satellite Trail Remover is proprietary software — see
[LICENSE](LICENSE).
