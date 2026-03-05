## Overview

A profile is a JSON file mapping game memory addresses to named data points, stored in `profiles/` and referenced by themes via `targetProfileId`.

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

## Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique identifier matching filename |
| `name` | string | Yes | Human-readable game name |
| `platform` | string | Yes | Console ID (e.g., "SNES", "N64", "GCN") |
| `gameIds` | string[] | Yes | Game serial(s) for matching |
| `dataPoints` | array | Yes | Memory addresses to read |
| `macros` | array | No | Write operation sequences |

## Data Points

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

Reads a 4-byte pointer, then adds the offset to reach the final address.

### Multi-Level Pointer Chain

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

Each intermediate offset triggers pointer dereference. Maximum depth: **10 levels**.

### Formula Example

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

Use `v` for raw value. Results appear in `data.values.rotation_y` and raw in `data.raw.rotation_y`.

## DataPoint Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique identifier |
| `type` | string | Yes | Data type designation |
| `size` | integer | Yes | Bytes to read |
| `addresses` | object | For static | gameId → hex address map |
| `pointer` | object | For pointer | gameId → base pointer map |
| `offset` | string | For pointer | Single hex offset |
| `offsets` | string[] | For pointer | Multi-level hex offsets |
| `formula` | string | No | Transformation expression |

Use either `addresses` (static) or `pointer` + `offset`/`offsets` (dynamic), not both.

## Data Types

| Type | Size | Result | Description |
|------|------|--------|-------------|
| `u8` | 1 | number | Unsigned 8-bit (0-255) |
| `u16_le` | 2 | number | Unsigned 16-bit, little-endian |
| `u16_be` | 2 | number | Unsigned 16-bit, big-endian |
| `u32_le` | 4 | number | Unsigned 32-bit, little-endian |
| `u32_be` | 4 | number | Unsigned 32-bit, big-endian |
| `float_le` | 4 | number | IEEE 754 float, little-endian |
| `float_be` | 4 | number | IEEE 754 float, big-endian |
| `bytes` | any | string | Raw binary, Base64-encoded |

Use `_be` for big-endian systems (GCN, Wii); use `_le` for others (SNES, Genesis, PS1, N64, NDS, GBA, NES, GB/GBC, PSP).

## Address Resolution

Fallback chain for address lookup:
1. Exact match (e.g., "GZLE01")
2. 4-character prefix (e.g., "GZLE")
3. 3-character prefix (e.g., "GZL")
4. Default fallback

This enables handling regional variants with a single profile.

## Formulas

Transform raw memory values using expressions with `v` as the raw value.

**Supported operators:** `+`, `-`, `*`, `/`, `%`, `^` (power)

**Constraints:**
- Max parenthesis nesting: 20 levels
- Max formula length: 256 characters
- Parentheses supported

**Examples:**

| Use Case | Formula |
|----------|---------|
| Rotation (u16 → degrees) | `(98304 - v) % 65536 / 65536.0 * 360.0` |
| Wind direction | `(v + 16384) % 65536 / 65536.0 * 360.0` |
| Health percentage | `v / 256.0 * 100.0` |
| Fixed-point conversion | `v / 4096.0` |

Formula errors return the original raw value.

## Macros

Define multi-step write sequences triggered via `emulink.runMacro(macroId)`.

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
| `varId` | string | Data point ID to write |
| `value` | string | Numeric string writes literal; non-numeric string reads current raw value |
| `delay` | number | Milliseconds to wait |

Steps execute sequentially. A step can contain `varId` + `value` (write), `delay` (wait), or both.

## Complete Example

Wind Waker (GCN) profile with multi-region addresses, formulas, and multiple data types:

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
