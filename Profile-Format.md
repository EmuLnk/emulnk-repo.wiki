A profile is a JSON file that maps game memory addresses to named data points. Profiles live in `profiles/` and are referenced by themes via `targetProfileId`.

## Profile Schema

```json
{
  "id": "SM",
  "name": "Super Metroid",
  "platform": "SNES",
  "gameIds": ["SUPER METROID", "SUPERMETROID"],
  "dataPoints": [ ... ],
  "macros": [ ... ]
}
```

### Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique identifier. Must match the file name (e.g. `SM.json`). |
| `name` | string | Yes | Human-readable game name. |
| `platform` | string | Yes | Console ID (e.g. `"SNES"`, `"N64"`, `"GCN"`). |
| `gameIds` | string[] | Yes | Game serial(s) this profile matches. See [[Consoles and Detection]]. |
| `dataPoints` | array | Yes | List of memory addresses to read. |
| `macros` | array | No | List of macro sequences for write operations. |

## Data Points

Each data point defines one piece of game data to read from memory.

### Static Address Example

```json
{
  "id": "energy",
  "type": "u16_le",
  "size": 2,
  "addresses": {
    "default": "0x09C2"
  }
}
```

### Multi-Region Example

When a game has different memory layouts per region, use the game ID as the key:

```json
{
  "id": "health",
  "type": "u16_be",
  "size": 2,
  "addresses": {
    "GZLE01": "0x803C4C0A",
    "GZLP01": "0x803C4D02",
    "default": "0x803C4C0A"
  }
}
```

### Pointer Chain Example

For dynamic addresses (heap-allocated data), use `pointer` and `offset`:

```json
{
  "id": "health",
  "type": "float_le",
  "size": 4,
  "pointer": {
    "default": "0x8007A0B0"
  },
  "offset": "0x00DC"
}
```

The app reads a 4-byte pointer from `0x8007A0B0`, then adds `0xDC` to get the final address.

### Multi-Level Pointer Chain

For deeper pointer chains, use `offsets` (array) instead of `offset`:

```json
{
  "id": "deep_value",
  "type": "u32_le",
  "size": 4,
  "pointer": {
    "default": "0x80100000"
  },
  "offsets": ["0x10", "0x24", "0x08"]
}
```

Resolution: read pointer at `0x80100000` → add `0x10` → dereference → add `0x24` → dereference → add `0x08` → read final value.

Each intermediate offset (except the last) triggers a pointer dereference. Maximum chain depth: **10**.

### Formula Example

Transform the raw value with a math expression. Use `v` as the raw value:

```json
{
  "id": "rotation_y",
  "type": "u16_be",
  "size": 2,
  "formula": "(98304 - v) % 65536 / 65536.0 * 360.0",
  "addresses": {
    "default": "0x803F6F12"
  }
}
```

The raw value is available in `data.raw.rotation_y`, and the transformed result is in `data.values.rotation_y`.

### DataPoint Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique identifier. Appears as key in `data.values` and `data.raw`. |
| `type` | string | Yes | Data type (see below). |
| `size` | integer | Yes | Byte count to read from memory. |
| `addresses` | object | For static | Map of gameId → hex address. |
| `pointer` | object | For pointer | Map of gameId → hex base pointer address. |
| `offset` | string | For pointer | Single hex offset after pointer dereference. |
| `offsets` | string[] | For pointer | Array of hex offsets for multi-level chains. |
| `formula` | string | No | Math expression to transform the raw value. |

Use either `addresses` (static) or `pointer` + `offset`/`offsets` (dynamic), not both.

## Data Types

| Type | Size | JS Result | Description |
|------|------|-----------|-------------|
| `u8` | 1 | number | Unsigned 8-bit integer (0-255) |
| `u16_le` | 2 | number | Unsigned 16-bit, little-endian |
| `u16_be` | 2 | number | Unsigned 16-bit, big-endian |
| `u32_le` | 4 | number | Unsigned 32-bit, little-endian |
| `u32_be` | 4 | number | Unsigned 32-bit, big-endian |
| `float_le` | 4 | number | IEEE 754 float, little-endian |
| `float_be` | 4 | number | IEEE 754 float, big-endian |
| `bytes` | any | string | Raw binary data, Base64-encoded |

**Choosing endianness:** Use `_be` for big-endian systems (GCN, Wii). Use `_le` for everything else (SNES, Genesis, PS1, N64, GBA, NES, GB/GBC, PSP). See [[Platform Quirks]] for details.

## Address Resolution

When the app resolves an address from the `addresses` or `pointer` map, it uses a fallback chain based on the detected game ID:

1. **Exact match** — e.g. `"GZLE01"` matches key `"GZLE01"`
2. **4-char prefix** — e.g. `"GZLE01"` matches key `"GZLE"`
3. **3-char prefix** — e.g. `"GZLE01"` matches key `"GZL"`
4. **Default** — falls back to key `"default"`

This lets you handle regional variants with a single profile. Put the most common address under `"default"` and override specific regions by game ID.

## Formulas

Formulas transform raw memory values into meaningful numbers. The expression replaces `v` with the raw numeric value.

**Supported operators:** `+`, `-`, `*`, `/`, `%` (modulo), `^` (power)

**Parentheses** are supported (max nesting depth: 20).

**Max formula length:** 256 characters.

**Examples:**

| Use Case | Formula |
|----------|---------|
| Rotation (u16 → degrees) | `"(98304 - v) % 65536 / 65536.0 * 360.0"` |
| Wind direction | `"(v + 16384) % 65536 / 65536.0 * 360.0"` |
| Health percentage | `"v / 256.0 * 100.0"` |
| Fixed-point conversion | `"v / 4096.0"` |

If a formula errors, the original raw value is returned.

## Macros

Macros define multi-step write sequences that themes can trigger via `emulink.runMacro(macroId)`.

```json
{
  "macros": [
    {
      "id": "max_health",
      "steps": [
        { "varId": "energy", "value": "1499" },
        { "delay": 100 },
        { "varId": "max_energy", "value": "1499" }
      ]
    }
  ]
}
```

### Macro Step Fields

| Field | Type | Description |
|-------|------|-------------|
| `varId` | string | Data point ID to write to. |
| `value` | string | Value to write. A number string (e.g. `"1499"`) writes that literal. A non-numeric string (e.g. `"max_energy"`) reads the current raw value of that data point. |
| `delay` | number | Milliseconds to wait before this step executes. |

Steps execute sequentially. A step can have `varId` + `value` (write), `delay` (wait), or both.

## Complete Example

A profile for Wind Waker (GCN) showing multi-region addresses, formulas, and multiple data types:

```json
{
  "id": "GZL",
  "name": "The Legend of Zelda: The Wind Waker",
  "platform": "GCN",
  "gameIds": ["GZLE01", "GZLP01"],
  "dataPoints": [
    {
      "id": "health",
      "type": "u16_be",
      "size": 2,
      "addresses": {
        "GZLE01": "0x803C4C0A",
        "GZLP01": "0x803C4D02",
        "default": "0x803C4C0A"
      }
    },
    {
      "id": "pos_x",
      "type": "float_be",
      "size": 4,
      "addresses": {
        "GZLE01": "0x803E440C",
        "default": "0x803E440C"
      }
    },
    {
      "id": "rotation_y",
      "type": "u16_be",
      "size": 2,
      "formula": "(98304 - v) % 65536 / 65536.0 * 360.0",
      "addresses": {
        "GZLE01": "0x803F6F12",
        "default": "0x803F6F12"
      }
    }
  ]
}
```
