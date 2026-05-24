# Folder Architecture

Recommended folder layout for an Expo Router app.

## Quick Pattern

```
my-app/
├── app/                           # Expo Router (routes ONLY)
│   ├── _layout.tsx                # Root layout: providers, Sentry, fonts
│   ├── (tabs)/
│   │   ├── _layout.tsx
│   │   ├── index.tsx              # Home tab
│   │   └── settings.tsx
│   ├── (auth)/
│   │   ├── _layout.tsx
│   │   ├── sign-in.tsx
│   │   └── sign-up.tsx
│   └── +not-found.tsx
├── src/                           # All non-route code
│   ├── components/                # Reusable UI (no domain logic)
│   │   ├── ui/                    # Primitives: Button, Input, Text
│   │   └── feature/               # Composed: ProductCard, FilterSheet
│   ├── features/                  # Domain modules (vertical slices)
│   │   ├── auth/
│   │   │   ├── api.ts             # Server calls (TanStack Query hooks)
│   │   │   ├── store.ts           # Zustand slice
│   │   │   ├── schema.ts          # Zod schemas
│   │   │   └── components/
│   │   └── products/
│   ├── hooks/                     # Cross-feature hooks
│   ├── lib/                       # Third-party config (sentry, posthog, mmkv)
│   ├── services/                  # API client, fetcher
│   ├── stores/                    # Cross-feature Zustand stores
│   ├── theme/                     # Design tokens, NativeWind config helpers
│   ├── types/                     # Shared TS types, library shims
│   └── utils/                     # Pure helpers (no React, no side effects)
├── assets/                        # Fonts, images, splash, icon
├── e2e/                           # Maestro flows
├── app.json                       # Expo config
├── babel.config.js
├── eas.json
├── global.css                     # NativeWind
├── metro.config.js
├── tailwind.config.js
└── tsconfig.json
```

## Default Choice

- **`app/` holds routes only.** No business logic, no shared components. Just `_layout.tsx`, route screens, and Expo Router conventions.
- **`src/features/` is the unit of domain code.** Each feature owns its API hooks, store slice, schemas, and screens. Cross-feature shared code lives one level up.
- **`src/components/ui/`** for primitives; **`src/components/feature/`** for composed-but-still-reusable widgets. App-specific one-off components live inside the feature folder.

## When to Deviate

| Condition | Adjustment |
|---|---|
| Existing repo uses a different structure | Match it. Do not introduce a second convention. |
| Monorepo with shared UI package | `src/components/ui/` moves to `packages/ui/`. Everything else stays. |
| Tiny app (<10 screens) | Skip `src/features/`; put everything in `src/`. |
| Server-driven UI app | Add `src/sdui/` for layout schemas and renderers. |

## Deep Dive

### Why `app/` holds only routes

Expo Router treats every file in `app/` as a route. Putting a shared component there means:

- It accidentally becomes a navigable URL.
- Hot reload behavior is route-scoped and confuses non-route files.
- It tangles routing concerns with rendering concerns.

Routes are thin: they read params, call a feature hook, render a feature component.

```tsx
// app/(tabs)/index.tsx — GOOD
import { ProductList } from '@/features/products/components/ProductList';

export default function HomeScreen() {
  return <ProductList />;
}
```

```tsx
// app/(tabs)/index.tsx — BAD (logic in route)
export default function HomeScreen() {
  const { data, isLoading } = useQuery(...);
  // ... 80 lines of UI ...
}
```

### Why vertical-slice features

A feature folder owns its full stack:

```
src/features/products/
├── api.ts              # useProductsQuery, useCreateProductMutation
├── store.ts            # useProductFilterStore
├── schema.ts           # ProductSchema (Zod)
├── components/
│   ├── ProductList.tsx
│   ├── ProductCard.tsx
│   └── ProductFilterSheet.tsx
└── types.ts            # Product = z.infer<typeof ProductSchema>
```

Moving / deleting a feature is one `rm -rf`. Cross-feature dependencies go through `src/` root folders (`hooks/`, `services/`, `stores/`).

### The `lib/` vs `services/` vs `utils/` split

| Folder | Contents | Example |
|---|---|---|
| `lib/` | Third-party SDK initialization, singletons | `lib/sentry.ts`, `lib/mmkv.ts`, `lib/posthog.ts` |
| `services/` | Our code that talks to external systems | `services/apiClient.ts`, `services/imageUpload.ts` |
| `utils/` | Pure functions, no I/O, no React | `utils/formatCurrency.ts`, `utils/groupBy.ts` |

If a file imports from React, it does not belong in `utils/`.

### Path-alias examples

With the `@/*` → `src/*` alias from [typescript-config.md](typescript-config.md):

```ts
import { Button } from '@/components/ui/Button';
import { useProductsQuery } from '@/features/products/api';
import { mmkv } from '@/lib/mmkv';
import { formatCurrency } from '@/utils/formatCurrency';
```

Never `import { Button } from '../../../components/ui/Button'`.

## Common Pitfalls

- **Putting shared components in `app/`** — turns them into routes accidentally.
- **One giant `components/` folder** — at >30 files it becomes unsearchable. Split by `ui/` vs `feature/`.
- **Cross-feature imports** — `features/products/` importing from `features/cart/` couples them forever. Lift the shared code to `src/hooks/` or `src/stores/`.
- **Putting Zustand stores in `app/`** — they will be re-instantiated on every route mount.
