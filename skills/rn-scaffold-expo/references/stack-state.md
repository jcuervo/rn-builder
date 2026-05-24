# Stack: Client State

## Overview

Client state = state that lives in JavaScript across multiple components and is not server data. (Server data goes in [stack-data.md](stack-data.md).) Auth status, theme, last-used filters, draft forms — that's client state.

## Menu

| Option | One-line trade-off | Subpath |
|---|---|---|
| **Zustand** (Recommended) | Tiny (~1KB), selector-based, no provider, easy persist | `zustand` |
| Jotai | Atomic primitives, fine-grained reactivity, signals-like ergonomics | `jotai` |
| Redux Toolkit | Full Redux ecosystem, time-travel debugging, opinionated patterns | `@reduxjs/toolkit` + `react-redux` |
| Legend State | Signal-based, fine-grained re-renders, built-in sync engine | `@legendapp/state` |

## Decision Flow

```
Tiny app, only auth + theme?
   └─ Zustand (lowest ceremony)

Heavy derived/computed state, fine-grained reactivity matters?
   ├─ Jotai (atomic, React-native idioms)
   └─ Legend State (signals, slightly newer)

Team mandates Redux or migrating from legacy Redux?
   └─ Redux Toolkit (use modern slices/RTK Query)

Building offline-first with bi-directional sync?
   └─ Legend State (sync built in) — or pair Zustand with a sync layer

When in doubt → Zustand.
```

---

## Option A — Zustand (Recommended)

### Install

```bash
npx expo install zustand
```

### Quick Pattern

```ts
// src/features/auth/store.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import { mmkvStorage } from '@/lib/mmkv';

interface AuthState {
  isSignedIn: boolean;
  userId: string | null;
  signIn: (userId: string) => void;
  signOut: () => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      isSignedIn: false,
      userId: null,
      signIn: (userId) => set({ isSignedIn: true, userId }),
      signOut: () => set({ isSignedIn: false, userId: null }),
    }),
    { name: 'auth', storage: createJSONStorage(() => mmkvStorage) },
  ),
);
```

Consume with selectors:

```tsx
const isSignedIn = useAuthStore((s) => s.isSignedIn);   // GOOD
const all = useAuthStore();                              // BAD (subscribes to everything)
```

For object selectors, use `useShallow`:

```tsx
import { useShallow } from 'zustand/react/shallow';

const { user, isSignedIn } = useAuthStore(
  useShallow((s) => ({ user: s.userId, isSignedIn: s.isSignedIn })),
);
```

### When to pick Zustand

- Default unless you have a specific reason for another option
- Small-to-medium apps
- Team values minimal API surface

### When NOT to pick Zustand

- Team mandate for Redux
- Heavy reactive computation with many derived values
- Need built-in sync/offline replication

### Deep Dive

**Slice pattern** for cross-cutting stores:

```ts
import { create } from 'zustand';

interface AppState {
  theme: 'light' | 'dark';
  setTheme: (t: 'light' | 'dark') => void;
  isOnline: boolean;
  setOnline: (b: boolean) => void;
}

export const useAppStore = create<AppState>((set) => ({
  theme: 'light',
  setTheme: (theme) => set({ theme }),
  isOnline: true,
  setOnline: (isOnline) => set({ isOnline }),
}));
```

**Subscribe outside React** (e.g., from `lib/sentry.ts`):

```ts
useAuthStore.subscribe((state, prev) => {
  if (state.isSignedIn !== prev.isSignedIn) {
    Sentry.setUser(state.isSignedIn ? { id: state.userId! } : null);
  }
});
```

### Common Pitfalls (Zustand)

- **Selecting the entire store** — re-renders on every change. Always use selectors.
- **Object selectors without `useShallow`** — new reference every render → infinite re-render.
- **Persisting server data** — duplicates TanStack Query / SWR cache. Persist only client state.
- **Storing functions in persisted state** — JSON can't serialize them; silently dropped.
- **Creating stores inside components** — re-instantiated every render. Always module-level.

---

## Option B — Jotai

