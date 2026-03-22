Games with EmuLnk profiles. Each profile maps memory addresses for a specific game, enabling themes and overlays to read live data.

| Game | Profile | Console | Region | Game IDs | Verified |
|------|---------|---------|--------|----------|----------|
| The Legend of Zelda: The Wind Waker | GZL | GCN | US, PAL | `GZLE01`, `GZLP01` | |
| Pokemon Crystal | PMC | GBC | US | `PM_CRYSTAL` | |
| Pokemon Emerald | BPE | GBA | US | `BPEE` | |
| Pokemon FireRed | BPRE | GBA | US | `BPRE` | |
| Pokemon LeafGreen | BPGE | GBA | US | `BPGE` | |
| Pokemon Lazarus | lazarus_v2 | GBA | US | (hash-based) | |
| Pokemon HeartGold | IPKE | NDS | US | `IPKE` | |
| Monster Hunter 4 Ultimate | MH4U | 3DS | US | `0004000000126300` | |
| Monster Hunter Freedom Unite | MHFU | PSP | US, PAL | `ULUS10391`, `ULES01213` | |
| Final Fantasy VII | FF7 | PS1 | US | `SCUS94163`, `SCUS-94163` | |
| Super Metroid | SM | SNES | Multi | `SUPER METROID` (+ variants) | |
| Metroid | M1 | NES | US | `70080810` | |
| GoldenEye 007 | GE | N64 | US | `NGEE` | |
| Phantasy Star IV | PSIV | Genesis | US | `MK-1307` | |

### Columns

- **Profile**: the profile ID, matches the file in `profiles/` (e.g. `profiles/GZL.json`)
- **Region**: which ROM region(s) the profile supports
- **Game IDs**: ROM serial or header string the app uses to auto-detect the game
- **Verified**: checked if tested on real hardware or confirmed working on the target emulator
