## Overview
EmuLnk identifies running games by reading serial/ID data from known memory addresses defined in `consoles.json`.

## consoles.json Schema

```json
[
  {
    "id": "retroarch_snes",
    "packageNames": ["com.retroarch.lnk.aarch64"],
    "console": "SNES",
    "port": 55355,
    "idAddress": "0x00200000",
    "idSize": 40,
    "emulatorId": "retroarch",
    "minPollingInterval": 100
  }
]
```

### Field Definitions

| Field | Type | Purpose |
|-------|------|---------|
| `id` | string | Unique system identifier |
| `packageNames` | string[] | Android package names for auto-detection |
| `console` | string | Console name matched against profiles and themes |
| `port` | integer | UDP port for binary protocol |
| `idAddress` | string | Hex memory address for game serial |
| `idSize` | integer | Bytes to read (optional, has default) |
| `emulatorId` | string | EMLK discovery identifier. Matches the emulator's `identify()` response. Empty string = legacy mode (always probe). |
| `minPollingInterval` | integer | Fastest supported polling rate in milliseconds. The app will never poll faster than this floor. Optional — omit for no limit. |

## Supported Systems

The platform supports 12 systems: GameCube, Wii, PSP, NDS, 3DS, GBA, Game Boy/Game Boy Color, NES, SNES, Genesis, PS1, and N64 — each with specific memory addresses and identification methods.

## Detection Approaches

**Direct Memory:** Some emulators expose game IDs at fixed addresses (Dolphin, PPSSPP, mGBA, melonDS).

**File Extraction:** RetroArch cores use virtual address `0x00200000` to trigger file-based serial extraction instead of reading ROM data from memory.

## Platform-Prefix Protocol

RetroArch-LNK prefixes extracted serials with platform names:
- "SNES:SUPER METROID"
- "Genesis:MK-1307"

The app splits on the colon to separate platform tag from serial for disambiguation.

## Profile Matching Process

1. Exact serial match against profile's `gameIds`
2. Prefix matching for 6+ character serials
3. Filename matching as fallback

## Adding New Systems

Steps require patching the emulator for UDP protocol support, adding a `consoles.json` entry, creating a game profile, and building a compatible theme.