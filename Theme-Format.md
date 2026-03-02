A theme is a folder containing at minimum `theme.json` and `index.html`.

## File Structure

```
MyTheme/
  theme.json       # Required — metadata, target profile, settings
  index.html       # Required — entry point loaded in WebView
  style.css        # Optional
  app.js           # Optional
  preview.png      # Optional — shown in the theme catalog
  sounds/          # Optional — audio files for emulink.playSound()
  images/          # Optional
```

## theme.json Schema

```json
{
  "id": "MyTheme",
  "targetProfileId": "SM",
  "targetConsole": "SNES",
  "meta": {
    "name": "My Theme",
    "author": "Your Name",
    "version": "1.0.0",
    "description": "A short description of what the theme does.",
    "minAppVersion": 1
  },
  "hideOverlay": false,
  "settings": [
    {
      "id": "show_timer",
      "label": "Show Timer",
      "type": "toggle",
      "default": "true"
    },
    {
      "id": "accent_color",
      "label": "Accent Color",
      "type": "color",
      "default": "#6A5ACD"
    },
    {
      "id": "layout",
      "label": "Layout",
      "type": "select",
      "default": "compact",
      "options": [
        { "value": "compact", "label": "Compact" },
        { "value": "full", "label": "Full" }
      ]
    }
  ]
}
```

### Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique identifier. Must match the folder name. |
| `targetProfileId` | string | Yes | Profile ID this theme reads data from (e.g. `"SM"`, `"GE"`). |
| `targetConsole` | string | Yes | Console ID from `consoles.json` (e.g. `"SNES"`, `"N64"`). |
| `meta` | object | Yes | Display metadata for the catalog. |
| `hideOverlay` | boolean | No | If `true`, hides the app's floating control overlay. Default `false`. |
| `settings` | array | No | User-configurable settings shown in the settings dialog. |

### meta Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Display name in the catalog. |
| `author` | string | Yes | Author name. |
| `version` | string | Yes | Semantic version (e.g. `"1.0.0"`). |
| `description` | string | Yes | Short description (1-2 sentences). |
| `minAppVersion` | integer | Yes | Minimum EmuLnk app version required. Currently `1`. |

### Settings

Settings appear in the theme's settings dialog (opened via the overlay gear icon or `emulink.openSettings()`). Changed values are persisted across sessions.

#### Setting Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique key. Appears in `data.settings` in your theme. |
| `label` | string | Yes | User-facing label. |
| `type` | string | Yes | One of: `"toggle"`, `"color"`, `"select"`. |
| `default` | string | Yes | Default value as a string. |
| `options` | array | For `select` | Array of `{ "value": "...", "label": "..." }` objects. |

#### Setting Types

- **`toggle`** — Boolean switch. Values: `"true"` or `"false"`.
- **`color`** — Color picker. Values: hex strings like `"#6A5ACD"`.
- **`select`** — Dropdown. Values: one of the strings from the `options` array.

### Reading Settings in Your Theme

Settings arrive in every `updateData()` call as `data.settings`:

```javascript
function updateData(base64Data, isInitial) {
  var data = JSON.parse(atob(base64Data));

  var showTimer = data.settings.show_timer !== 'false';
  var accentColor = data.settings.accent_color || '#6A5ACD';
  var layout = data.settings.layout || 'compact';
}
```

Use `emulink.save(key, value)` to persist a setting change from JavaScript (e.g. after a user interaction within the theme itself).

## index.html Requirements

The HTML file must define at least the `updateData` function as a global:

```javascript
function updateData(base64Data, isInitial) {
  // Decode and render
}
```

See [[Theme API]] for the full data contract.
