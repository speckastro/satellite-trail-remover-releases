# Speck Astro Satellite Trail Remover

Detect and remove satellite trails from astrophotography light frames
before stacking.

Each frame in your session is scanned for satellite trails, the
affected pixels are flagged in place, and your existing FITS / XISF
files are updated so your stacking software (PixInsight WBPP, Astro
Pixel Processor, Siril, etc.) integrates around them automatically —
no manual masking, no per-frame rejection tuning. The original frame
data is preserved alongside, so a pass is fully reversible.

## Features

- GPU-accelerated detection across a full session in a single pass.
- Live threshold preview — adjust sensitivity per frame and see the
  result instantly before committing.
- Manual mask touch-up — paint, erase, or draw straight-line masks
  per frame with full undo when detection misses a trail or has a
  false detection that can't be fixed via a threshold adjustment;
  edits persist with the file and stay reversible.
- In-place FITS / XISF edits, fully reversible (the original frame
  is preserved alongside).
- Auto-update on each new release.

## Download

The latest installer is on the
[Releases](https://github.com/speckastro/satellite-trail-remover-releases/releases)
page.

On Windows, SmartScreen will warn that the installer is from an
unknown publisher; click **More info → Run anyway**.

On macOS, the app is not signed by an identified developer, so the
first launch attempt will be blocked. To allow it:

1. Try to open the app — the launch will fail.
2. Open **System Settings → Privacy & Security** and scroll to the
   **Security** section.
3. Click **Open Anyway** next to the message about the blocked app,
   then confirm with your admin password.

This is only required on the first launch.

## System requirements

**Windows**

- Windows 10 or 11, 64-bit
- NVIDIA GPU, current NVIDIA driver
- Approximately 2 GB free disk space

**macOS**

- Apple Silicon Mac running macOS Tahoe
- Approximately 500 MB free disk space

Everything needed to run the app is bundled in the installer — no
separate framework or runtime install required. You'll also need a
detection model; see below.

## Detection models

The app uses an ONNX detection model that you download separately
from the [Releases](https://github.com/speckastro/satellite-trail-remover-releases/releases)
page and select on first launch.

Only one model is currently published: `c11-f7-mono-*.onnx`,
trained on data from a Celestron EdgeHD 11" with the 0.7x reducer
and a mono camera. This is an early, target-specific model — it may
not work well on imagery from other optical trains or on color
cameras.

## License

Copyright © 2026 Speck Astro. All rights reserved.

Speck Astro Satellite Trail Remover is proprietary software — see
[LICENSE](LICENSE).
