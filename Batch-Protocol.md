Technical reference for the batch memory read protocol used between the EmuLnk Android app and emulator forks. This is relevant for fork contributors adding EmuLnk support to new emulators.

## Problem

The original protocol sends one UDP packet per data point: send `[addr][size]`, wait for `[data]`. For a profile with 40+ data points at 2-3 ms per round-trip, a single poll cycle takes 80-120 ms, nearly filling the 200 ms window.

## Solution

Batch all reads into a single request/response pair. One packet out, one packet back.

## Wire Format

### Batch Request

```
[0x45 0x4C] [count:u16le] [addr1:u32le size1:u32le] [addr2:u32le size2:u32le] ...
  "EL"       N entries      8 bytes per entry
```

Total size: `4 + N * 8` bytes.

### Batch Response

```
[0x45 0x4C] [count:u16le] [len1:u16le data1...] [len2:u16le data2...] ...
  "EL"       N entries      length-prefixed blobs
```

Entries with read errors return `len = 0` (no data bytes follow).

The response count may be less than the request count if the buffer fills before all entries are written.

## Detection Order

Emulator forks check incoming packets in this order:

1. EMLKV2 identify (6 bytes, starts with `"EMLKV2"`)
2. **Batch "EL"** (4+ bytes, starts with `0x45 0x4C`)
3. Binary single-read (8 bytes, non-printable in first 4)
4. Text commands (everything else)

The `"EL"` magic is printable ASCII so it won't trigger the binary detection path. It must be checked before the single-read path.

## Limits

| Constant | Value | Notes |
|----------|-------|-------|
| Max entries per batch | 256 | More than any current profile needs |
| Max bytes per entry | 4096 | Covers any single blob |
| Response buffer | 65000 (~64 KB) | Near UDP max. Covers large bytes blobs. |

UDP fragmentation is handled transparently by the OS on loopback and local WiFi. The 65 KB response stays within the IPv4 UDP datagram limit (65507 bytes).

## Backwards Compatibility

| Scenario | Behavior |
|----------|----------|
| Old app + new fork | Works. Batch handler is additive, single-read still handled. |
| New app + old fork | Works. App probes with a 1-entry batch. No `"EL"` response = falls back to single-read. |
| New app + new fork | Batch mode. All reads in one round-trip. |

The app caches the probe result per connection and re-probes on host/port change.

## Implementation Reference

Pseudocode for the batch handler (same logic in all forks, adapted for each fork's memory API):

```c
if (len >= 4 && buf[0] == 0x45 && buf[1] == 0x4C) {
    uint16_t count = buf[2] | (buf[3] << 8);
    if (count == 0 || count > 256) return;
    if (len < 4 + count * 8) return;

    uint8_t response[65000];
    int pos = 4;
    uint16_t actual = 0;

    response[0] = 0x45;
    response[1] = 0x4C;

    for (int i = 0; i < count; i++) {
        int off = 4 + i * 8;
        uint32_t addr = read_u32le(buf + off);
        uint32_t size = read_u32le(buf + off + 4);
        if (size > 4096) size = 4096;

        uint8_t* ptr = get_memory_pointer(addr, size);

        if (ptr && pos + 2 + size <= sizeof(response)) {
            response[pos++] = size & 0xFF;
            response[pos++] = (size >> 8) & 0xFF;
            memcpy(response + pos, ptr, size);
            pos += size;
            actual++;
        } else if (pos + 2 <= sizeof(response)) {
            response[pos++] = 0;
            response[pos++] = 0;
            actual++;
        } else {
            break;
        }
    }

    response[2] = actual & 0xFF;
    response[3] = (actual >> 8) & 0xFF;

    sendto(sock, response, pos, 0, client, client_len);
    return;
}
```

### Fork-Specific Notes

| Fork | Memory API | Threading |
|------|-----------|-----------|
| retroarch-lnk | `command_memory_get_pointer()` returns direct pointer | Main loop poll |
| dolphin-lnk | `memory.CopyFromEmu()` with MEM1/EXRAM bounds check | Dedicated thread |
| ppsspp-lnk | `Memory::MemcpyUnchecked()` under single `Memory::Lock()` for entire batch | Dedicated thread |
| melonDS-lnk | `nds->MainRAM[(addr+j) & mask]` byte loop | Dedicated pthread |
| azahar-lnk | `Memory().ReadBlock()` | Dedicated thread |

For ppsspp, take the memory lock once for the entire batch (not per entry) to avoid lock contention.
