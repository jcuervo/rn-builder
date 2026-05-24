# Stack: Local Storage

## Overview

Storage covers persistent on-device data. There are three storage concerns:

1. **Secrets** (tokens, keys, anything sensitive) — fixed pick: **`expo-secure-store`**. No menu.
2. **General key-value** (preferences, flags, draft state, Zustand `persist` backend) — menu below.
3. **Structured / relational** (entities, lists, queries with joins, sync) — menu below.

A typical project uses two storage backends: `expo-secure-store` for tokens + one of the menu options for everything else.

## Menu

| Option | One-line trade-off | Subpath |
|---|---|---|
| **MMKV** (Recommended for KV) | Fastest (~30× AsyncStorage), synchronous, mmap-backed, simple KV | `react-native-mmkv` |
| expo-sqlite + Drizzle ORM | Relational + typed; full SQL with type-safe queries | `expo-sqlite` + `drizzle-orm` |
| WatermelonDB | Reactive ORM with built-in sync engine for offline-first | `@nozbe/watermelondb` |
| Op-SQLite | High-performance SQLite (faster than expo-sqlite) | `@op-engineering/op-sqlite` |
| AsyncStorage | Legacy, slow, but ubiquitous in older code | `@react-native-async-storage/async-storage` |

## Decision Flow

```
Need to store auth tokens, refresh tokens, or anything sensitive?
   └─ ALWAYS expo-secure-store, regardless of other picks

Need relational queries, joins, transactions, or > ~1MB structured data?
   ├─ Yes → expo-sqlite + Drizzle (typed) or Op-SQLite (perf)
   └─ No → continue

Need offline-first with bi-directional sync to a backend?
   └─ WatermelonDB (built-in sync engine)
      OR Legend State + MMKV (sync via Legend State's plugins)

Just key-value (preferences, flags, Zustand persist)?
   └─ MMKV

Joining a legacy project on AsyncStorage?
   └─ Stay on AsyncStorage; migrate per-feature if desired

When in doubt for general KV → MMKV.
```

---

## Fixed pick: expo-secure-store (secrets only)

### Install

```bash
npx expo install expo-secure-store
```

### Quick Pattern

`src/lib/secureStore.ts`:

```ts
import * as SecureStore from 'expo-secure-store';

export const secureStore = {
  async get(key: string) {
    return SecureStore.getItemAsync(key);
  },
  async set(key: string, value: string) {
    return SecureStore.setItemAsync(key, value, {
      keychainAccessible: SecureStore.WHEN_UNLOCKED_THIS_DEVICE_ONLY,
    });
  },
  async remove(key: string) {
    return SecureStore.deleteItemAsync(key);
  },
};
```

Backed by iOS Keychain and Android Keystore (hardware-backed when available). Tokens never go anywhere else.

---

## Option A — MMKV (Recommended for KV)

### Install

```bash
npx expo install react-native-mmkv react-native-nitro-modules
```

MMKV v4 is a Nitro Module (C++/JSI, no bridge). `react-native-nitro-modules` is a required peer; the install will fail or silently fall back to v2 without it.

### Quick Pattern

`src/lib/mmkv.ts`:

```ts
import { MMKV } from 'react-native-mmkv';

export const mmkv = new MMKV({ id: 'app' });

// Zustand-compatible storage adapter
export const mmkvStorage = {
  getItem: (name: string) => mmkv.getString(name) ?? null,
  setItem: (name: string, value: string) => mmkv.set(name, value),
  removeItem: (name: string) => mmkv.delete(name),
};
```

Usage:

```ts
mmkv.set('theme', 'dark');
mmkv.set('lastVisit', Date.now());
mmkv.set('isPremium', true);

const theme = mmkv.getString('theme');
const isPremium = mmkv.getBoolean('isPremium');
```

Reactive reads:

```ts
import { useMMKVString } from 'react-native-mmkv';

function ThemeBadge() {
  const [theme] = useMMKVString('theme', mmkv);
  return <Text>{theme ?? 'system'}</Text>;
}
```

### When to pick MMKV

- General KV for preferences, flags, draft state
- Backend for Zustand `persist` or Jotai `atomWithStorage`
- Need synchronous reads (e.g., reading auth flag before first render)

### When NOT to pick MMKV

- Need relational queries → SQLite
- Storing blobs > 5 MB → use `expo-file-system`
- Sync engine required → WatermelonDB or Legend State + plugin

### Deep Dive

**Encryption**:

```ts
import { MMKV } from 'react-native-mmkv';
import * as SecureStore from 'expo-secure-store';

const keyName = 'mmkv-key';
let key = await SecureStore.getItemAsync(keyName);
if (!key) {
  key = crypto.randomUUID();
  await SecureStore.setItemAsync(keyName, key);
}

export const mmkv = new MMKV({ id: 'app', encryptionKey: key });
```

