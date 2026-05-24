# TypeScript Config

Strict TypeScript with path aliases for new Expo projects.

## Quick Config

`tsconfig.json`:

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "exactOptionalPropertyTypes": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["**/*.ts", "**/*.tsx", ".expo/types/**/*.ts", "expo-env.d.ts"]
}
```

`babel.config.js` — add the matching resolver so runtime imports resolve:

```js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: [
      ['module-resolver', { root: ['./src'], alias: { '@': './src' } }],
      'react-native-reanimated/plugin', // MUST be last
    ],
  };
};
```

Install the resolver:

```bash
npm i -D babel-plugin-module-resolver
```

## Default Choice

- **`strict: true`** — non-negotiable. Catches the majority of foot-guns at compile time.
- **`noUncheckedIndexedAccess`** — forces handling of `undefined` on array/object lookups. Critical in mobile where API responses are untrusted.
- **`@/*` alias to `./src/*`** — single alias, no deep `../../../`.

## When to Deviate

| Condition | Adjustment |
|---|---|
| Joining a project that already uses different aliases | Match the existing convention; do not introduce a second one. |
| Library you depend on ships broken types | Add a typed shim in `src/types/`; never disable strict mode globally. |
| Codegen artifacts (e.g. GraphQL) tripping `noUnusedLocals` | Exclude the generated path in `tsconfig.json`, do not relax the rule. |

## Deep Dive

### Why these flags

| Flag | What it catches |
|---|---|
| `strict` | The umbrella — turns on `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `alwaysStrict` |
| `noUncheckedIndexedAccess` | `arr[i]` becomes `T \| undefined`. Prevents the #1 React Native crash class: indexing into an API array that's actually empty. |
| `noImplicitOverride` | Forces `override` keyword on subclass methods. Tiny win, but free. |
| `exactOptionalPropertyTypes` | `{ foo?: string }` no longer accepts `{ foo: undefined }`. Catches accidental explicit-undefined. |

### Path alias rationale

Use **one** alias (`@/*`), not many (`@components/*`, `@hooks/*`, etc.). Many aliases means:

- More config to maintain
- Harder for new contributors to learn
- Some tools (Metro, Jest) need each alias mirrored

A single root-level alias plus a clean folder structure (see [folder-architecture.md](folder-architecture.md)) gives the same ergonomics with one config line.

### Verifying the alias resolves at runtime

```bash
# In a fresh app, create src/test.ts that exports a constant
# Import it in app/_layout.tsx as: import { x } from '@/test';
npx expo start --clear
```

If Metro errors with `Unable to resolve module @/test`, the Babel resolver is misconfigured. Verify the plugin order and the `root` path.

### Jest also needs the alias

In `jest.config.js`:

```js
module.exports = {
  preset: 'jest-expo',
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
};
```

Without this, tests fail with module-resolution errors.

## Common Pitfalls

- **Reanimated plugin not last** — silent worklet failures. The error surfaces as "Reanimated failed to create a worklet."
- **Babel cache stale** — after editing `babel.config.js`, always restart Metro with `--clear`.
- **Adding more aliases later** — they compound. Resist; restructure folders instead.
- **Disabling a strict flag to silence one error** — fix the code or shim the type. Never the flag.
