Themes and profiles are submitted as pull requests to the [emulnk-repo](https://github.com/EmuLnk/emulnk-repo) repository.

## Submitting a Theme

### Required Files

```
themes/YourTheme/
  theme.json         # Metadata, target profile, settings
  index.html         # Entry point
  preview.png        # Preview image (shown in catalog)
```

### Optional Files

```
  style.css          # Stylesheet
  app.js             # JavaScript
  *.mp3 / *.wav      # Sound files
  *.png / *.jpg      # Images
```

### Naming Conventions

- **Folder name** = theme `id` in `theme.json`. Use PascalCase (e.g. `GoldenEyeHUD`, `CrystalHUD`).
- **File names** should not contain spaces. Use lowercase with hyphens for assets (e.g. `boss-icon.png`).

### Preview Image

- Format: PNG
- Resolution: 1080x2400 recommended (portrait, phone aspect ratio)
- Content: Screenshot of the theme in action with real game data
- Keep file size reasonable (under 500KB)

### Catalog Entry

Add your theme to `index.json`:

```json
{
  "id": "YourTheme",
  "name": "Display Name",
  "author": "Your Name",
  "version": "1.0.0",
  "description": "One or two sentences describing what the theme does.",
  "type": "overlay",
  "targetProfileId": "SM",
  "minAppVersion": 1,
  "previewUrl": "https://raw.githubusercontent.com/EmuLnk/emulnk-repo/main/themes/YourTheme/preview.png"
}
```

> **Note:** The `"type"` field can be `"theme"`, `"overlay"`, or `"bundle"`. Omit it for regular themes (defaults to `"theme"`).

### Overlay Themes

When submitting an overlay or bundle theme:

- Include all widget HTML files referenced in `widgets[].src` in your theme folder.
- Each widget HTML file must define `updateData(base64Data, isInitial)` the same as `index.html`.
- Preview image should show the overlay widgets on top of a game, so reviewers can see the intended layout.

## Submitting a Profile

### File

Place a single JSON file in `profiles/`:

```
profiles/YOURID.json
```

The file name should match the profile `id` (e.g. `SM.json` for `id: "SM"`).

### Requirements

- Valid JSON with all required fields (see [[Profile Format]]).
- `gameIds` must accurately match the target game's serial(s).
- Addresses must be verified against the correct emulator core and game version.
- Use `"default"` address key for the most common version.

## Review Criteria

Pull requests are reviewed for:

### Correctness
- Profile addresses are accurate and tested with real game data.
- Theme correctly decodes and displays data from the profile.
- Settings work as described.

### Safety
- **No external network requests.** Themes must work fully offline. No CDN scripts, API calls, or analytics.
- **No path traversal.** File references must stay within the theme directory.
- **No malicious writes.** Bridge writes (`emulink.write`, `emulink.writeVar`) must be intentional and documented. Don't write to arbitrary addresses.

### Size
- Total theme folder size should be under **2MB**.
- Individual assets under **500KB** each.
- Minimize JavaScript. Don't bundle large frameworks.

### Quality
- Theme should be functional and provide real value to the player.
- UI should be readable and well-organized.
- Handle `isConnected: false` and `onGameClosed()` gracefully.

## Testing Checklist

Before submitting, verify:

- [ ] Theme loads without JavaScript errors (check debug console).
- [ ] `updateData()` handles first call (`isInitial = true`) correctly.
- [ ] Data displays correctly when the game is running.
- [ ] `onGameClosed()` resets the UI appropriately.
- [ ] All settings toggles work and persist across reloads.
- [ ] Theme renders correctly in both portrait and landscape.
- [ ] Safe area padding prevents content from being hidden behind the overlay.
- [ ] No external network requests (test in airplane mode with local files).
- [ ] Preview image is included and representative.
- [ ] `theme.json` is valid and all fields are correct.
- [ ] Profile addresses verified with actual gameplay (if submitting a new profile).
- [ ] Overlay widgets render at default size and position (if overlay/bundle).
- [ ] Widgets are draggable and resizable in edit mode (if overlay/bundle).
- [ ] Widget HTML handles transparent background correctly (if overlay/bundle).

## Dev Mode Testing

The fastest way to iterate:

1. Clone the `emulnk-repo` locally.
2. Start a local server: `python -m http.server 5500`
3. Enable dev mode in EmuLnk and point to your server.
4. Edit files on your PC. The theme hot-reloads on your phone within 1 second.
5. Use `emulink.log()` and `console.log()` for debugging.
6. Once everything works, submit your PR.

## Questions?

Open an issue on the [emulnk-repo](https://github.com/EmuLnk/emulnk-repo/issues) for questions about theme development or profile creation.