### Install

```bash
npx expo install jotai
```

### Quick Pattern

```ts
// src/features/auth/atoms.ts
import { atom } from 'jotai';
import { atomWithStorage } from 'jotai/utils';
import { mmkvJotaiStorage } from '@/lib/mmkv';

export const userIdAtom = atomWithStorage<string | null>(
  'userId',
  null,
  mmkvJotaiStorage,
);

export const isSignedInAtom = atom((get) => get(userIdAtom) !== null);
```

`src/lib/mmkv.ts`:

```ts
import { MMKV } from 'react-native-mmkv';

const mmkv = new MMKV({ id: 'app' });

export const mmkvJotaiStorage = {
  getItem: <T>(key: string, initial: T): T => {
    const raw = mmkv.getString(key);
    return raw ? JSON.parse(raw) : initial;
  },
  setItem: <T>(key: string, value: T): void => {
    mmkv.set(key, JSON.stringify(value));
  },
  removeItem: (key: string): void => {
    mmkv.delete(key);
  },
};
```

Consume:

```tsx
import { useAtom, useAtomValue, useSetAtom } from 'jotai';

const [userId, setUserId] = useAtom(userIdAtom);
const isSignedIn = useAtomValue(isSignedInAtom);   // derived, no setter
const setOnly = useSetAtom(userIdAtom);            // set without reading
```

Wrap the app:

```tsx
import { Provider } from 'jotai';

<Provider>
  <Stack />
</Provider>
```

### When to pick Jotai

- Lots of small independent pieces of state with cross-dependencies
- Want derived atoms (computed values that update automatically)
- Comfortable with the atom mental model

### When NOT to pick Jotai

- Tiny app (Zustand is simpler)
- Team prefers explicit store objects
- Heavy use of middleware (Zustand has more pre-built)

### Deep Dive

**Derived atoms** are first-class:

```ts
export const filtersAtom = atom({ category: '', sort: 'newest' });
export const selectedCategoryAtom = atom((get) => get(filtersAtom).category);
```

`selectedCategoryAtom` re-renders only its consumers when `category` changes, not when `sort` changes.

**Async atoms** are also first-class:

```ts
export const userAtom = atom(async (get) => {
  const userId = get(userIdAtom);
  if (!userId) return null;
  return await fetchUser(userId);
});
```

Use with React `Suspense`. For most server data, prefer TanStack Query/SWR — async atoms are best for derived data that depends on other atoms.

### Common Pitfalls (Jotai)

- **Forgetting `<Provider>`** — atoms have global scope without it; tests share state.
- **Mixing async atoms with TanStack Query** — pick one for server data. Don't fork.
- **Atom in component body** — re-created every render, breaks identity. Always module-level.
- **Overusing atoms for ephemeral state** — `useState` is still right for local toggle state.

---

## Option C — Redux Toolkit

### Install

```bash
npx expo install @reduxjs/toolkit react-redux
```

### Quick Pattern

```ts
// src/features/auth/slice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface AuthState {
  isSignedIn: boolean;
  userId: string | null;
}

const initialState: AuthState = { isSignedIn: false, userId: null };

const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    signIn: (state, action: PayloadAction<string>) => {
      state.isSignedIn = true;
      state.userId = action.payload;
    },
    signOut: (state) => {
      state.isSignedIn = false;
      state.userId = null;
    },
  },
});

export const { signIn, signOut } = authSlice.actions;
export default authSlice.reducer;
```

`src/lib/store.ts`:

```ts
import { configureStore } from '@reduxjs/toolkit';
import auth from '@/features/auth/slice';
import { persistStore, persistReducer } from 'redux-persist';
import { combineReducers } from 'redux';
import { mmkvReduxStorage } from '@/lib/mmkv';

const rootReducer = combineReducers({ auth });

const persistedReducer = persistReducer(
  { key: 'root', storage: mmkvReduxStorage, whitelist: ['auth'] },
  rootReducer,
);

export const store = configureStore({
  reducer: persistedReducer,
  middleware: (gdm) => gdm({ serializableCheck: false }),
});
export const persistor = persistStore(store);
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

Typed hooks (`src/lib/hooks.ts`):

```ts
import { TypedUseSelectorHook, useDispatch, useSelector } from 'react-redux';
import type { AppDispatch, RootState } from './store';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

