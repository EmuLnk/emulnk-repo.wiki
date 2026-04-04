A theme is a folder containing at minimum `theme.json` and `index.html`.

## File Structure

```
MyTheme/
  theme.json       # Required: metadata, target profile, settings
  index.html       # Required: entry point loaded in WebView
  style.css        # Optional
  app.js           # Optional
  preview.png      # Optional: shown in the theme catalog
  sounds/          # Optional: audio files for emulink.playSound()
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
| `type` | string | No | `"theme"`, `"overlay"`, or `"bundle"`. Defaults to `"theme"`. |
| `hideOverlay` | boolean | No | If `true`, hides the app's floating control overlay. Default `false`. |
| `pollingInterval` | integer | No | Preferred memory polling rate in milliseconds. Default `200` (~5 Hz). See [Polling Interval](#polling-interval). |
| `settings` | array | No | User-configurable settings shown in the settings dialog. |
| `screenTarget` | string | No | `"primary"` or `"secondary"`. Controls which display renders the theme in dual-screen mode. Themes default to `"secondary"`, overlays to `"primary"`. |
| `uses` | string[] | No | Bundle names or data point IDs this theme reads. Omit to read everything. See [Selective Reads](#selective-reads). |
| `credits` | array | No | Attribution array: `[{ "name", "url", "reason" }]`. Same schema as profile credits. |
| `widgets` | array | For overlay/bundle | Widget definitions for floating overlay panels. |

### Theme Types

EmuLnk supports three theme types, controlled by the `type` field:

- **`theme`** (default): A full-screen dashboard rendered on the second screen. This is the standard theme type. If `type` is omitted, the theme is treated as a regular full-screen theme.
- **`overlay`**: Floating widgets rendered on top of the game on the primary screen. Overlay themes must define a `widgets` array. They do not use `index.html` as an entry point; each widget has its own HTML file.
- **`bundle`**: Combines a full-screen dashboard theme (`index.html`) with floating overlay widgets (`widgets` array). The dashboard renders on the second screen while widgets float over the game.

### Widget Config

Overlay and bundle themes define their floating widgets in the `widgets` array. Each entry describes a single draggable panel:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique widget identifier. |
| `label` | string | Yes | Display name shown in edit mode. |
| `src` | string | Yes | HTML file path relative to the theme folder. |
| `defaultWidth` | int | Yes | Default width in dp. |
| `defaultHeight` | int | Yes | Default height in dp. |
| `defaultX` | int | No | Default X position (default: `0`). |
| `defaultY` | int | No | Default Y position (default: `0`). |
| `resizable` | boolean | No | Whether the user can resize the widget (default: `true`). |
| `transparent` | boolean | No | Transparent WebView background (default: `true`). |
| `minWidth` | int | No | Minimum width in dp (default: `60`). |
| `minHeight` | int | No | Minimum height in dp (default: `60`). |
| `screenTarget` | string | No | `"primary"` or `"secondary"`. Selects which screen to render on in dual-screen mode (default: `"primary"`). |

Each widget HTML file must define `updateData(base64Data, isInitial)` just like a full theme's `index.html`. Widgets receive the same data payload.

> **Note:** Overlay widgets use a lightweight bridge. Available: `write()`, `writeVar()`, `runMacro()`, `vibrate()`, `playSound()`, `log()`. Only `save()`, `exit()`, and `openSettings()` are unavailable. See [[Bridge Methods]] for details.

#### Example: Overlay theme.json

```json
{
  "id": "MetroidOverlay",
  "type": "overlay",
  "targetProfileId": "SM",
  "targetConsole": "SNES",
  "meta": {
    "name": "Metroid Overlay",
    "author": "Your Name",
    "version": "1.0.0",
    "description": "Floating HP and ammo counters for Super Metroid.",
    "minAppVersion": 1
  },
  "widgets": [
    {
      "id": "hp",
      "label": "Health",
      "src": "hp.html",
      "defaultWidth": 200,
      "defaultHeight": 60
    },
    {
      "id": "ammo",
      "label": "Missiles",
      "src": "ammo.html",
      "defaultWidth": 150,
      "defaultHeight": 60,
      "defaultX": 0,
      "defaultY": 70
    }
  ]
}
```

#### Example: Bundle theme.json

```json
{
  "id": "MetroidBundle",
  "type": "bundle",
  "targetProfileId": "SM",
  "targetConsole": "SNES",
  "meta": {
    "name": "Metroid Bundle",
    "author": "Your Name",
    "version": "1.0.0",
    "description": "Full dashboard on second screen plus floating HP overlay.",
    "minAppVersion": 1
  },
  "hideOverlay": false,
  "settings": [],
  "widgets": [
    {
      "id": "hp",
      "label": "Health Bar",
      "src": "widgets/hp.html",
      "defaultWidth": 220,
      "defaultHeight": 50,
      "resizable": true,
      "transparent": true
    }
  ]
}
```

A bundle theme also requires `index.html` for the full-screen dashboard, in addition to the widget HTML files.

### meta Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Display name in the catalog. |
| `author` | string | Yes | Author name. |
| `version` | string | Yes | Semantic version (e.g. `"1.0.0"`). |
| `description` | string | Yes | Short description (1-2 sentences). |
| `minAppVersion` | integer | Yes | Minimum EmuLnk app version required. Currently `1`. |
| `credits` | array | No | Array of credit/attribution strings. |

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
| `category` | string | No | Groups settings under a heading in the dialog (e.g. `"Party"`, `"Battle"`). |
| `hidden` | boolean | No | If `true`, the setting is not shown in the dialog. Useful for internal state persisted via `emulink.save()`. |

#### Setting Types

- **`toggle`**: Boolean switch. Values: `true` or `false`.
- **`color`**: Color picker. Values: hex strings like `#6A5ACD`.
- **`select`**: Dropdown. Values: one of the strings from the `options` array.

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

### Polling Interval

By default, EmuLnk polls emulator memory at 200ms (~5 Hz). Themes can request a different rate by setting `pollingInterval` in `theme.json`:

```json
{
  "pollingInterval": 1000
}
```

This is useful for themes that don't need high-frequency updates (e.g. a team roster or map that changes rarely), saving battery and CPU.

The effective polling rate is resolved as:

```
max(console.minPollingInterval, theme.pollingInterval)
```

clamped to **50-5000ms**. If a console defines a `minPollingInterval` floor (see [[Consoles and Detection]]), the app will never poll faster than the console allows. If the theme omits `pollingInterval`, the default 200ms is used.

## Selective Reads

The `uses` field tells the app which data to poll, skipping everything else. This improves performance on profiles with many data points.

```json
{
  "uses": ["party", "battle", "save1_region", "rom_species_names"]
}
```

Values can be bundle names or individual data point IDs. Both are checked. If `uses` is omitted, all data points are read (backwards compatible).

For a profile with 40+ data points, a party-only theme that declares `"uses": ["party"]` drops to just a few reads per cycle.

## index.html Requirements

The HTML file must define at least the `updateData` function as a global:

```javascript
function updateData(base64Data, isInitial) {
  // Decode and render
}
```

See [[Theme API]] for the full data contract.
