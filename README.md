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
- Bit-depth-preserving image viewport with an interactive stretch.
- Integrates with your existing FITS / XISF workflow; no
  intermediate files or external scripts required.
- Auto-update on each new release.

## Download

The latest installer is on the
[Releases](https://github.com/speckastro/satellite-trail-remover-releases/releases)
page.

Windows SmartScreen will warn that the installer is from an unknown
publisher; click **More info → Run anyway**.

## System requirements

- Windows 10 or 11, 64-bit
- NVIDIA GPU, current NVIDIA driver
- Approximately 2 GB free disk space

Everything needed to run the app is bundled in the installer — no
separate framework or runtime install required.

## License

Copyright © 2026 Speck Astro. All rights reserved.

Speck Astro Satellite Trail Remover is proprietary software — see
[LICENSE](LICENSE).
