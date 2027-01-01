# Doomsday Client

Official public releases and corresponding source code for **Doomsday Client** — a high-FPS Minecraft client for **1.7.10**, **1.8.9**, **26.2**, and **26.4.1**.

## Download

Grab the latest official release directly from the [**Releases**](https://github.com/zonnerman123/doomsday-client/releases/latest) page:

- **Windows Installer:** [`Doomsday-Client.exe`](https://github.com/zonnerman123/doomsday-client/releases/latest/download/Doomsday-Client.exe)
- **Source Code Archive:** [`Doomsday-Client-v1.35-Source.zip`](https://github.com/zonnerman123/doomsday-client/releases/latest/download/Doomsday-Client-v1.35-Source.zip)

### Quick Start
1. Download **`Doomsday-Client.exe`** from Releases and run it.
2. On first launch it installs cleanly into `%LOCALAPPDATA%\Doomsday Client` and updates automatically when new releases ship.
3. Sign in with your **official Microsoft account** (Microsoft OAuth — Doomsday never asks for or sees your password), choose your Minecraft version, and press **Launch Game**.

> **Windows SmartScreen note:** Because Doomsday Client is an independent open-source client without a paid EV code-signing certificate yet, Windows may display *"Windows protected your PC"* on first run. Click **More info → Run anyway**, and feel free to scan the release on [VirusTotal](https://www.virustotal.com/gui/file/ac128bb8ecb338e3447310d51dd4aa0b17a1cc8bbe3818d13e05cd12a308d91f).

## What's New (v1.35)

**Version 1.35 - Bug Fixes**

- Fixed desktop sound and microphone recording not working in replays on 1.8.9 and 1.7.10.
  - *Both are off by default. Turn them on in Right Shift -> Mods -> Instant Replay.*
- Fixed the Replay screens losing their Doomsday look on 1.8.9 and 1.7.10.
- Fixed a performance feature turning itself off on 1.8.9 with the OpenGL renderer.
- Fixed hard-to-read text in the Frost theme and on the Reset HUD button on 26.2 and 26.4.1.
- Fixed the default FPS, CPS, Team and Armor HUDs overlapping on 26.2 and 26.4.1.
  - *Your own HUD layout stays as it is. Use Reset HUD if you want the new default spots.*

See [`patch-notes.txt`](patch-notes.txt) for the full changelog.

## License & Attribution

Doomsday Client is a modified version of [luka client](https://github.com/lukalil/luka-client) licensed under the **GNU General Public License v3.0 or later (GPLv3+)**. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for full details.

Doomsday Client is not affiliated with Mojang, Microsoft, or luka client. You must own a legitimate copy of Minecraft: Java Edition to play online.
