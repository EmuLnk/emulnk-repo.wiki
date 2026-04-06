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
| `platform` | string | Yes | Console ID (e.g., `SNES`, `N64`, `GCN`) |
| `gameIds` | string[] | Yes | Game serial(s) for matching |
| `dataPoints` | array | Yes | Memory addresses to read |
| `macros` | array | No | Write operation sequences |
| `extends` | string | No | Parent profile ID for inheritance (see Profile Inheritance) |
| `bundles` | object | No | Named memory group definitions (see Bundles) |
| `transforms` | array | No | Transform pipeline converting raw blobs to structured data (see Transforms) |
| `credits` | array | No | Attribution for data sources (see Credits) |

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
| `addresses` | object | For static | gameId to hex address map |
| `pointer` | object | For pointer | gameId to base pointer map |
| `offset` | string | For pointer | Single hex offset |
| `offsets` | string[] | For pointer | Multi-level hex offsets |
| `formula` | string | No | Transformation expression |
| `stable` | boolean | No | If `true`, this data point is shown even in FALLBACK mode. Default `false`. |
| `bundle` | string | For bundle | Bundle name from the profile's `bundles` map |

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
1. Exact match (e.g., `GZLE01`)
2. 4-character prefix (e.g., `GZLE`)
3. 3-character prefix (e.g., `GZL`)
4. Default fallback

Useful for handling regional variants with a single profile.

## Credits

Attribution for data sources used in the profile.

```json
{
  "credits": [
    {
      "name": "pret/pokeemerald",
      "url": "https://github.com/pret/pokeemerald",
      "reason": "Memory addresses, offsets, and struct layouts"
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Source name or project |
| `url` | string | Link to the source |
| `reason` | string | What was used from this source |

## Bundles

Bundles group related memory addresses under a common base. Data points reference a bundle name and an offset. When a ROM hack shifts a memory region, only the bundle base needs updating.

### Static Base

```json
{
  "bundles": {
    "player": { "base": "0x02024400" }
  },
  "dataPoints": [
    {
      "id": "hp",
      "type": "u16_le",
      "size": 2,
      "bundle": "player",
      "offset": "0x00"
    },
    {
      "id": "attack",
      "type": "u16_le",
      "size": 2,
      "bundle": "player",
      "offset": "0x02"
    }
  ]
}
```

Resolution: `base + offset = final address`.

### Regional Base

The base can be a map of game ID to address:

```json
{
  "bundles": {
    "player": {
      "base": {
        "BPEE": "0x02024400",
        "BPEJ": "0x02024600",
        "default": "0x02024400"
      }
    }
  }
}
```

### Pointer-Resolved Base

For platforms with dynamic memory (3DS, PSP):

```json
{
  "bundles": {
    "active_pokemon": {
      "pointer": "0x02100000",
      "chain": ["0x10", "0x04"]
    }
  }
}
```

The pointer chain is followed at runtime to find the base address. Data point offsets are added to the resolved base.

### Poll Rate

Each bundle can set a `pollRate` that controls how often the app reads its data points:

```json
{
  "bundles": {
    "rom_data":  { "base": "0x08300000", "pollRate": "low" },
    "battle":    { "base": "0x02022FEC", "pollRate": "medium" },
    "player_pos": { "base": "0x02037350", "pollRate": "high" }
  }
}
```

| Value | Interval | When to use |
|-------|----------|-------------|
| `"high"` | 50 ms | Real-time data (position, frame counters) |
| `"medium"` | 200 ms | Turn-based data (battle state, menus) |
| `"low"` | 1000 ms | Static or rarely changing data (ROM tables, save blocks) |

Omitting `pollRate` defaults to the theme's polling interval (usually 200 ms). The app launches a separate polling loop per tier, each batching its own addresses into one read (see [[Batch Protocol]]).

### Legacy Format

Profiles using the `addresses` map format (without bundles) are still supported. Both formats can coexist in the same profile. New profiles should prefer bundles.

## Profile Inheritance

A profile can extend another profile using the `extends` field. The child inherits data points, bundles, and macros from the parent, and can override specific entries.

```json
{
  "id": "emerald_rogue",
  "name": "Pokemon Emerald Rogue",
  "platform": "GBA",
  "gameIds": [],
  "extends": "BPE",
  "bundles": {
    "player": { "base": "0x02025000" }
  },
  "dataPoints": []
}
```

### Merge Rules

- **bundles**: Field-level merge. Child overrides parent bundles by key. Within a bundle, child fields override parent fields.
- **dataPoints**: Override by `id`. Unmatched parent data points are inherited. New child entries are appended.
- **macros**: Same as dataPoints.
- **gameIds**: NOT inherited. The child must define its own (or use hash-only detection).
- **name**, **platform**: Child takes priority.

Maximum inheritance depth: 3.

## Formulas

Transform raw memory values using expressions with `v` as the raw value.

**Supported operators:** +, -, *, /, %, ^ (power)

**Constraints:**
- Max parenthesis nesting: 20 levels
- Max formula length: 256 characters
- Parentheses supported

**Examples:**

| Use Case | Formula |
|----------|---------|
| Rotation (u16 to degrees) | `(98304 - v) % 65536 / 65536.0 * 360.0` |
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

## Transforms

Transforms convert raw `bytes` blobs into structured data (arrays, objects) before the theme sees them. They run in the WebView, not the app, so no Kotlin changes are needed.

```json
{
  "transforms": [
    {
      "id": "rom_tables",
      "inputs": ["species_names_rom_0", "species_names_rom_1", "natdex_table_rom"]
    },
    {
      "id": "party",
      "inputs": ["party_data", "party_count"],
      "after": ["rom_tables"]
    },
    {
      "id": "battle",
      "inputs": ["battle_mons", "battle_flags", "in_battle"],
      "after": ["rom_tables"]
    }
  ]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Output key merged into `values` (e.g. `values.party`) |
| `inputs` | string[] | Yes | Data point IDs this transform reads |
| `after` | string[] | No | Transform IDs that must run first |

The `after` field creates a dependency chain. The SDK runs transforms in topological order and caches results when inputs haven't changed. Cycles are detected and rejected.

Themes must register matching SDK transform functions. See [[SDK Transforms]] for how to use them.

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
