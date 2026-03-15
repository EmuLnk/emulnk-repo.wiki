EmuLnk is a companion app for retro game emulators. It reads live game memory over UDP and renders real-time HTML themes (full-screen dashboards or floating overlay widgets) including HUDs, maps, trackers, and tools that enhance gameplay without modifying the game.

## Wiki Pages

**Getting Started**
- [[Getting Started]]: Install, configure, and run your first theme

**Theme Development**
- [[Theme Format]]: `theme.json` schema and file structure
- [[Theme API]]:The `updateData()` / `onGameClosed()` contract
- [[Bridge Methods]]: JavaScript bridge reference (`emulink.*`)
- [[SDK]]: Typed `@emulink/sdk` package for bundled themes
- [[WebView and CSS Guide]]: Android WebView constraints and CSS patterns

**Profile Development**
- [[Profile Format]]: Profile JSON schema, data types, pointers, formulas, macros
- [[Consoles and Detection]]: `consoles.json` and game identification
- [[Platform Quirks]]: Per-system memory layout notes for profile authors

**Reference**
- [[Supported Games]]: Games with profiles and hash entries

**Community**
- [[Contributing]]: How to submit themes and profiles