Useful for any PII in MMKV.

**Per-user isolation**:

```ts
const userMmkv = new MMKV({ id: `user-${userId}` });
```

On sign-out, `userMmkv.clearAll()` wipes per-user data without touching app-level prefs.

### Common Pitfalls (MMKV)

- **Storing tokens in MMKV** — security incident waiting. Use `expo-secure-store`.
- **Clearing all of MMKV on sign-out** — wipes per-app prefs. Use per-user instances.
- **JSON-stringifying large objects synchronously** — blocks UI. For > 100 KB, use SQLite.
- **No migrations on shape change** — write a one-shot boot migration when stored schema changes.

---

## Option B — expo-sqlite + Drizzle ORM

### Install

```bash
npx expo install expo-sqlite
npm i drizzle-orm
npm i -D drizzle-kit
```

### Quick Pattern

`src/db/schema.ts`:

```ts
import { sqliteTable, text, integer } from 'drizzle-orm/sqlite-core';

export const products = sqliteTable('products', {
  id: text('id').primaryKey(),
  title: text('title').notNull(),
  priceCents: integer('price_cents').notNull(),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
});

export type Product = typeof products.$inferSelect;
export type NewProduct = typeof products.$inferInsert;
```

`src/db/index.ts`:

```ts
import { openDatabaseSync } from 'expo-sqlite';
import { drizzle } from 'drizzle-orm/expo-sqlite';
import * as schema from './schema';

const expoDb = openDatabaseSync('app.db');
export const db = drizzle(expoDb, { schema });
```

`drizzle.config.ts`:

```ts
import type { Config } from 'drizzle-kit';

export default {
  schema: './src/db/schema.ts',
  out: './drizzle',
  dialect: 'sqlite',
  driver: 'expo',
} satisfies Config;
```

Generate + apply migrations:

```bash
npx drizzle-kit generate
```

In root layout, run migrations on boot:

```tsx
import { useMigrations } from 'drizzle-orm/expo-sqlite/migrator';
import migrations from '@/../drizzle/migrations';
import { db } from '@/db';

function RootLayout() {
  const { success, error } = useMigrations(db, migrations);
  if (error) return <ErrorScreen error={error} />;
  if (!success) return <SplashScreen />;
  return <Stack />;
}
```

Queries:

```ts
import { db } from '@/db';
import { products } from '@/db/schema';
import { eq } from 'drizzle-orm';

const all = await db.select().from(products);
const one = await db.select().from(products).where(eq(products.id, 'abc')).get();

await db.insert(products).values({
  id: 'abc',
  title: 'New product',
  priceCents: 1999,
  createdAt: new Date(),
});
```

### When to pick expo-sqlite + Drizzle

- Need relational queries / joins
- Want type-safe SQL with autocomplete
- Building anything with > a few entity types
- Need transactions

### When NOT to pick expo-sqlite + Drizzle

- Just need KV (Drizzle for one table is overkill)
- Need bi-directional sync (WatermelonDB is purpose-built)
- Need maximum SQLite perf (Op-SQLite is faster)

### Deep Dive

**Transactions**:

```ts
await db.transaction(async (tx) => {
  await tx.insert(products).values({ ... });
  await tx.update(stock).set({ count: 0 }).where(eq(stock.productId, 'abc'));
});
```

**Drizzle Studio** (browse the DB visually):

```bash
npx drizzle-kit studio
```

Pair with `react-native-quick-sqlite-studio` for in-app inspection.

### Common Pitfalls (expo-sqlite + Drizzle)

- **No migration on boot** — schema drift between dev rebuilds and prod crashes silently.
- **Heavy queries on JS thread** — use background execution patterns; SQLite is fast but big result sets cost.
- **Schema in JS files** — Drizzle reads `.ts` directly; that's fine, just don't fork the schema into multiple files without re-exporting.

---

## Option C — WatermelonDB

### Install

```bash
npx expo install @nozbe/watermelondb @nozbe/with-observables
```

WatermelonDB requires JSC (not Hermes) historically — verify current compatibility before adopting. May require a custom dev client.

### Quick Pattern

Schema:

```ts
// src/db/schema.ts
import { appSchema, tableSchema } from '@nozbe/watermelondb';

export default appSchema({
  version: 1,
  tables: [
    tableSchema({
      name: 'products',
      columns: [
        { name: 'title', type: 'string' },
        { name: 'price_cents', type: 'number' },
        { name: 'created_at', type: 'number' },
      ],
    }),
  ],
});
```

Model:

```ts
// src/db/Product.ts
import { Model } from '@nozbe/watermelondb';
import { field, date } from '@nozbe/watermelondb/decorators';

export class Product extends Model {
  static table = 'products';

  @field('title') title!: string;
  @field('price_cents') priceCents!: number;
  @date('created_at') createdAt!: Date;
}
```

