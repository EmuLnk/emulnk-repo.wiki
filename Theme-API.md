The app communicates with your theme through two global JavaScript functions that you define.

## updateData(base64Data, isInitial)

Called whenever game data changes. By default this is approximately 5 times per second (200ms interval), but themes can configure a different rate via `pollingInterval` in `theme.json` (see [[Theme Format]]). Also called once on page load with `isInitial = true`.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `base64Data` | string | Base64-encoded JSON string containing all game data. |
| `isInitial` | boolean | `true` on the first call after page load. |

### Decoding

```javascript
function updateData(base64Data, isInitial) {
  var json = atob(base64Data);
  var data = JSON.parse(json);
  // data is now a GameData object
}
```

### GameData Shape

```javascript
{
  "isConnected": true,           // Whether emulator is responding

  "values": {                    // Processed values (after formula evaluation)
    "energy": 450,               // Numeric types → number
    "health": 1.0,               // float types → number
    "party_data": "AQID..."      // bytes type → Base64 string
  },

  "raw": {                       // Raw values (before formula evaluation)
    "rotation_y": 32768,         // The original u16 value
    "energy": 450                // Same as values when no formula
  },

  "settings": {                  // User-configured theme settings
    "show_timer": "true",
    "accent_color": "#6A5ACD"
  },

  "system": {
    "safeArea": {
      "top": 56,                 // Pixels from top (includes 56dp overlay button)
      "bottom": 0,
      "left": 0,
      "right": 0
    },
    "display": {
      "width": 1080,
      "height": 2400,
      "orientation": 0,          // 0, 90, 180, or 270
      "isDualScreen": false
    },
    "battery": {
      "level": 85,               // 0-100
      "isCharging": false
    },
    "thermal": {
      "cpuTemp": 42.5,           // Celsius
      "isThrottling": false
    }
  }
}
```

### Value Types by DataPoint Type

| Profile Type | `values` / `raw` JS Type | Notes |
|--------------|--------------------------|-------|
| `u8` | number | 0-255 |
| `u16_le`, `u16_be` | number | 0-65535 |
| `u32_le`, `u32_be` | number | 0-4294967295 |
| `float_le`, `float_be` | number | IEEE 754 float |
| `bytes` | string | Base64-encoded binary data |

When a data point has a `formula`, `values` contains the transformed result and `raw` contains the original integer.

### Parsing `bytes` Data Points

Many profiles use the `bytes` type for structured data (party arrays, enemy blocks, etc.). Decode and parse with `DataView`:

```javascript
function parseBytes(base64Str) {
  var binary = atob(base64Str);
  var bytes = new Uint8Array(binary.length);
  for (var i = 0; i < binary.length; i++) {
    bytes[i] = binary.charCodeAt(i);
  }
  return new DataView(bytes.buffer);
}

function updateData(base64Data, isInitial) {
  var data = JSON.parse(atob(base64Data));
  if (!data.isConnected) return;

  var view = parseBytes(data.values.party_data);

  // Read a little-endian u16 at byte offset 6
  var hp = view.getUint16(6, true);

  // Read a big-endian u32 at byte offset 0
  var id = view.getUint32(0, false);

  // Read a single byte at offset 0
  var level = view.getUint8(0);

  // Read a little-endian float at offset 8
  var posX = view.getFloat32(8, true);
}
```

The second argument to `getUint16` / `getUint32` / `getFloat32` is `littleEndian`:
- `true` for `_le` systems (SNES, Genesis, PS1, N64, GBA, PSP)
- `false` for `_be` systems (GCN, Wii)

See [[Platform Quirks]] for per-system endianness details.

## onGameClosed()

Called when the game disconnects (emulator closed or game unloaded). Use this to reset your UI to a waiting state.

```javascript
function onGameClosed() {
  document.getElementById('status').textContent = 'Waiting for game...';
}
```

## Timing

- `updateData` is called at the theme's configured polling rate. The default is ~5 Hz (every 200ms). Themes can set a custom rate via `pollingInterval` in `theme.json` (e.g. `1000` for 1 Hz). The effective rate may be capped by the console's `minPollingInterval` floor.
- On page load, the app calls `updateData` with `isInitial = true`. If the function isn't defined yet (script still loading), the app retries after 300ms.
- Keep your `updateData` handler fast. Avoid heavy DOM manipulation on every call. Diff against previous values and only update what changed.
