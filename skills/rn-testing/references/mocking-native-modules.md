# Mocking Native Modules

Any module that ships native code (Swift, Kotlin, C++) does not work in Jest's Node environment. Mock it.

## Quick Pattern

`__mocks__/expo-secure-store.ts`:

```ts
const store = new Map<string, string>();

export const getItemAsync = jest.fn(async (k: string) => store.get(k) ?? null);
export const setItemAsync = jest.fn(async (k: string, v: string) => {
  store.set(k, v);
});
export const deleteItemAsync = jest.fn(async (k: string) => {
  store.delete(k);
});
export const WHEN_UNLOCKED_THIS_DEVICE_ONLY = 'WHEN_UNLOCKED_THIS_DEVICE_ONLY';
```

Auto-mocked because of the `__mocks__/` folder convention. If you place mocks elsewhere, opt-in per test:

```ts
jest.mock('expo-secure-store', () => require('./mocks/expo-secure-store'));
```

## Default Choice

For every native module the app uses, ship a mock that:

1. **Implements the real API surface** (same exports, same signatures).
2. **Has minimal behavior** — usually an in-memory `Map`.
3. **Lives in `__mocks__/<package>.ts`** at the project root or in `src/test/mocks/`.

Mock once per package, reuse across tests.

## Modules That Need Mocking

| Package | Why | Mock complexity |
|---|---|---|
| `expo-secure-store` | iOS Keychain / Android Keystore | Trivial — `Map` |
| `react-native-mmkv` | C++ JSI module | Trivial — `Map` |
| `expo-haptics` | Native haptics | Stub — `jest.fn()` |
| `expo-local-authentication` | Biometrics | Stub returning `{ success: true }` by default |
| `@sentry/react-native` | Native crash handler | Stub all top-level exports |
| `posthog-react-native` | Async storage + native lifecycle | Stub `capture`, `identify`, `reset` |
| `react-native-reanimated` | Worklet runtime | Use the official `react-native-reanimated/mock` |
| `react-native-gesture-handler` | Native gesture system | Use `react-native-gesture-handler/jestSetup` |
| `@clerk/expo` | Auth, native sessions | Stub `useAuth`, `useSignIn`, etc. |
| `@supabase/supabase-js` | Network + auth | Use MSW for HTTP; stub auth on the client object |

## Quick Pattern — Reanimated

`jest.setup.ts`:

```ts
import 'react-native-gesture-handler/jestSetup';

jest.mock('react-native-reanimated', () => require('react-native-reanimated/mock'));

// Silence Reanimated's warning about a missing native module
global.__reanimatedWorkletInit = jest.fn();
```

## Quick Pattern — MMKV

`__mocks__/react-native-mmkv.ts`:

```ts
class MMKVMock {
  private store = new Map<string, string | number | boolean>();
  set = jest.fn((k: string, v: string | number | boolean) => this.store.set(k, v));
  getString = jest.fn((k: string) => this.store.get(k) as string | undefined);
  getNumber = jest.fn((k: string) => this.store.get(k) as number | undefined);
  getBoolean = jest.fn((k: string) => this.store.get(k) as boolean | undefined);
  delete = jest.fn((k: string) => this.store.delete(k));
  clearAll = jest.fn(() => this.store.clear());
  getAllKeys = jest.fn(() => Array.from(this.store.keys()));
}

export const MMKV = MMKVMock;
export const useMMKVString = jest.fn();
export const useMMKVNumber = jest.fn();
export const useMMKVBoolean = jest.fn();
```

## Quick Pattern — Sentry

`__mocks__/@sentry/react-native.ts`:

```ts
export const init = jest.fn();
export const wrap = <T>(component: T): T => component;
export const captureException = jest.fn();
export const captureMessage = jest.fn();
export const addBreadcrumb = jest.fn();
export const setUser = jest.fn();
export const setTag = jest.fn();
export const reactNativeTracingIntegration = jest.fn(() => ({}));
```

## Deep Dive

### Where mocks live

Two acceptable layouts:

**Convention-based (`__mocks__/` adjacent to `node_modules`)**:

```
project-root/
├── __mocks__/
│   ├── expo-secure-store.ts
│   └── react-native-mmkv.ts
```

Auto-mocked. Cleanest.

**Explicit (`src/test/mocks/`)**:

```
src/test/mocks/expo-secure-store.ts

// In jest.setup.ts:
jest.mock('expo-secure-store', () => require('./test/mocks/expo-secure-store'));
```

Use when monorepo conventions or other tooling fight the `__mocks__/` convention.

### Resetting state between tests

```ts
import { mmkv } from '@/lib/mmkv';
import * as SecureStore from 'expo-secure-store';

beforeEach(() => {
  mmkv.clearAll();
  (SecureStore.getItemAsync as jest.Mock).mockReset();
});
```

The in-memory `Map`s persist across tests if you don't reset them. Bake a global reset into `jest.setup.ts` for shared mocks.

### MSW for HTTP

Don't mock `fetch` or `axios` directly. Use MSW:

```ts
// src/test/msw/server.ts
import { setupServer } from 'msw/node';
import { rest } from 'msw';

export const server = setupServer(
  rest.get('/products', (_, res, ctx) => res(ctx.json([]))),
);

// jest.setup.ts
import { server } from './test/msw/server';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

Same handlers work for Storybook and Maestro setups.

## Common Pitfalls

- **Missing one export** — `TypeError: X is not a function` in the test. The mock must implement the full API surface, even if methods are stubs.
- **Native module updates add a new method** — tests pass locally, CI fails. Pin Expo SDK version and update mocks alongside.
- **Forgetting to reset state** — tests pass in isolation, fail when run together. Order-dependent flake.
- **Mocking inside the test instead of `__mocks__/`** — duplication. Hoist.
- **Mocking too aggressively** — if the test's whole behavior is mocked, it's testing nothing. Consider whether the test is at the right level.
