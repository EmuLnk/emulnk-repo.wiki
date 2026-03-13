EmuLnk is a companion app for retro game emulators. It reads live game memory over UDP and renders real-time HTML themes on your phone: HUDs, maps, trackers, and tools that enhance gameplay without modifying the game.

## How It Works

1. A patched emulator (RetroArch-LNK, Dolphin-LNK, melonDS-LNK, PPSSPP-LNK, or Azahar-LNK) exposes game memory via a UDP binary protocol.
2. The EmuLnk app detects the running game, loads a **profile** (address map), and polls memory (default 5 Hz, configurable per theme).
3. A **theme** (HTML/CSS/JS running in a WebView) receives the data and renders it, either as a full-screen dashboard on a second screen, or as floating overlay widgets on top of the game.

Themes can also write back to game memory, execute macros, play sounds, and vibrate the device.

## Supported Systems

| System | Emulator | Console ID |
|--------|----------|------------|
| Game Boy | RetroArch-LNK (Gambatte) | `GB` |
| Game Boy Color | RetroArch-LNK (Gambatte) | `GBC` |
| Game Boy Advance | RetroArch-LNK (mGBA) | `GBA` |
| NES | RetroArch-LNK (Mesen) | `NES` |
| SNES | RetroArch-LNK (snes9x) | `SNES` |
| Genesis | RetroArch-LNK (Genesis Plus GX) | `Genesis` |
| PlayStation 1 | RetroArch-LNK (SwanStation) | `PS1` |
| Nintendo 64 | RetroArch-LNK (Mupen64Plus-Next) | `N64` |
| GameCube | Dolphin-LNK | `GCN` |
| Wii | Dolphin-LNK | `WII` |
| NDS | melonDS-LNK | `NDS` |
| PSP | PPSSPP-LNK | `PSP` |
| 3DS | Azahar-LNK | `3DS` |

## Wiki Pages

- **[[Getting Started]]**:Install, configure, and run your first theme
- **[[Theme Format]]**:'theme.json' schema and file structure
- **[[Theme API]]**:The 'updateData()' / 'onGameClosed()' contract
- **[[Bridge Methods]]**:JavaScript bridge reference ('emulink.*')
- **[[Profile Format]]**:Profile JSON schema, data types, pointers, formulas, macros
- **[[Consoles and Detection]]**:'consoles.json' and game identification
- **[[Platform Quirks]]**:Per-system memory layout notes for profile authors
- **[[WebView and CSS Guide]]**:Android WebView constraints and CSS patterns
- **[[Contributing]]**:How to submit themes and profiles
