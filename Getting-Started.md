## Prerequisites

1. **EmuLnk app** installed on your Android device.
2. **A patched emulator** on the same device:
   - **RetroArch-LNK**: for GB, GBC, GBA, NES, SNES, Genesis, PS1, N64
   - **Dolphin-LNK**: for GameCube and Wii
   - **PPSSPP-LNK**: for PSP
   - **melonDS-LNK**: for NDS
   - **Azahar-LNK**: for 3DS
3. Both apps must be on the same device (communication is via 'localhost' UDP).

## Folder Structure

EmuLnk stores its data under 'Documents/EmuLink/' on your device:

```
Documents/EmuLink/
  consoles.json          # System definitions (auto-downloaded)
  profiles/
    SM.json              # Super Metroid profile
    GE.json              # GoldenEye profile
    ...
  themes/
    SMVisor/
      theme.json         # Theme metadata & settings
      index.html         # Entry point
      style.css           # (optional)
      app.js              # (optional)
      preview.png         # (optional, for catalog)
      ...
    GEMissionHUD/
      ...
  saves/
    SMVisor.json         # Persisted theme settings
```

Profiles and themes are downloaded from the emulnk-repo catalog. Custom files can be placed directly in these folders.

## Running a Theme

1. Open the emulator and load a game.
2. Open EmuLnk. It auto-detects the running game.
3. Select a theme from the catalog (or your local themes).
4. The theme renders on your screen.

EmuLnk supports three theme types:

- **Theme**: Full-screen dashboard on the second screen.
- **Overlay**: Floating widgets on top of the game.
- **Bundle**: Both a dashboard theme and overlay widgets in one package.

Overlay themes require the "Draw over other apps" permission (prompted during onboarding or when first launching an overlay).

## Dev Mode

Dev mode lets you develop themes on your PC and hot-reload them on your phone.

### Setup

1. In EmuLnk settings, enable **Dev Mode**.
2. Set the **Dev Server URL** to your PC's IP and port (e.g. 'http://192.168.1.100:5173').
3. On your PC, start the dev server:

```
cd emulnk-repo
pnpm dev
```

4. Select a theme in the app. It loads from your PC instead of local storage.

### Hot Reload

In dev mode, the WebView polls the dev server's '/__dev_reload' endpoint every second. When the server reports a newer modification timestamp for the theme directory, all widgets auto-reload.

### Bulk Sync

The dev server exposes a '/__dev_sync' endpoint that returns a ZIP of the entire repo (wrapped in a 'dev/' root folder). When dev mode is on, pressing the app's sync button hits this endpoint instead of the normal GitHub download, replacing your local EmuLnk content directory with the ZIP contents. **Note:** any local-only files not present in the repo (e.g. user-created profiles) will be removed during sync.

Use **hot reload** for iterating on a single theme (instant, no sync needed). Use **bulk sync** when you've added or removed files, updated profiles, or need the full directory structure refreshed on the device.

### Debug Console

JavaScript 'console.log()' output is captured and shown in the app's debug log. The 'emulink.log()' bridge method also writes to this log.

In debug builds, Chrome DevTools remote debugging is enabled. Connect via 'chrome://inspect' on your PC.

## Dev Environment Setup

### Dev Server

The dev server supports both TypeScript and vanilla themes:

- **Single theme with HMR:** 'pnpm dev --theme MyTheme' launches Vite with hot module replacement for the specified theme.
- **Plain mode:** 'pnpm dev' serves the full repo without HMR, providing '/__dev_reload' and '/__dev_sync' endpoints for EmuLnk.
- **Fixed port:** 'pnpm dev --port 5175' locks the server to a specific port (avoids port drift across restarts). The default is 5173.

### Windows Firewall

The dev server needs to accept inbound connections from your phone. Run this once in an elevated PowerShell:

```powershell
New-NetFirewallRule -DisplayName "EmuLnk Dev" -Direction Inbound -Protocol TCP -LocalPort 5173-5180 -Action Allow
```

### WSL2 Caveat

The dev server must run from **PowerShell (native Windows)**, not WSL2. WSL2's NAT layer blocks inbound connections from devices on your local network. Mirrored networking mode is unreliable. Always use a native Windows terminal.

### Chrome Remote Debugging

Debug builds have WebView debugging enabled. To inspect your theme live:

1. Connect your phone to your PC via USB (with USB debugging on).
2. Open 'chrome://inspect' in Chrome on your PC.
3. Your theme's WebView appears under "Remote Target" - click "inspect" to open DevTools.

This gives you the full Chrome DevTools experience: console, DOM inspector, CSS editing, network tab, and breakpoints, all running against real game data.

### Screen Mirroring

For development without constantly looking at your phone:

- **Linux/macOS:** [scrcpy](https://github.com/Genymobile/scrcpy) - lightweight USB/Wi-Fi screen mirroring.
- **Windows:** [ThorCPY](https://github.com/theswest/ThorCPY) - Windows-native scrcpy frontend.

## Your First Theme

Create a minimal theme to verify everything works.

### 1. Create 'theme.json'

```json
{
  "id": "MyFirstTheme",
  "targetProfileId": "SM",
  "targetConsole": "SNES",
  "meta": {
    "name": "My First Theme",
    "author": "You",
    "version": "1.0.0",
    "description": "A minimal test theme.",
    "minAppVersion": 1
  },
  "hideOverlay": false,
  "settings": []
}
```

### 2. Create 'index.html'

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      background: #121212;
      color: white;
      font-family: system-ui, sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
    }
    #status { font-size: 24px; }
  </style>
</head>
<body>
  <div id="status">Waiting for data...</div>
  <script>
    function updateData(base64Data, isInitial) {
      var json = atob(base64Data);
      var data = JSON.parse(json);

      if (data.isConnected) {
        document.getElementById('status').textContent =
          'Connected! Energy: ' + (data.values.energy || '?');
      } else {
        document.getElementById('status').textContent = 'Disconnected';
      }
    }

    function onGameClosed() {
      document.getElementById('status').textContent = 'Game closed';
    }
  </script>
</body>
</html>
```

### 3. Deploy

- **Dev mode:** Place the folder at 'emulnk-repo/themes/{Console}/{ProfileId}/MyFirstTheme/' on your PC and start the dev server.
- **Local:** Copy the 'MyFirstTheme/' folder to 'Documents/EmuLink/themes/' on your device.

Load Super Metroid in RetroArch-LNK, open EmuLnk, and select your theme.
