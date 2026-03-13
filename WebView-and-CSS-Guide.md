EmuLnk themes run inside an Android WebView. This page covers the WebView configuration, CSS patterns, and gotchas to be aware of.

## WebView Configuration

The app configures the WebView with these settings:

| Setting | Value | Notes |
|---------|-------|-------|
| JavaScript | Enabled | Required for 'updateData()' |
| DOM Storage | Enabled | The WebView enables DOM Storage, but CI validation bans 'localStorage' and 'sessionStorage'. Use 'emulink.save()' instead. |
| File Access | **Disabled** | Cannot load 'file://' URLs |
| Content Access | **Disabled** | Cannot load 'content://' URLs |
| Cache | **Disabled** | 'LOAD_NO_CACHE', always fresh |
| Zoom | **Disabled** | No pinch-to-zoom, no zoom controls |
| Mixed Content | Never (release) / Always (debug) | HTTPS-only in release builds |
| Web Debugging | Debug builds only | 'chrome://inspect' on connected PC |

### URL Loading

- **Normal mode:** Theme files are served from the local filesystem. Requests to 'https://app.emulink/*' are intercepted and mapped to the theme's directory. External URLs are blocked.
- **Dev mode:** Theme files are loaded from the dev server URL (e.g. 'http://192.168.1.100:5173/themes/MyTheme/index.html').

### Console Output

All 'console.log()', 'console.warn()', and 'console.error()' output is captured and shown in the app's debug log with a '[JS]' prefix, including the source file and line number.

## CSS Patterns

### Full-Screen Layout

Use '100vh' for full-screen height. Flexbox and grid percentage heights can be unreliable in Android WebView:

```css
body {
  margin: 0;
  height: 100vh;
  overflow: hidden;
}
```

### Safe Area

The 'system.safeArea' object in GameData provides insets in pixels:

- 'top': Includes the 56dp overlay button area. Always account for this unless 'hideOverlay' is 'true'.
- 'bottom': Navigation bar area (if present).
- 'left', 'right': Notch/cutout areas on landscape.

```javascript
function updateData(base64Data, isInitial) {
  var data = JSON.parse(atob(base64Data));

  if (isInitial) {
    var sa = data.system.safeArea;
    document.body.style.paddingTop = sa.top + 'px';
    document.body.style.paddingBottom = sa.bottom + 'px';
    document.body.style.paddingLeft = sa.left + 'px';
    document.body.style.paddingRight = sa.right + 'px';
  }
}
```

Alternatively, use CSS custom properties:

```javascript
if (isInitial) {
  var sa = data.system.safeArea;
  document.documentElement.style.setProperty('--safe-top', sa.top + 'px');
  document.documentElement.style.setProperty('--safe-bottom', sa.bottom + 'px');
}
```

```css
.header {
  padding-top: var(--safe-top, 56px);
}
```

### Transparent Background

If you want the game to show through your theme (overlay mode), use a transparent background:

```css
body {
  background: transparent;
}

.hud-panel {
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(4px);
}
```

### Tabular Numbers

For counters, HP values, and timers, use 'tabular-nums' so digits don't shift as values change:

```css
.counter {
  font-variant-numeric: tabular-nums;
}
```

### CSS Custom Properties for Theming

Use custom properties to support color settings from 'theme.json':

```css
:root {
  --accent: #6A5ACD;
  --bg: #121212;
  --text: #FFFFFF;
}

.bar-fill {
  background: var(--accent);
}
```

```javascript
if (isInitial) {
  var accent = data.settings.accent_color || '#6A5ACD';
  document.documentElement.style.setProperty('--accent', accent);
}
```

### Flex Column Layout

A common pattern from existing themes: header with safe area, scrollable content, fixed footer:

```css
body {
  margin: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  font-family: system-ui, -apple-system, sans-serif;
  background: #121212;
  color: #fff;
}

.header {
  flex-shrink: 0;
  padding: 8px 16px;
  padding-top: calc(var(--safe-top, 56px) + 8px);
}

.content {
  flex: 1;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
}

.footer {
  flex-shrink: 0;
  padding: 8px 16px;
  padding-bottom: calc(var(--safe-bottom, 0px) + 8px);
}
```

## Canvas Rendering

For map or radar themes, use '<canvas>' with device pixel ratio for sharp rendering:

```javascript
var canvas = document.getElementById('map');
var ctx = canvas.getContext('2d');
var dpr = window.devicePixelRatio || 1;

function resizeCanvas() {
  var rect = canvas.getBoundingClientRect();
  canvas.width = rect.width * dpr;
  canvas.height = rect.height * dpr;
  ctx.scale(dpr, dpr);
}

resizeCanvas();
window.addEventListener('resize', resizeCanvas);
```

Set the CSS size separately from the canvas resolution:

```css
canvas {
  width: 100%;
  height: 100%;
  display: block;
}
```

## Performance Tips

- **Diff before updating DOM.** Don't rewrite the entire page on every 'updateData' call. Compare against previous values and only touch elements that changed.
- **Use 'textContent' over 'innerHTML'** when setting text. It's faster and avoids HTML parsing.
- **Avoid forced reflows.** Don't read layout properties (like 'offsetHeight') immediately after writing style changes.
- **Minimize DOM nodes.** Android WebView is slower than desktop Chrome. Keep your DOM lean.
- **Use 'requestAnimationFrame'** for canvas updates instead of redrawing in every 'updateData' call if the visual update rate can be lower than 5 Hz.

## Libraries

No external libraries are needed. Vanilla JS, CSS, and the Canvas API cover all current theme use cases. The WebView has no network access in normal mode (only in dev mode), so external CDN scripts won't load.

If you need a library, bundle it as a local '.js' file in your theme directory.

## Remote Debugging

In debug builds, Chrome DevTools is available:

1. Connect your phone to your PC via USB.
2. Enable USB debugging on your phone.
3. Open 'chrome://inspect' in Chrome on your PC.
4. Your WebView should appear under "Remote Target". Click "inspect" to open DevTools.
