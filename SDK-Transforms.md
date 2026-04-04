SDK Transforms convert raw memory blobs into structured data before your theme's `onUpdate` fires. Instead of manually decrypting Pokemon structs or parsing battle state in every theme, the SDK handles it once.

## How It Works

```
Raw memory (base64 blobs)
  -> SDK bridge decodes payload
  -> Transforms run in dependency order
  -> Structured data merged into values
  -> Theme onUpdate receives both raw + structured
```

When a profile declares transforms and a theme registers the matching functions, the bridge runs them automatically on every data update. Results are cached and only recomputed when inputs change.

## Registering Transforms

```ts
import { registerTheme } from "@emulink/sdk";
import { romTablesTransform, partyTransform, battleTransform } from "@emulink/sdk/transforms/gen3";
import type { Gen3RomTables, Gen3Pokemon, Gen3BattleState } from "@emulink/sdk/transforms/gen3";

registerTheme<MyValues>({
  transforms: [romTablesTransform, partyTransform, battleTransform],
  onUpdate({ values }) {
    // Raw blobs still available
    const rawParty = values.party_data; // base64 string

    // Structured data from transforms
    const tables = values.rom_tables as Gen3RomTables;
    const party = values.party as (Gen3Pokemon | null)[];
    const battle = values.battle as Gen3BattleState;

    // Use directly: no decryption, no manual parsing
    if (party[0]) {
      console.log(party[0].speciesName, party[0].level, party[0].hp);
    }
  }
});
```

The `transforms` array tells the SDK which transform functions to run. Order doesn't matter here as the SDK sorts them by dependency.

## Available Gen 3 Transforms

These cover Pokemon Emerald, FireRed, and LeafGreen.

### `romTablesTransform`

Decodes ROM lookup tables (species names, move names, ability names, items, catch rates, evolution data) from chunked base64 blobs into a single `Gen3RomTables` object.

Output key: `values.rom_tables`

Runs once and caches (ROM data is static).

### `partyTransform`

Decrypts and parses the 6 party slots using Gen 3 XOR encryption, substructure reordering, and the ROM tables for name lookups.

Output key: `values.party` (array of `Gen3Pokemon | null`)

Depends on `rom_tables`.

### `battleTransform`

Parses active battle state: battler stats, moves, types, abilities, field conditions (weather, side effects, stat stages).

Output key: `values.battle` (`Gen3BattleState`)

Depends on `rom_tables`.

## Gen3Pokemon Fields

| Field | Type | Description |
|-------|------|-------------|
| `speciesName` | string | Decoded from ROM table |
| `speciesId` | number | National Dex number |
| `internalSpeciesId` | number | Game's internal species ID |
| `level` | number | Current level |
| `hp` / `maxhp` | number | Current and max HP |
| `atk` / `def` / `speed` / `spatk` / `spdef` | number | Calculated stats |
| `nature` | Nature | `{ name, plus, minus }` |
| `ivs` / `evs` | StatBlock | `{ hp, atk, def, speed, spatk, spdef }` |
| `moves` | number[] | Move IDs (up to 4) |
| `pp` | number[] | Current PP per move |
| `ability` | number | Resolved ability ID |
| `heldItem` | number | Held item ID |
| `hiddenPower` | HiddenPower | `{ type, power }` |
| `isEgg` | boolean | Whether this slot is an egg |
| `friendship` | number | Friendship value (0-255) |

## Anti-Flicker Pattern

Party data can briefly read as zero during screen transitions. To avoid the UI blanking out, keep the previous party when count drops to 0:

```ts
let partyCount = 0;
let currentParty: (Gen3Pokemon | null)[] = [null, null, null, null, null, null];

onUpdate({ values }) {
  const transformParty = values.party as (Gen3Pokemon | null)[] | undefined;
  const newCount = Math.max(0, Math.min((values.party_count as number) || 0, 6));

  if (transformParty && (newCount > 0 || partyCount === 0)) {
    currentParty = transformParty;
    partyCount = newCount;
  }
  // Use currentParty for rendering
}
```

## ROM Tables Wrapper

Transforms output `Gen3RomTables` as a flat object. To keep existing component imports working, create a thin wrapper module:

```ts
// lib/rom-tables.ts
import type { Gen3RomTables } from "@emulink/sdk/transforms/gen3";
import { NUM_SPECIES } from "@emulink/sdk/transforms/gen3";

let tables: Gen3RomTables | undefined;

export function setRomTables(t: Gen3RomTables | undefined): void {
  tables = t;
}

export function getSpeciesName(internalId: number): string {
  if (tables?.speciesNames && internalId >= 0 && internalId < NUM_SPECIES) {
    return tables.speciesNames[internalId] ?? "???";
  }
  return "???";
}

// Same pattern for getMoveName, getAbilityName, getCatchRate, etc.
```

Then in `main.ts` call `setRomTables(values.rom_tables)` on each update. Components import from `lib/rom-tables.ts` as before.

## Writing a New Transform

Implement the `TransformDefinition` interface:

```ts
import type { TransformDefinition } from "@emulink/sdk/transforms";

export const myTransform: TransformDefinition = {
  id: "my_output",
  inputs: ["raw_blob_a", "raw_blob_b"],
  after: ["other_transform"], // optional dependency
  fn(ctx) {
    const a = ctx.values.raw_blob_a as string;
    const b = ctx.values.raw_blob_b as string;
    if (!a) return null; // skip if data not available

    // Parse the blobs...
    const result = parseMyData(a, b);
    return { my_output: result };
  }
};
```

The returned object is merged into `values`. Returning `null` skips the output for this frame.

The profile must also declare the transform in its `transforms` array with matching `id` and `inputs`. See [[Profile Format#Transforms]].
