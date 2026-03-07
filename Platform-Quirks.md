Each system has different memory layout behavior that affects how you write profiles and interpret data. This page documents the quirks you need to know.

## SNES (snes9x)

- **Core:** snes9x (RetroArch)
- **Memory exposed:** 128KB WRAM only. No ROM access.
- **Endianness:** Little-endian (65816 CPU is LE)
- **Address space:** WRAM starts at `0x0000`. Use offsets like `0x09C2` for game variables.
- **ROM identification:** Serial extracted from the ROM file directly (virtual address `0x00200000`). The internal ROM header name is used as the game ID (e.g. `"SUPER METROID"`).
- **Note:** Other SNES cores (snes9x2010, bsnes-mercury) do expose ROM via memory descriptors, but snes9x is the recommended core.

## Genesis / Mega Drive (Genesis Plus GX)

- **Core:** Genesis Plus GX (RetroArch)
- **Memory exposed:** 64KB work RAM via `RETRO_MEMORY_SYSTEM_RAM`. No ROM access for cartridge games.
- **Endianness:** Data in RAM is **word-swapped**. The 68000 is big-endian, but within each 16-bit word, bytes are stored reversed in the buffer.
- **Reading u16:** Read as **little-endian** (the swap makes it appear LE in the buffer).
- **Reading u8:** A byte at even 68000 offset appears at the **odd** buffer offset, and vice versa. For example, 68000 address `$F40A` → buffer offset `0xF40B`, and `$F40B` → buffer offset `0xF40A`.
- **Practical advice:** Use `u16_le` for 16-bit values. For `bytes` blocks, be aware that each pair of bytes is swapped. If you're reading a struct, swap byte pairs when parsing in JavaScript.
- **ROM identification:** Serial extracted from ROM file header (e.g. `"MK-1307"`).

## N64 (Mupen64Plus-Next)

- **Core:** Mupen64Plus-Next (RetroArch)
- **Memory exposed:** RDRAM (4-8MB) via `RETRO_MEMORY_SYSTEM_RAM`. No ROM access.
- **Endianness:** Little-endian in the buffer. Use `u32_le` and `float_le`.
- **Addressing:** Data points should use physical RDRAM offsets (e.g. `0x00048364`). However, many game guides and cheat databases list N64 virtual addresses (e.g. `0x80048364`).
- **Virtual address masking:** RetroArch-LNK automatically masks addresses >= `0x20000000` with `& 0x1FFFFFFF`, stripping the kseg0/kseg1 bits. This means you can use native N64 addresses (like `0x80048364`) directly in your profile. The masking happens transparently.
- **ROM identification:** 4-byte game code extracted from ROM file header (offset `0x3B-0x3E` after byte-swap normalization). Three ROM formats exist: `.z64` (big-endian, magic `0x80`), `.v64` (16-bit swapped, magic `0x37`), `.n64` (32-bit swapped, magic `0x40`). The extraction normalizes all formats.

## NDS (melonDS-LNK)

- **Core:** melonDS-LNK (standalone emulator)
- **Memory exposed:** 4MB MainRAM.
- **Endianness:** Little-endian (ARM9 CPU is LE). Use `u16_le`, `u32_le`.
- **Address space:** Use ARM9 bus addresses (e.g. `0x02111880`). melonDS-LNK masks with `& 0x003FFFFF` internally to index into MainRAM.
- **Pointer chains:** Dereferenced pointer values contain ARM9 addresses (`0x02xxxxxx`). The masking is handled automatically.
- **ROM identification:** 8-byte game ID read from memory at `0x00200000` (e.g. `"IPKE"`).

## 3DS (Azahar-LNK)

- **Core:** Azahar-LNK (standalone emulator, Citra/Azahar fork)
- **Memory exposed:** Full 3DS virtual address space via EmuLnk UDP server.
- **Endianness:** Little-endian (ARM11 CPU is LE). Use `u16_le`, `u32_le`, `float_le`.
- **Address space:** Use 3DS virtual addresses directly:
  - Process image: `0x00100000–0x04000000`
  - Heap: `0x08000000–0x10000000`
  - Linear heap: `0x14000000–0x1C000000`
- **Pointer chains:** Dereferenced pointer values are 3DS virtual addresses. Heap pointers are typically in the `0x08xxxxxx` range.
- **ROM identification:** Virtual address `0x00200000` returns `"3DS:<16-hex-digit-title-id>"` (e.g. `"3DS:0004000000126300"`). The app strips the `3DS:` prefix for matching against `gameIds`.
- **Note:** CTRPF/NTR cheat addresses from real hardware may not work since Azahar's heap layout can differ. Verify addresses against live memory.

## NES (Mesen)

