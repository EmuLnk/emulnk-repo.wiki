The `@emulink/sdk` package provides typed wrappers for themes built with a bundler (Vite). Vanilla HTML themes do not need it and can use the raw `updateData()` and `emulink.*` globals directly.

## Imports

```ts
import { registerTheme } from "@emulink/sdk";
import { write, writeVar, vibrate } from "@emulink/sdk";
import { decodeBase64ToDataView } from "@emulink/sdk";
```

The package is resolved by the dev server and build tooling via the path alias in `tsconfig.json`. No npm install step is needed as it lives in the repo's `sdk/` directory.

## registerTheme

Sets up `window.updateData` and `window.onGameClosed` handlers that decode the base64 payload and forward typed data to your callbacks. This replaces the manual `atob` + `JSON.parse` boilerplate.

```ts
import { registerTheme } from "@emulink/sdk";

interface MyValues {
  energy: number;
  health: number;
}

registerTheme<MyValues>({
  onUpdate(payload) {
    // payload.isConnected  boolean
    // payload.values       MyValues
    // payload.settings     Record<string, string>
  },
  onGameClosed() {
    // reset UI
  },
});
```

The generic parameter `T` types `payload.values` to match your profile's data points. If omitted it defaults to `Record<string, unknown>`.

## Bridge Wrappers

Typed wrappers around every `window.emulink` method. Safe to call when the bridge is unavailable, so calls are silently ignored (e.g. during local development in a browser).

```ts
import { write, writeVar, runMacro, vibrate, playSound, save, exit, openSettings, log } from "@emulink/sdk";

writeVar("wind_direction", 180);
write("0x09C6", 2, 999);
vibrate(100);
```

These are thin pass-throughs. Behaviour, parameters, and rate limits are identical to the raw `emulink.*` methods documented in [[Bridge Methods]].

| Function | Signature |
|----------|-----------|
| `write` | `(address: string, size: WriteSize, value: number) => void` |
| `writeVar` | `(varId: string, value: number) => void` |
| `runMacro` | `(macroId: string) => void` |
| `vibrate` | `(ms: number) => void` |
| `playSound` | `(fileName: string) => void` |
| `save` | `(key: string, value: string) => void` |
| `exit` | `() => void` |
| `openSettings` | `() => void` |
| `log` | `(message: string) => void` |

`WriteSize` is exported as a type: `1 | 2 | 4`.

## Decode Helpers

Utilities for parsing `bytes`-type data points (party arrays, enemy blocks, etc.).

```ts
import { decodeBase64, decodeBase64ToDataView, decodeBase64ToText } from "@emulink/sdk";
```

| Function | Returns | Use case |
|----------|---------|----------|
| `decodeBase64` | `Uint8Array` | Raw byte access |
| `decodeBase64ToDataView` | `DataView` | Structured binary parsing with `getUint16`, `getFloat32`, etc. |
| `decodeBase64ToText` | `string` | UTF-8 text embedded in a bytes field |

```ts
import { decodeBase64ToDataView } from "@emulink/sdk";

const view = decodeBase64ToDataView(payload.values.party_data as string);
const hp = view.getUint16(6, true); // little-endian u16 at offset 6
```

## Types

```ts
import type { EmuLnkPayload, ThemeCallbacks, WriteSize } from "@emulink/sdk";
```

| Type | Description |
|------|-------------|
| `EmuLnkPayload<T>` | Shape of the decoded payload: `isConnected`, `values`, `settings` |
| `ThemeCallbacks<T>` | Object passed to `registerTheme` containing `onUpdate` and optional `onGameClosed` |
| `WriteSize` | `1 \| 2 \| 4` |

## Transforms

The SDK includes a transforms pipeline that converts raw memory blobs into structured data (typed arrays, objects) before your `onUpdate` fires. This eliminates manual binary parsing in themes.

See [[SDK Transforms]] for the full guide, including available Gen 3 transforms, the anti-flicker pattern, and how to write your own.

## When to Use the SDK

- **Bundled themes** (TypeScript, Svelte, Lit, Solid, Preact Signals) benefit from the SDK's type safety, auto-completion, and cleaner code.
- **Vanilla HTML themes** can use the raw globals (`updateData`, `emulink.*`) directly with no build step.

Starter templates in `starters/` and example themes in `examples/` all use the SDK as a reference.
