# Doomsday Client

Official public releases and corresponding source code for **Doomsday Client** — a high-FPS Minecraft client for **1.7.10**, **1.8.9**, **26.2**, and **26.4.1**.

## Download

Grab the latest official release directly from the [**Releases**](https://github.com/zonnerman123/doomsday-client/releases/latest) page:

- **Windows Installer:** [`Doomsday-Client.exe`](https://github.com/zonnerman123/doomsday-client/releases/latest/download/Doomsday-Client.exe)
- **Source Code Archive:** [`Doomsday-Client-v1.33-Source.zip`](https://github.com/zonnerman123/doomsday-client/releases/latest/download/Doomsday-Client-v1.33-Source.zip)

### Quick Start
1. Download **`Doomsday-Client.exe`** from Releases and run it.
2. On first launch it installs cleanly into `%LOCALAPPDATA%\Doomsday Client` and updates automatically when new releases ship.
3. Sign in with your **official Microsoft account** (Microsoft OAuth — Doomsday never asks for or sees your password), choose your Minecraft version, and press **Launch Game**.

> **Windows SmartScreen note:** Because Doomsday Client is an independent open-source client without a paid EV code-signing certificate yet, Windows may display *"Windows protected your PC"* on first run. Click **More info → Run anyway**, and feel free to scan the release on [VirusTotal](https://www.virustotal.com/gui/file/a1fab427fd005be10fc8444f1a27a6539a5442228c6dbf1ad82249653c05e3c0).

## What's New (v1.33)

**Version 1.33 - Multi-Account Support, Menu Polish & Nametag Shadows**

- Added dual-client support so you can run up to 2 Doomsday Client instances at the same time on different Minecraft accounts.
- Enabled drop shadows on nametags by default across all versions, with a `Text shadow` toggle inside the Nametags module to turn it off or on anytime.
  - *Open Right Shift -> Mods -> Nametags to toggle Text shadow.*
- Decluttered mod settings across 1.7.10, 1.8.9, 26.2, and 26.4.1 into cleaner sections with a single collapsible Advanced drawer, aligned header controls and tooltips, and updated the title screen version pill divider to white.
- Fixed Minecraft 26.2 and 26.4.1 startup crashes, made capes appear immediately on the first frame, and renamed the Christmas Tree cape.
- Fixed Friends online status staying stuck on your last server after disconnecting or closing the game.

See [`patch-notes.txt`](patch-notes.txt) for the full changelog.

## License & Attribution

Doomsday Client is a modified version of [luka client](https://github.com/lukalil/luka-client) licensed under the **GNU General Public License v3.0 or later (GPLv3+)**. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for full details.

Doomsday Client is not affiliated with Mojang, Microsoft, or luka client. You must own a legitimate copy of Minecraft: Java Edition to play online.
