# Doomsday Client

Official public releases and corresponding source code for **Doomsday Client** — a high-FPS Minecraft client for **1.7.10**, **1.8.9**, **26.2**, and **26.4.1**.

## Download

Grab the latest official release directly from the [**Releases**](https://github.com/zonnerman123/doomsday-client/releases/latest) page:

- **Windows Installer:** [`Doomsday-Client.exe`](https://github.com/zonnerman123/doomsday-client/releases/latest/download/Doomsday-Client.exe)
- **Source Code Archive:** [`Doomsday-Client-v1.36-Source.zip`](https://github.com/zonnerman123/doomsday-client/releases/latest/download/Doomsday-Client-v1.36-Source.zip)

### Quick Start
1. Download **`Doomsday-Client.exe`** from Releases and run it.
2. On first launch it installs cleanly into `%LOCALAPPDATA%\Doomsday Client` and updates automatically when new releases ship.
3. Sign in with your **official Microsoft account** (Microsoft OAuth — Doomsday never asks for or sees your password), choose your Minecraft version, and press **Launch Game**.

> **Windows SmartScreen note:** Because Doomsday Client is an independent open-source client without a paid EV code-signing certificate yet, Windows may display *"Windows protected your PC"* on first run. Click **More info → Run anyway**, and feel free to scan the release on [VirusTotal](https://www.virustotal.com/gui/file/40191ef5b16295d425e3fdbb022e6e8bbadf4c92172fe8b65f83a87154bed6f8).

## What's New (v1.36)

**Version 1.36 - Full Themes & Smaller Updates**

- Your theme now colors every screen on all versions, including the title screen, emote wheel, pause menu, Options and other Minecraft menus.
  - *Open Right Shift -> Settings -> Appearance to pick a theme, or toggle Game menus to switch back to plain Minecraft menus.*
- Added the Doomsday logo and world/server card to the pause menu on 26.2 and 26.4.1.
- Fixed an inventory portrait crash on 26.4.1.
- Added macOS (Apple Silicon & Intel) launcher support with Vulkan enabled via Metal/MoltenVK on 26.2 and 26.4.1 (and automatic OpenGL on 1.8.9 and 1.7.10).
  - *Mac players can unzip the Mac/Linux package and run Start Mac.command or sh start.sh.*
- Replaced leftover purple in the default green theme on 1.8.9 and 1.7.10.
- The Windows download is almost half the size, first-time setup downloads much less, and future updates download only what changed instead of whole mod files.

See [`patch-notes.txt`](patch-notes.txt) for the full changelog.

## License & Attribution

Doomsday Client is a modified version of [luka client](https://github.com/lukalil/luka-client) licensed under the **GNU General Public License v3.0 or later (GPLv3+)**. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for full details.

Doomsday Client is not affiliated with Mojang, Microsoft, or luka client. You must own a legitimate copy of Minecraft: Java Edition to play online.
