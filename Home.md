EmuLnk is a companion app for retro game emulators. It reads live game memory over UDP and renders real-time HTML themes (full-screen dashboards or floating overlay widgets) including HUDs, maps, trackers, and tools that enhance gameplay without modifying the game.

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

**Getting Started**
- [[Getting Started]]: Install, configure, and run your first theme

**Theme Development**
- [[Theme Format]]: `theme.json` schema and file structure
- [[Theme API]]: The `updateData()` / `onGameClosed()` contract
- [[Bridge Methods]]: JavaScript bridge reference (`emulink.*`)
- [[SDK]]: Typed `@emulink/sdk` package for bundled themes
- [[SDK Transforms]]: Transform pipeline for converting raw blobs to structured data
- [[WebView and CSS Guide]]: Android WebView constraints and CSS patterns

**Profile Development**
- [[Profile Format]]: Profile JSON schema, data types, pointers, formulas, macros
- [[Consoles and Detection]]: `consoles.json` and game identification
- [[Platform Quirks]]: Per-system memory layout notes for profile authors

**Emulator Integration**
- [[Batch Protocol]]: Binary batch read protocol between app and emulator forks

**Reference**
- [[Supported Games]]: Games with EmuLnk profiles

**Community**
- [[Contributing]]: How to submit themes and profiles