- **Core:** Mesen (RetroArch)
- **Memory exposed:** 2KB CPU RAM at `$0000-$07FF` via memory map descriptors. PRG ROM is not exposed.
- **Endianness:** Little-endian (6502 CPU is LE).
- **Address space:** Use NES CPU addresses like `0x0000` through `0x07FF`.
- **ROM identification:** CRC32 hash of the ROM data (excluding the 16-byte iNES header). This matches No-Intro database conventions. The CRC32 is returned as an 8-character hex string (e.g. `"A8BEA93B"`).

## GB / GBC (Gambatte)

- **Core:** Gambatte (RetroArch)
- **Memory exposed:** Full GB address space via memory map descriptors:
  - ROM: `0x0000-0x7FFF`
  - VRAM: `0x8000-0x9FFF`
  - CartRAM: `0xA000-0xBFFF`
  - WRAM: `0xC000-0xDFFF`
  - GBC banks: `0x10000+`
- **Endianness:** Big-endian (Z80-like CPU). Use `u16_be` for multi-byte values in game data.
- **ROM identification:** Title from ROM header at file offset `0x0134`. 11 bytes if CGB flag is set, otherwise 15 bytes (e.g. `"POKEMON BLUE"`, `"PM_CRYSTAL"`).

## PS1 (SwanStation)

- **Core:** SwanStation (RetroArch)
- **Memory exposed:** Flat system RAM via `RETRO_MEMORY_SYSTEM_RAM` (2MB). No memory map descriptors.
- **Endianness:** Little-endian (MIPS R3000A is LE). Use `u16_le`, `u32_le`, `float_le`.
- **Address space:** PS1 RAM starts at `0x00000000` in the buffer. PS1 native addresses (e.g. `0x800xxxxx`) need the upper bits stripped. Use offsets like `0x0009C738`.
- **ROM identification:** Serial extracted from disc image file (e.g. `"SCUS-94163"`, `"SCUS94163"`).

## GBA (mGBA)

- **Core:** mGBA (RetroArch)
- **Memory exposed:** Full GBA bus address space via memory map descriptors.
- **Endianness:** Little-endian (ARM7 is LE). Use `u16_le`, `u32_le`.
- **Address space:** Use native GBA bus addresses:
  - ROM: `0x08000000-0x09FFFFFF`
  - EWRAM: `0x02000000-0x0203FFFF`
  - IWRAM: `0x03000000-0x03007FFF`
  - I/O: `0x04000000-0x040003FE`
- **ROM identification:** 4-byte game code read directly from memory at `0x080000AC` (e.g. `"BPEE"`).

## GameCube / Wii (Dolphin-LNK)

- **Core:** Dolphin-LNK (standalone emulator)
- **Memory exposed:** Full system memory at native addresses.
- **Endianness:** Big-endian (PowerPC). Use `u16_be`, `u32_be`, `float_be`.
- **Address space:** GameCube/Wii use addresses starting at `0x80000000`. Use these directly in your profile.
- **ROM identification:** 6-byte game ID read directly from `0x80000000` (e.g. `"GZLE01"`).
- **Pointer chains:** Pointer endianness is automatically detected as big-endian for GCN/WII platforms.

## PSP (PPSSPP-LNK)

- **Core:** PPSSPP-LNK (standalone emulator)
- **Memory exposed:** Full user memory.
- **Endianness:** Little-endian (MIPS is LE in PSP). Use `u16_le`, `u32_le`, `float_le`.
- **Address space:** PSP user memory starts at `0x08800000`. Use native PSP addresses in your profile.
- **ROM identification:** 9-byte disc ID read directly from `0x00013FF0` (e.g. `"ULUS10391"`).

## Quick Reference Table

| System | Endian | u16 type | u32 type | float type | ID Method |
|--------|--------|----------|----------|-----------|-----------|
| GB/GBC | BE | `u16_be` | `u32_be` | — | File (title) |
| GBA | LE | `u16_le` | `u32_le` | — | Memory (`0x080000AC`) |
| NES | LE | `u16_le` | — | — | File (CRC32) |
| SNES | LE | `u16_le` | — | — | File (ROM name) |
| Genesis | LE* | `u16_le` | — | — | File (serial) |
| PS1 | LE | `u16_le` | `u32_le` | `float_le` | File (disc serial) |
| N64 | LE | `u16_le` | `u32_le` | `float_le` | File (game code) |
| NDS | LE | `u16_le` | `u32_le` | — | Memory (`0x00200000`) |
| 3DS | LE | `u16_le` | `u32_le` | `float_le` | Memory (`0x00200000`) |
| GCN | BE | `u16_be` | `u32_be` | `float_be` | Memory (`0x80000000`) |
| Wii | BE | `u16_be` | `u32_be` | `float_be` | Memory (`0x80000000`) |
| PSP | LE | `u16_le` | `u32_le` | `float_le` | Memory (`0x00013FF0`) |

*Genesis uses `u16_le` due to word-swapping in the buffer. See the Genesis section above.
