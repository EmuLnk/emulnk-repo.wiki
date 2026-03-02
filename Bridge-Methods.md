The `emulink` JavaScript object is injected into the WebView and provides methods for themes to interact with the emulator and the app.

> **Overlay Widgets:** Overlay widgets use a lightweight bridge. Available: `write()`, `writeVar()`, `runMacro()`, `vibrate()`, `playSound()`, `log()`.
> Not available in overlays: `save()`, `exit()`, `openSettings()`.

## Memory Write

### emulink.write(address, size, value)

Writes a value directly to emulator memory.

| Parameter | Type | Description |
|-----------|------|-------------|
| `address` | string | Hex address (e.g. `"0x09C2"`). |
| `size` | number | Byte size: `1`, `2`, or `4`. |
| `value` | number | Integer value to write. |

```javascript
// Write 999 (u16) to address 0x09C6
emulink.write("0x09C6", 2, 999);
```

**Rate limit:** 30 writes per second (1-second sliding window). Excess writes are silently dropped.

### emulink.writeVar(varId, value)

Writes a value to a named data point from the active profile. The app resolves the address using the same address resolution as reads (exact gameId, 4-char, 3-char, default fallback).

| Parameter | Type | Description |
|-----------|------|-------------|
| `varId` | string | Data point ID from the profile (e.g. `"energy"`). |
| `value` | number | Integer value to write. |

```javascript
// Set energy to 1499
emulink.writeVar("energy", 1499);
```

**Rate limit:** Same 30/sec limit shared with `write()`.

## Macros

### emulink.runMacro(macroId)

Executes a named macro from the active profile. Macros are multi-step write sequences with optional delays, useful for cheat codes, item spawning, or multi-address modifications that must happen in order.

| Parameter | Type | Description |
|-----------|------|-------------|
| `macroId` | string | Macro ID from the profile's `macros` array. |

```javascript
emulink.runMacro("max_health");
```

See [[Profile Format]] for how to define macros.

## Feedback

### emulink.vibrate(ms)

Triggers haptic feedback on the device.

| Parameter | Type | Description |
|-----------|------|-------------|
| `ms` | number | Duration in milliseconds. Clamped to 1-5000. |

```javascript
// Short buzz on damage
emulink.vibrate(100);
```

**Rate limit:** Minimum 50ms between calls. Calls within the cooldown are silently dropped.

### emulink.playSound(fileName)

Plays an audio file from the theme's directory.

| Parameter | Type | Description |
|-----------|------|-------------|
| `fileName` | string | File name relative to the theme folder (e.g. `"alert.mp3"`). |

```javascript
emulink.playSound("alert.mp3");
```

**Rate limit:** Minimum 200ms between calls.

In dev mode, sound files are fetched from the dev server over HTTP. In normal mode, they're loaded from the local theme directory.

Path traversal is blocked. File names containing `..` or `/` prefixes are rejected.

## Settings & UI

### emulink.save(key, value)

Persists a theme setting. Saved to `{themeId}.json` in the saves directory. The saved value will appear in `data.settings` on subsequent `updateData` calls and across sessions.

| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | string | Setting ID (must match a setting defined in `theme.json`). |
| `value` | string | New value. |

```javascript
emulink.save("accent_color", "#FF6B6B");
```

### emulink.openSettings()

Opens the theme settings dialog (same as tapping the gear icon on the overlay).

```javascript
emulink.openSettings();
```

### emulink.exit()

Closes the current theme and returns to the theme selection screen.

```javascript
emulink.exit();
```

## Debugging

### emulink.log(message)

Writes a message to the app's debug log. Visible in the debug console within the app.

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | string | Log message. |

```javascript
emulink.log("Player HP: " + hp);
```

Standard `console.log()` output is also captured and shown in the debug log with `[JS]` prefix.

## Summary Table

| Method | Rate Limit | Overlay | Description |
|--------|-----------|---------|-------------|
| `write(addr, size, val)` | 30/sec | ✓ | Direct memory write |
| `writeVar(varId, val)` | 30/sec (shared) | ✓ | Write to named data point |
| `runMacro(macroId)` | None | ✓ | Execute macro sequence |
| `vibrate(ms)` | 50ms interval | ✓ | Haptic feedback |
| `playSound(file)` | 200ms interval | ✓ | Play audio file |
| `save(key, val)` | None | ✗ | Persist setting |
| `log(msg)` | None | ✓ | Debug log |
| `exit()` | None | ✗ | Close theme |
| `openSettings()` | None | ✗ | Show settings dialog |
