# MXG Scout

**MOBOTIX .MXG video viewer that actually works, and a one-click YouTube converter, for Windows 10 & 11.**

## Download

Current version: **3.0.0** · Windows 10 or 11, 64-bit. Both downloads are the same program; pick one:

| | |
|---|---|
| **[⬇ Installer – MXGScout-Setup.exe](https://dialsoft.com/download/mxgscout)** (recommended) | Installs just for you (no administrator password needed), adds MXG Scout and its manual to the Start menu, a Desktop shortcut, “Open with” for .mxg files, and an uninstaller in Settings › Apps. |
| **[⬇ Portable – MXGScout.exe](https://dialsoft.com/download/mxgscout-portable)** | No installation: put it on your Desktop, in Downloads or in `C:\Tools` and double-click it. |

Both keep themselves up to date. Checksums (SHA-256): [MXGScout.exe.sha256](MXGScout.exe.sha256) · [MXGScout-Setup.exe.sha256](MXGScout-Setup.exe.sha256)

**On your phone:** [MXG Scout Mobile](https://dialsoft.com/mxg/) runs in Chrome on Android (and Safari on iPhone) – nothing to install.

## Manual, video & release notes

- **[User manual](https://dialsoft.com/mxg-scout/manual/)** – every feature step by step, with pictures; also as a [printable PDF](https://dialsoft.com/mxg-scout/MXG-Scout-Manual.pdf) and [here on GitHub](USER-MANUAL.md).
- **[Explainer video (1½ min)](mxgscout-explainer.mp4)** – also on [dialsoft.com/mxg-scout](https://dialsoft.com/mxg-scout/#video) and in MXG Scout (Help › Explainer Video).
- **[Release notes](CHANGELOG.md)** – every version and what changed. Inside MXG Scout: Help › What's New.
- Every button has a tooltip, and Help › Tutorial gives a guided tour.

## What it does
- Opens MOBOTIX `.MXG` camera recordings. Drag and drop files or a whole folder.
- **Instant, frame-exact timeline scrubbing.** Drag the slider and the picture follows.
- **Sound** plays in sync with the picture, with volume control.
- Play / pause, step one frame forward or back, jump 10 seconds, speeds from 0.25× to 16×, full screen.
- Shows the camera's real **recording date and time** for every picture.
- Skips the camera's dead gaps (times it recorded nothing) during playback.
- **Converts to YouTube-ready MP4** (H.264 + AAC, with sound), one file or a whole batch.
- **Trim** with Mark In / Mark Out to convert just the part you want.
- Full-resolution PNG snapshots.
- Built-in Getting Started tutorial (Help menu) and automatic updates.

## Notes
- Windows may say "Windows protected your PC" the first time, because the program isn't code-signed yet.
  Click **More info → Run anyway**.
- The first start takes a few seconds while MXG Scout unpacks its built-in video engine.
- Video engine: [FFmpeg](https://ffmpeg.org) (GPL), included and run as a separate program.

## Files here
| File | What it is |
|---|---|
| `MXGScout-Setup.exe` | The installer (contains the same MXGScout.exe) |
| `MXGScout.exe` | The newest version of the program (portable; also what installed copies update from) |
| `*.sha256` | SHA-256 checksums of the two downloads |
| `USER-MANUAL.md` | The user manual |
| `mxgscout-explainer.mp4` | The explainer video |
| `latest.json` | Version info that MXG Scout and dialsoft.com read to find updates (version, download addresses, SHA-256 checksums, sizes) |
| `CHANGELOG.md` | What changed in each version |

© 2026 Dialsoft LLC, Wharton, New Jersey. All rights reserved.
