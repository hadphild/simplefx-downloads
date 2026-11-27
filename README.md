<p align="center"><img src="appicon.png" width="128" alt="SimpleFX"></p>

# SimpleFX

One screen to set up a **Datapath Fx4-HDR**: find the unit on the network, set the input size and the
refresh rates it offers, then place each output on the input canvas and push. A test pattern of the layout
(each output, its edges, the overlaps), or a grid, grey ramp or solid colour, saves as a PNG for a media server
or shows full screen on a display, where ← → step through them.

Free, for Mac and Windows, from [A to V](https://atov.co.uk/simplefx/).

## Download

| | |
|---|---|
| **Mac, Apple silicon** | [SimpleFX-mac-arm64.dmg](https://github.com/hadphild/simplefx-downloads/releases/latest/download/SimpleFX-mac-arm64.dmg) |
| **Mac, Intel** | [SimpleFX-mac-x64.dmg](https://github.com/hadphild/simplefx-downloads/releases/latest/download/SimpleFX-mac-x64.dmg) |
| **Windows, installer** | [SimpleFX-win-setup.exe](https://github.com/hadphild/simplefx-downloads/releases/latest/download/SimpleFX-win-setup.exe) |
| **Windows, portable** | [SimpleFX-win-portable.exe](https://github.com/hadphild/simplefx-downloads/releases/latest/download/SimpleFX-win-portable.exe) |

These links always fetch the newest version. Release notes are on the [Releases page](https://github.com/hadphild/simplefx-downloads/releases).

## Installing

**macOS**: open the `.dmg` for your Mac and drag SimpleFX to Applications. The app is not notarised, so the
first launch needs one extra step: open **System Settings → Privacy & Security**, scroll down, and click
**Open Anyway** next to the SimpleFX message. If macOS asks to let it use the local network, allow it, or it
can't find or reach your units.

**Windows**: run the setup, or the portable `.exe`, which needs no install. If SmartScreen shows
*"Windows protected your PC"*, click **More info → Run anyway**. If Windows Firewall asks, allow it, or
the list of units may stay empty. You can still type a unit's IP.

## What it needs

- A Datapath **Fx4-HDR** on the same network as this computer
- A source on one of its HDMI inputs. Modes above about 300 MHz need **HDMI 3**.

Each **Push** saves to the unit's flash, along with anything else changed on it since its last save.

## As-is

SimpleFX is free of charge and provided as-is, with no warranty of any kind. It is not a Datapath product,
and Datapath does not support it. Test it well before show day.

Releases here are installers only, built from a private source repository. Each release carries the same
four file names, so the download links above never change.

---
© A to V Limited · https://atov.co.uk
