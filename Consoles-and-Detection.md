## Overview
EmuLnk identifies running games using the EMLKV2 binary protocol. The app sends a 6-byte magic to each console's UDP port. The emulator responds with a JSON object containing the game ID, ROM hash, and platform.

## consoles.json Schema

```json
[
  {
    "id": "retroarch_snes",
    "name": "RetroArch (SNES)",
    "packageNames": ["com.retroarch.lnk.aarch64"],
    "console": "SNES",
    "port": 55355,
    "minPollingInterval": 100
  }
]
```

### Field Definitions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique system identifier |
| `name` | string | No | Display name |
| `packageNames` | string[] | Yes | Android package names for auto-detection |
| `console` | string | Yes | Console code matched against profiles and themes |
| `port` | integer | Yes | UDP port for binary protocol |
| `minPollingInterval` | integer | No | Fastest supported polling rate in ms. Omit for no limit. |

## EMLKV2 Protocol

The app sends 6 bytes: `0x45 0x4D 0x4C 0x4B 0x56 0x32` (ASCII `EMLKV2`).

The emulator responds with a JSON string:

```json
{
  "emulator": "retroarch",
  "game_id": "BPEE",
  "game_hash": "a3f5c7d8e9b2...",
  "platform": "GBA"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `emulator` | string | Emulator identifier |
| `game_id` | string | Game serial or title ID |
| `game_hash` | string | MD5 hash of the ROM (or metadata composite for 3DS). Empty if hashing failed. |
| `platform` | string | Console code (e.g. `GBA`, `NDS`, `GCN`) |

Timeout: 2000ms.

## Profile Resolution

The app resolves a profile using a 4-step pipeline:

1. **Hash lookup**: Look up `game_hash` in `hashes.json`. If found, load the matched profile. Confidence: **MATCHED**.
2. **Serial lookup**: Match `game_id` against profile `gameIds` lists. Confidence: **FALLBACK**.
3. **Prefix match**: Try 4-char and 3-char prefixes of `game_id`, then filename matching. Confidence: **FALLBACK**.
4. **Unknown**: No match found. No profile loaded, no data displayed.

MATCHED means the ROM is known and the profile is exact. FALLBACK means the serial matched but the specific ROM variant is unverified (e.g. a ROM hack sharing the same serial as the vanilla game). Only data points marked `stable: true` are shown in FALLBACK mode.

## Supported Systems

13 systems: GameCube, Wii, PSP, NDS, 3DS, GBA, Game Boy, Game Boy Color, NES, SNES, Genesis, PS1, and N64.

## Platform-Prefix Protocol

RetroArch-LNK prefixes the `game_id` with the platform name:
- `SNES:SUPER METROID`
- `Genesis:MK-1307`

The app splits on the colon to separate platform tag from serial.

## Adding New Systems

1. Patch the emulator to implement the EMLKV2 UDP handler (respond to 6-byte magic with JSON).
2. Add a `consoles.json` entry with the new console's package name and port.
3. Create a game profile.
4. Build a theme.
