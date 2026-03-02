EmuLnk identifies which game is running by reading a serial/ID from a known memory address. The `consoles.json` file defines these addresses for each system.

## consoles.json Schema

```json
[
  {
    "id": "retroarch_snes",
    "packageNames": ["com.retroarch.lnk.aarch64"],
    "console": "SNES",
    "port": 55355,
    "idAddress": "0x00200000",
    "idSize": 40
  }
]
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique system identifier. |
| `packageNames` | string[] | Android package name(s) of the emulator app. Used for auto-detection. |
| `console` | string | Console name. Matched against profile `platform` and theme `targetConsole`. |
| `port` | integer | UDP port for the binary protocol. |
| `idAddress` | string | Hex address to read the game serial from. |
| `idSize` | integer | Number of bytes to read for identification. Optional (default: variable). |

## All Supported Systems

| System | ID | Console | Port | ID Address | ID Method |
|--------|----|---------|------|------------|-----------|
| GameCube | `dolphin_gcn` | GCN | 55355 | `0x80000000` | Direct memory — 6-byte game ID at disc header |
| Wii | `dolphin_wii` | WII | 55356 | `0x80000000` | Direct memory — 6-byte game ID at disc header |
| PSP | `ppsspp` | PSP | 55355 | `0x00013FF0` | Direct memory — 9-byte disc ID |
| GBA | `retroarch_gba` | GBA | 55355 | `0x080000AC` | Memory-mapped ROM — 4-byte game code |
| GB | `retroarch_gb` | GB | 55355 | `0x00200000` | File extraction — ROM title at offset 0x0134 |
| GBC | `retroarch_gbc` | GBC | 55355 | `0x00200000` | File extraction — ROM title at offset 0x0134 |
| NES | `retroarch_nes` | NES | 55355 | `0x00200000` | File extraction — CRC32 of ROM data |
| SNES | `retroarch_snes` | SNES | 55355 | `0x00200000` | File extraction — internal ROM header name |
| Genesis | `retroarch_genesis` | Genesis | 55355 | `0x00200000` | File extraction — serial from ROM header |
| PS1 | `retroarch_ps1` | PS1 | 55355 | `0x00200000` | File extraction — serial from disc image |
| N64 | `retroarch_n64` | N64 | 55355 | `0x00200000` | File extraction — 4-byte game code from ROM header |

## Detection Methods

### Direct Memory

Some emulators expose the game ID at a fixed memory address that the app can read directly:

- **Dolphin (GCN/Wii):** Game ID at `0x80000000` (6 bytes, e.g. `"GZLE01"`).
- **PPSSPP (PSP):** Disc ID at `0x00013FF0` (9 bytes, e.g. `"ULUS10391"`).
- **mGBA (GBA):** Game code at `0x080000AC` (4 bytes, e.g. `"BPEE"`).

### File Extraction (Virtual Address 0x00200000)

For RetroArch cores that don't expose ROM data in memory, the address `0x00200000` is a virtual address that triggers file-based serial extraction in RetroArch-LNK. Instead of reading memory, RetroArch opens the loaded ROM file and extracts the game serial directly.

This is necessary because many cores only expose work RAM, not ROM data.

## Platform-Prefix Protocol

When RetroArch-LNK extracts a serial from a file, it prefixes the response with the platform name:

```
SNES:SUPER METROID
Genesis:MK-1307
PS1:SCUS-94163
NES:A8BEA93B
N64:NGEE
GB:POKEMON BLUE
GBC:PM_CRYSTAL
```

The app splits on `:` to get the platform tag and serial separately. The platform tag is matched against `console` in `consoles.json` to disambiguate — multiple RetroArch systems share the same UDP port (55355) and package name.

### Legacy Fallback

If the response contains no `:` (older RetroArch-LNK versions), the app falls back to a longest-match heuristic against known game IDs in loaded profiles.

## Profile Matching

Once the app has a game serial, it matches it to a profile:

1. **Exact match** — serial matches an entry in the profile's `gameIds` array.
2. **Prefix match** — for serials of 6+ characters, checks if any `gameId` starts with the serial (ignoring spaces).
3. **Filename match** — checks if the serial starts with the profile's filename.

After matching a profile, the app loads it and begins polling all defined data points.

## Adding a New System

To add a new system to EmuLnk:

1. Patch the emulator to support the UDP binary protocol (see RetroArch-LNK or Dolphin-LNK as reference).
2. Add an entry to `consoles.json` with the correct detection address.
3. Create a profile for the target game.
4. Build a theme that reads the profile's data points.
