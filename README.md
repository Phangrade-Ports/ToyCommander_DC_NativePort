# Toy Commander (Dreamcast)

Native Windows port. Contains no game data — requires your own retail disc.

### All 63 Missions & Arenas vs Emulator

Each scene shows the port, a Flycast replay of the same frame, and the pixel differences amplified 5×. Darker areas indicate a closer match. The two scores are luma SSIM (higher is better) and mean absolute RGB error (lower is better).

<a href="docs/previews/emulator-comparison.png"><img src="docs/previews/emulator-comparison.png" width="543" alt="All 63 Missions & Arenas vs Emulator"></a>

## Status

| | |
| :--- | :--- |
| **Latest Release** | [`v0.1.4-preview`](https://github.com/Phangrade-Ports/ToyCommander_DC_NativePort/releases/tag/v0.1.4-preview) |
| **Performance** | **60 FPS** across **63/63** missions and arenas |
| **Online Multiplayer** | **2–4 players** (one per PC) — Main Menu → `ONLINE` → `HOST GAME` / `OPEN ROOMS` |
| **Supported Discs** | **Europe (PAL)** (`MK-5102050` V1.021). The USA disc (`MK-57020`) is documented but not supported yet — see [US vs EU](docs/US_VS_EU_DIFFERENCES.md). |

## How to Play

1. Download the latest `ToyCommander-port-win32-<version>.zip` from [Releases](https://github.com/Phangrade-Ports/ToyCommander_DC_NativePort/releases).
2. Extract it anywhere and run **`port.exe`**; on first run, select your retail **Toy Commander (Europe)** disc image (`.cue` / `.gdi`) and the game sets up its data once.
3. Play solo or local right away, or select **`ONLINE`** on the Main Menu to host or join a room.

## Features

- **Native 60 FPS Widescreen:** all 63 missions and arenas verified against the original game running on an emulator, with Hor+ widescreen.
- **Main-Menu Online Flow:** **`HOST GAME`** opens Host Game Settings (Deathmatch, Team Deathmatch or Campaign co-op, arena, score limit); others join from **`OPEN ROOMS`**.
- **Own Screen Online:** every player gets their own full-screen view and HUD, never split-screen.
- **Co-op Campaign:** online co-op progress goes to a shared co-op save; 2–4 local players can also join at a mission briefing (press **Y**).
- **Game Speed & Bonus Missions:** game speed from 1% to 400%, and three Dream On bonus missions imported from your own demo discs.

## Links

[Releases](https://github.com/Phangrade-Ports/ToyCommander_DC_NativePort/releases) · [US vs EU Differences](docs/US_VS_EU_DIFFERENCES.md) · [PortPipeline](https://github.com/GeneralAtrox/PortPipeline)

Code and documentation are [MIT-licensed](LICENSE) and contain no copyrighted game assets. Toy Commander is a trademark of its respective owners; this project is unofficial and unaffiliated.