Database:

```ts
// src/db/index.ts
import { Database } from '@nozbe/watermelondb';
import SQLiteAdapter from '@nozbe/watermelondb/adapters/sqlite';
import schema from './schema';
import { Product } from './Product';

const adapter = new SQLiteAdapter({ schema });

export const database = new Database({
  adapter,
  modelClasses: [Product],
});
```

Observable queries:

```tsx
import { withObservables } from '@nozbe/with-observables';
import { database } from '@/db';

const enhance = withObservables([], () => ({
  products: database.collections.get<Product>('products').query().observe(),
}));

const ProductList = enhance(({ products }: { products: Product[] }) => (
  <FlashList data={products} renderItem={({ item }) => <Row product={item} />} />
));
```

### When to pick WatermelonDB

- Offline-first app with backend sync
- Reactive UI tied to local DB changes (auto-rerender on mutation)
- Large datasets where lazy loading per query matters

### When NOT to pick WatermelonDB

- Don't need sync
- Want compile-time typed SQL (Drizzle is sharper)
- Simple data model with few relationships

### Deep Dive

**Sync** with a backend requires implementing `synchronize()` — push local changes, pull remote changes, apply. Non-trivial; budget for it.

### Common Pitfalls (WatermelonDB)

- **Hermes compatibility** — verify per current Expo SDK; may need JSC.
- **Decorators require Babel config** — `@babel/plugin-proposal-decorators` with `{ legacy: true }`.
- **Sync logic complexity** — most projects underestimate the sync work.

---

## Option D — Op-SQLite

### Install

```bash
npx expo install @op-engineering/op-sqlite
```

### Quick Pattern

```ts
import { open } from '@op-engineering/op-sqlite';

const db = open({ name: 'app.db' });

db.execute('CREATE TABLE IF NOT EXISTS products (id TEXT PRIMARY KEY, title TEXT, price_cents INTEGER)');

await db.executeAsync(
  'INSERT INTO products (id, title, price_cents) VALUES (?, ?, ?)',
  ['abc', 'New product', 1999],
);

const result = await db.executeAsync('SELECT * FROM products');
console.log(result.rows);
```

Works with Drizzle via its `op-sqlite` driver:

```ts
import { drizzle } from 'drizzle-orm/op-sqlite';
import { open } from '@op-engineering/op-sqlite';

const opDb = open({ name: 'app.db' });
export const db = drizzle(opDb);
```

### When to pick Op-SQLite

- Need maximum SQLite performance (large datasets, complex queries)
- Need extensions (sqlcipher for encryption, sqlite-vec for vector search, libsql)
- Hot-path read/write patterns where expo-sqlite is a bottleneck

### When NOT to pick Op-SQLite

- expo-sqlite is already fast enough (it usually is)
- Want the simplest Expo-blessed default

### Deep Dive

Op-SQLite is faster than expo-sqlite because it uses the SQLite C library directly via JSI without bridging overhead, and supports compile-time SQLite options that the Expo build doesn't expose.

Pair with Drizzle for typed queries when chosen.

### Common Pitfalls (Op-SQLite)

- **Not a drop-in for expo-sqlite** — API shapes differ in places.
- **Config plugin required** for some advanced features (sqlcipher, custom extensions).

---

## Option E — AsyncStorage (Legacy)

### Install

```bash
npx expo install @react-native-async-storage/async-storage
```

### Quick Pattern

```ts
import AsyncStorage from '@react-native-async-storage/async-storage';

await AsyncStorage.setItem('theme', 'dark');
const theme = await AsyncStorage.getItem('theme');
await AsyncStorage.removeItem('theme');
```

### When to pick AsyncStorage

- Joining a legacy project that already uses it
- Building a library that should not impose MMKV on consumers
- TanStack Query offline persister default

### When NOT to pick AsyncStorage

- New projects — MMKV is strictly better
- Synchronous read needed before first render
- Storing > ~100 KB

### Common Pitfalls (AsyncStorage)

- **Reaching for it in 2026 for a new project** — MMKV is faster, sync, and just as easy.
- **Storing tokens** — same rule as MMKV: never. Use `expo-secure-store`.

---

## Cross-Option Notes

- **Secrets always go to `expo-secure-store`.** Even if you pick SQLite for everything else, tokens are separate.
- **You can stack two backends.** A typical project uses MMKV for KV + `expo-secure-store` for tokens. Or expo-sqlite for entities + MMKV for preferences + `expo-secure-store` for tokens.
- **Switching is feature-scoped**, not big-bang. Per-feature migration is the safe path.
- **`react-native-quick-sqlite` is deprecated** in favor of Op-SQLite (same author).