Wrap the app:

```tsx
import { Provider } from 'react-redux';
import { PersistGate } from 'redux-persist/integration/react';
import { store, persistor } from '@/lib/store';

<Provider store={store}>
  <PersistGate loading={null} persistor={persistor}>
    <Stack />
  </PersistGate>
</Provider>
```

### When to pick Redux Toolkit

- Team mandate or existing Redux investment
- Need Redux DevTools time-travel debugging
- Server data via RTK Query (alternative to TanStack Query)

### When NOT to pick Redux Toolkit

- Greenfield with no Redux requirement (Zustand gets you 95% of the value for 5% of the boilerplate)
- Small app (overkill)

### Deep Dive

RTK Query is included and good — if you pick Redux Toolkit, use RTK Query instead of TanStack Query so you don't run two cache systems. See [stack-data.md](stack-data.md).

### Common Pitfalls (Redux Toolkit)

- **Reaching for plain Redux** — always use Toolkit, never bare redux/redux-thunk.
- **Mutating state outside `createSlice`** — works inside slices (Immer) but not outside.
- **Mixing TanStack Query with Redux state for server data** — pick one. RTK Query if you're on RTK.
- **Forgetting `serializableCheck: false`** with persist — middleware warns on the persistor objects.

---

## Option D — Legend State

### Install

```bash
npx expo install @legendapp/state
```

### Quick Pattern

```ts
// src/features/auth/state.ts
import { observable } from '@legendapp/state';
import { configureSynced, synced } from '@legendapp/state/sync';
import { ObservablePersistMMKV } from '@legendapp/state/persist-plugins/mmkv';

const persistOptions = configureSynced({
  persist: { plugin: ObservablePersistMMKV },
});

export const auth$ = observable({
  isSignedIn: false,
  userId: null as string | null,
});

// Persist:
auth$.assign(persistOptions({ persist: { name: 'auth' } }));
```

Consume:

```tsx
import { use$ } from '@legendapp/state/react';
import { auth$ } from '@/features/auth/state';

function Header() {
  const isSignedIn = use$(auth$.isSignedIn);
  return <Text>{isSignedIn ? 'In' : 'Out'}</Text>;
}

// Mutate:
auth$.isSignedIn.set(true);
auth$.userId.set('user-123');
```

### When to pick Legend State

- Need fine-grained reactivity (component re-renders only when the specific observable it reads changes)
- Building offline-first with built-in sync (Supabase, Firebase, custom)
- Comfortable with signal-style mental model

### When NOT to pick Legend State

- Team unfamiliar with signals
- Need broad ecosystem of middleware/devtools (Zustand and Redux have more)
- Tiny app (overkill)

### Deep Dive

**Computed observables**:

```ts
import { computed } from '@legendapp/state';

export const displayName$ = computed(() => {
  const id = auth$.userId.get();
  return id ? `User ${id}` : 'Guest';
});
```

**Sync engine**:

Legend State includes plugins for Supabase, Firebase, Keel, and custom sync. If you're building offline-first, this is the differentiator. See `@legendapp/state/sync-plugins/*`.

### Common Pitfalls (Legend State)

- **Mixing `.get()` and `use$()` carelessly** — `.get()` outside React doesn't subscribe; `use$()` inside React does.
- **Treating it like Zustand** — the API is shaped around fine-grained reactivity; reading the whole observable defeats the purpose.
- **Running sync alongside TanStack Query** — pick one source of truth for server data.

---

## Cross-Option Notes

- All four work with persistence to MMKV (the storage pick from [stack-storage.md](stack-storage.md)).
- All four can coexist with TanStack Query for server data — except RTK and Legend State, which have integrated alternatives.
- Switching is a refactor, but feature-scoped — start with one feature and migrate over time rather than big-bang.
