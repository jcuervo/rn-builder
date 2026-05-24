# Jest + React Native Testing Library Setup

## Quick Command

```bash
npm i -D jest jest-expo @react-native/jest-preset @testing-library/react-native @testing-library/jest-native
```

`@react-native/jest-preset` is required on RN 0.85+ — the preset was extracted out of `react-native` core. `jest-expo` depends on it transitively, but installing it explicitly avoids hoisting bugs in monorepos and makes the dependency intent obvious.

`package.json`:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:ci": "jest --ci --coverage --maxWorkers=2"
  },
  "jest": {
    "preset": "jest-expo",
    "setupFilesAfterEach": ["<rootDir>/jest.setup.ts"],
    "moduleNameMapper": {
      "^@/(.*)$": "<rootDir>/src/$1"
    },
    "transformIgnorePatterns": [
      "node_modules/(?!((jest-)?react-native|@react-native(-community)?|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg|@shopify/flash-list|nativewind|react-native-css-interop))"
    ],
    "collectCoverageFrom": [
      "src/**/*.{ts,tsx}",
      "!src/**/*.d.ts",
      "!src/**/__mocks__/**"
    ]
  }
}
```

`jest.setup.ts`:

```ts
import '@testing-library/jest-native/extend-expect';

// Silence noisy logs in CI
global.console.warn = jest.fn();
```

Smoke test — `src/utils/__tests__/formatCurrency.test.ts`:

```ts
import { formatCurrency } from '../formatCurrency';

describe('formatCurrency', () => {
  it('formats USD cents to dollar string', () => {
    expect(formatCurrency(1099, 'USD')).toBe('$10.99');
  });
});
```

Run:

```bash
npx jest
```

## Default Choice

- **`jest-expo` preset** — Expo-tested transformer config; do not roll your own.
- **`@react-native/jest-preset`** — required devDep on RN 0.85+ (extracted from `react-native` core). Tests silently fail to run without it on bare RN setups; on Expo, `jest-expo` pulls it in but declaring it explicitly is safer.
- **`@testing-library/react-native` v13+** — first-class accessibility queries. Note: v13 + React 19 has partial async-render support; bump to v14 once stable.
- **`@testing-library/jest-native`** — matchers (`toBeVisible`, `toHaveTextContent`, etc.).

## When to Deviate

| Condition | Adjustment |
|---|---|
| Bare RN (no Expo) | Use `@react-native/babel-preset` and the `react-native` jest preset instead. |
| Monorepo | Hoist `jest` and `jest-expo` to the root; share config via `jest.config.js`. |

## Deep Dive

### Path aliases in Jest

`moduleNameMapper` must mirror `tsconfig.json`'s `paths`. Forget one, get cryptic module resolution errors.

```json
"moduleNameMapper": {
  "^@/(.*)$": "<rootDir>/src/$1"
}
```

### `transformIgnorePatterns` — why so long

By default, Jest ignores `node_modules/`. But RN and Expo packages ship untranspiled ES modules. Each library that ships ESM must be allow-listed back in. The list above is the working baseline; add packages as `SyntaxError: Unexpected token` errors appear.

### File location convention

Co-locate tests with source:

```
src/utils/formatCurrency.ts
src/utils/__tests__/formatCurrency.test.ts
```

Or use `.test.ts` suffix in the same folder. Pick one and stick to it.

### Coverage that means something

Don't chase 100%. Focus coverage on:

- **`src/utils/`** — pure functions, easy and valuable.
- **`src/features/*/api.ts`** — query/mutation hooks, error paths.
- **`src/features/*/schema.ts`** — Zod schemas with fixture payloads.
- **`src/features/*/store.ts`** — Zustand state transitions.

Skip components for line coverage; cover them with component tests (which don't move the line metric much).

### Running fast

```bash
npx jest --watch              # interactive
npx jest path/to/file.test.ts # one file
npx jest -t "formats USD"     # by test name
npx jest --bail               # stop at first failure
```

In CI: `--maxWorkers=2` keeps memory in check on small runners.

## Common Pitfalls

- **Forgetting `transformIgnorePatterns` allowlist** — new package = `SyntaxError`. Add to the list.
- **`moduleNameMapper` out of sync with `tsconfig.json`** — silent module-not-found in tests.
- **Mocking too much** — if every test starts with `jest.mock(...)` for 10 modules, the test isn't testing real behavior. Refactor or test at a higher level.
- **Snapshot tests on RN components** — snapshots include style props, platform branches, and break on every Expo SDK bump. Avoid.
- **No `setupFilesAfterEach`** — `@testing-library/jest-native` matchers don't load. Tests fail on `toBeVisible()`.
