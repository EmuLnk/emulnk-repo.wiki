Themes and profiles are submitted as pull requests to the [emulnk-repo](https://github.com/EmuLnk/emulnk-repo) repository.

## Content Types

| Type | Description |
|------|-------------|
| **Theme** | Full-screen layout. Single HTML file. |
| **Overlay** | Multiple draggable widgets. Each widget is a separate HTML file. |
| **Bundle** | Theme + overlay together. |
| **Widget** | Single widget. Users pick and arrange their own. |

## Submitting a Theme

### Folder Path

```
themes/{console}/{profileId}/{themeId}/
```

- **'{console}'**: console code from 'consoles.json' (e.g. 'GCN', 'NDS', 'PSP')
- **'{profileId}'**: profile ID from 'profiles/' (e.g. 'GZL', 'IPKE', 'MHFU')
- **'{themeId}'**: theme ID in PascalCase, '{ProfileId}{Purpose}' (e.g. 'GZLNavigator', 'IPKETypeBadges')

### Required Files

```
themes/{console}/{profileId}/{themeId}/
  theme.json         # Metadata, target profile, settings
  index.html         # Entry point (themes), or widgets/ folder (overlays)
  preview.png        # Preview image (shown in catalog)
```

### Optional Files

```
  style.css          # Stylesheet
  app.js             # JavaScript
  assets/            # Images, SVGs, sounds
  widgets/           # Widget HTML files (overlay/bundle type)
```

### Naming Conventions

- **Theme ID** = folder name = 'id' in 'theme.json'. Use '{ProfileId}{Purpose}' in PascalCase.
  - Examples: 'GZLNavigator', 'BPEPartyHUD', 'IPKEMoveEff', 'MH4UMonsterIntel'
- **File names** should not contain spaces. Use lowercase with hyphens for assets (e.g. 'boss-icon.png').

### Preview Image

- Format: PNG
- Resolution: 1080x2400 recommended (portrait, phone aspect ratio)
- Content: Screenshot of the theme in action with real game data
- Keep file size reasonable (under 500KB)

### Catalog Entry ('index.json' v2)

Add your theme under the matching game in 'index.json'. If the game doesn't exist yet, create a new game entry.

```json
{
  "profileId": "SM",
  "name": "Super Metroid",
  "console": "SNES",
  "themes": [
    {
      "id": "SMVisor",
      "name": "Visor",
      "author": "Your Name",
      "version": "1.0.0",
      "type": "theme",
      "tags": ["stats", "tracker"],
      "description": "One or two sentences describing what the theme does.",
      "minAppVersion": 1,
      "previewUrl": "https://raw.githubusercontent.com/EmuLnk/emulnk-repo/master/themes/SNES/SM/SMVisor/preview.png"
    }
  ]
}
```

#### Schema

Each **game** entry:
| Field | Required | Description |
|-------|----------|-------------|
| `profileId` | Yes | Must match a file in 'profiles/' |
| `name` | Yes | Full game name |
| `console` | Yes | Console code from 'consoles.json' |
| `coverUrl` | No | Game cover image URL (falls back to console icon) |
| `themes` | Yes | Array of theme entries |

Each **theme** entry:
| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Must match folder name |
| `name` | Yes | Display name |
| `author` | Yes | Author name |
| `version` | Yes | Semver version |
| `type` | Yes | 'theme', 'overlay', or 'bundle' |
| `tags` | Yes | Array of tag strings (see vocabulary below) |
| `description` | Yes | 1-2 sentence description |
| `minAppVersion` | Yes | Minimum app version required |
| `previewUrl` | No | URL to preview.png |

### Tag Vocabulary

| Tag | Meaning |
|-----|---------|
| `stats` | Shows hidden stats (IVs, EVs, HP, etc.) |
| `battle` | Active during combat |
| `minimap` | Map or navigation display |
| `navigation` | Positional awareness (compass, heading) |
| `radar` | Proximity/position radar |
| `tracker` | Progress tracking (bosses, items, objectives) |
| `party` | Party/team viewer |
| `types` | Type effectiveness/badges |
| `combat` | Combat-focused (monster HP, weapons) |
| `moves` | Move/skill information |

### Overlay Themes

When submitting an overlay or bundle theme:

- Include all widget HTML files referenced in 'widgets[].src' in your theme folder.
- Each widget HTML file must define 'updateData(base64Data, isInitial)' the same as 'index.html'.
- Preview image should show the overlay widgets on top of a game, so reviewers can see the intended layout.

### 'theme.json' Fields

The 'theme.json' manifest must include:

```json
{
  "id": "YourThemeId",
  "type": "theme",
  "targetProfileId": "SM",
  "targetConsole": "SNES",
  "meta": { ... },
  ...
}
```

- 'id' must match the folder name
- 'type' must be 'theme', 'overlay', or 'bundle'
- 'targetConsole' must match the console directory
- 'targetProfileId' must match the profile directory

### Widget Store ('widgets/' folder)

Each 'themes/{console}/{profileId}/' directory has a 'widgets/' folder for the per-game widget store. Don't put theme files in it.

## Submitting a Profile

### File

Place a single JSON file in 'profiles/':

```
profiles/YOURID.json
```

The file name should match the profile 'id' (e.g. 'SM.json' for 'id: "SM"').

### Requirements

- Valid JSON with all required fields (see [[Profile Format]]).
- 'gameIds' must accurately match the target game's serial(s).
- Addresses must be verified against the correct emulator core and game version.
- Use 'default' address key for the most common version.
- If the profile is for a ROM hack that shares most addresses with an existing game, use 'extends' to inherit from the base profile instead of duplicating everything. See [[Profile Format#Profile Inheritance]].

## Submitting a ROM Hash

ROM hashes let EmuLnk identify specific ROM versions and ROM hacks. Hashes are stored in 'hashes.json' at the repo root.

### Format

```json
{
  "a3f5c7d8e9b2...": {
    "profileId": "BPE",
    "label": "Pokemon Emerald (USA)",
    "version": "1.0"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| (key) | string | MD5 hash of the ROM |
| `profileId` | string | Profile ID to load for this ROM |
| `label` | string | Human-readable ROM name |
| `version` | string | ROM version or variant identifier |

Multiple hashes can point to the same profile (e.g. v1.0 and v1.1 of a hack with identical memory layouts).

### How to Get the Hash

1. Load the ROM in a patched emulator.
2. Open EmuLnk with dev mode enabled.
3. The ROM hash is shown on the launcher screen.
4. Add the hash to 'hashes.json' and submit a PR.

### ROM Hack Profiles

If your ROM hack has different memory addresses from the base game:

1. Create a new profile with 'extends' set to the base profile ID.
2. Override only the changed bundles or data points.
3. Add the ROM hash to 'hashes.json' pointing to your new profile.

## Review Criteria

Pull requests are reviewed for:

### Correctness
- Profile addresses are accurate and tested with real game data.
- Theme correctly decodes and displays data from the profile.
- Settings work as described.

### Safety
- **No external network requests.** Themes must work fully offline. No CDN scripts, API calls, or analytics.
- **No path traversal.** File references must stay within the theme directory.
- **No malicious writes.** Bridge writes ('emulink.write', 'emulink.writeVar') must be intentional and documented. Don't write to arbitrary addresses.

### Size
- Total theme folder size should be under **2MB**.
- Individual assets under **500KB** each.
- Minimize JavaScript. Don't bundle large frameworks.

### Quality
- Theme should be functional and provide real value to the player.
- UI should be readable and well-organized.
- Handle 'isConnected: false' and 'onGameClosed()' gracefully.

## Banned Patterns

CI runs 'pnpm validate' on every pull request. The following patterns are banned in theme source files (JS, TS, HTML, Svelte):

### Network APIs

Themes must work fully offline. These are banned:

- 'fetch()', 'XMLHttpRequest', 'new WebSocket', 'new EventSource', 'navigator.sendBeacon'

### Dynamic Code Execution

- 'eval()', 'document.write()'
- 'setTimeout' / 'setInterval' with string arguments (use function references instead)

### Client-Side Storage

Themes must use 'emulink.save()' for persistence. These are banned:

- 'localStorage', 'sessionStorage', 'IndexedDB', 'document.cookie'

### External Resources

No external URLs in 'src' or 'href' attributes. Bundle all assets locally.

### Escape Hatch

If a banned pattern is a false positive, add a comment on the same line:

```javascript
// emulink-allow: reading existing state for migration
localStorage.getItem('key');
```

The validator skips any line containing '// emulink-allow:'.

## Framework Policy

VDOM frameworks are banned because overlays update at 5-20 Hz in mobile WebViews, where VDOM diffing wastes CPU. The validator rejects imports from:

- React, ReactDOM, Vue, Angular, Preact (full)

Allowed frameworks:

- Vanilla JS/TS
- Svelte 5
- Lit
- SolidJS
- @preact/signals (signals-only, no VDOM)

## Bundle Size

Theme bundles (JS + CSS + HTML) must be under **500 KB**. A warning is issued at 400 KB. For TypeScript themes, the limit applies to the 'dist/' output after building.

## Testing Checklist

Before submitting, verify:

- [ ] Theme loads without JavaScript errors (check debug console).
- [ ] 'updateData()' handles first call ('isInitial = true') correctly.
- [ ] Data displays correctly when the game is running.
- [ ] 'onGameClosed()' resets the UI appropriately.
- [ ] All settings toggles work and persist across reloads.
- [ ] Theme renders correctly in both portrait and landscape.
- [ ] Safe area padding prevents content from being hidden behind the overlay.
- [ ] No external network requests (test in airplane mode with local files).
- [ ] Preview image is included and representative.
- [ ] 'theme.json' is valid and all fields are correct.
- [ ] Profile addresses verified with actual gameplay (if submitting a new profile).
- [ ] Overlay widgets render at default size and position (if overlay/bundle).
- [ ] Widgets are draggable and resizable in edit mode (if overlay/bundle).
- [ ] Widget HTML handles transparent background correctly (if overlay/bundle).
- [ ] 'theme.json' 'id' matches folder name.
- [ ] 'targetConsole' matches console directory.
- [ ] 'targetProfileId' matches profile directory.
- [ ] Tags use only allowed vocabulary values.

## Dev Mode Testing

The fastest way to iterate:

1. Clone the 'emulnk-repo' locally.
2. Start the dev server: 'pnpm dev' (provides '/__dev_reload' and '/__dev_sync')
3. Enable dev mode in EmuLnk and point to your server.
4. Edit files on your PC. The theme hot-reloads on your phone within 1 second.
5. Use 'emulink.log()' and 'console.log()' for debugging.
6. Once everything works, submit your PR.

## Build Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Dev server (plain mode with EmuLnk sync endpoints) |
| `pnpm dev --theme Name` | Dev server with Vite HMR for a specific theme |
| `pnpm build` | Build all TypeScript themes |
| `pnpm validate` | Structure + security + framework + bundle size checks |
| `pnpm new` | Scaffold a new theme from a starter template |
| `pnpm package` | Assemble release ZIP |
| `pnpm typecheck` | Type-check SDK, themes, and scripts |
| `pnpm clean` | Remove build artifacts |

## Starters

The 'starters/' directory contains copy-and-go templates for new themes. Run 'pnpm new' to scaffold from a starter. Available templates: vanilla-js, vanilla-ts, svelte, lit, solid, preact-signals.

The BPEPartyHUD example theme is implemented in 6 frameworks (vanilla JS, TypeScript, Svelte, Lit, Solid, Signals) in the 'starters/' directory, serving as reference implementations for each allowed framework.

## Questions?

Open an issue on the [emulnk-repo](https://github.com/EmuLnk/emulnk-repo/issues) for questions about theme development or profile creation.
