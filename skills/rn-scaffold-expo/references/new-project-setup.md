# New Project Setup — Menu Orchestrator

This is the entry point for a brand-new Expo app. It does **not** install a stack — it presents the menus, collects picks, then dispatches to each per-concern reference for the actual install + wiring.

## The Orchestration Flow

```
1. Create the project shell           (no picks needed)
2. Apply TypeScript strict             (no menu — fixed)
3. Apply folder architecture           (no menu — fixed)
4. Present menus for required concerns (3 AskUserQuestion calls)
5. Install picks via npx expo install
6. Wire each pick using its reference file
7. Smoke test
8. Record picks in STACK.md
```

## Step 1 — Project shell

```bash
# Verify environment
node --version
npx expo --version

# Create the project (TypeScript template, Expo Router preset)
npx create-expo-app@latest my-app --template default
cd my-app
```

`create-expo-app` ships TypeScript (non-strict), Expo Router skeleton, ESLint with `eslint-config-expo`, and `.gitignore` that excludes `ios/`/`android/`. We tighten TypeScript next.

## Step 2 — TypeScript strict (no menu)

Apply [typescript-config.md](typescript-config.md) verbatim. Strict mode is non-negotiable.

## Step 3 — Folder architecture (no menu)

Apply [folder-architecture.md](folder-architecture.md). Create `src/` with the canonical layout.

## Step 4 — Present menus

The agent uses `AskUserQuestion` to collect picks. Group into three batches (AskUserQuestion has a 4-question max per call):

### Batch 1 — Foundations

Read these files first to know what options to surface:

- [stack-navigation.md](stack-navigation.md)
- [stack-state.md](stack-state.md)
- [stack-data.md](stack-data.md)
- [stack-styling.md](stack-styling.md)

Then call `AskUserQuestion` with one question per concern. Each option must match the curated menu in the reference file. Mark the recommended option with "(Recommended)" suffix.

### Batch 2 — Data & UX

- [stack-storage.md](stack-storage.md)
- [stack-forms.md](stack-forms.md) — skip if no forms in scope
- [stack-lists.md](stack-lists.md) — skip if no lists in scope
- [stack-animations.md](stack-animations.md) — skip if no custom animations in scope

### Batch 3 — Cross-cutting

- [stack-auth.md](stack-auth.md) — skip if no user accounts
- [stack-observability.md](stack-observability.md)

If you only have one or two questions in a batch, that's fine — don't pad.

## Step 5 — Install picks

Once all menus are answered, compose the install command from each pick's "Install" section. Example for `Expo Router + Zustand + TanStack Query + NativeWind + MMKV + Clerk + Sentry + PostHog`:

```bash
npx expo install \
  zustand \
  @tanstack/react-query \
  nativewind tailwindcss \
  react-native-mmkv react-native-nitro-modules expo-secure-store \
  @shopify/flash-list \
  react-native-reanimated react-native-worklets react-native-gesture-handler \
  react-hook-form zod @hookform/resolvers \
  @clerk/expo expo-web-browser \
  @sentry/react-native posthog-react-native

npm i -D prettier eslint-config-expo @types/react babel-plugin-module-resolver
```

Note the peer-dep additions vs the legacy install string: `react-native-nitro-modules` (required by MMKV v4 and Unistyles 3) and `react-native-worklets` (required by Reanimated 4). Omitting either causes the native build to fail or silently fall back to an older runtime.

For a different combination, swap the picked packages. Never install packages from concerns whose menu was skipped.

`npx expo install` (not `npm install`) is mandatory for anything with a native side — it pins versions compatible with the current Expo SDK.

## Step 6 — Wire each pick

For each pick, read the matching section of the reference file and follow its "Quick Pattern" + "Deep Dive". Order matters:

1. **Navigation** — root `_layout.tsx` (providers go here)
2. **Server data** — QueryClient in root `_layout.tsx`
3. **Styling** — `global.css`, `tailwind.config.js`, Babel preset, metro plugin
4. **Storage** — `src/lib/mmkv.ts` (or chosen alt), `src/lib/secureStore.ts`
5. **State** — `src/features/*/store.ts` skeletons; persist with the storage pick
6. **Observability** — Sentry/PostHog init in root `_layout.tsx`
7. **Auth** — provider wrapping the stack, gated route layouts
8. **Forms** — install only; per-form components added with feature work
9. **Lists** — install only; per-list usage added with feature work
10. **Animations** — Reanimated Babel plugin (last in plugins array), GestureHandlerRootView in root

Some picks have hard dependencies on others (e.g., Reanimated's Babel plugin must be last in `babel.config.js`; NativeWind requires `react-native-reanimated`). The per-concern reference flags these in its "Common Pitfalls" section.

## Step 7 — Smoke test

```bash
npx tsc --noEmit          # type-check
npx expo lint             # lint
npx expo start --clear    # Metro
# In Metro: press 'i' for iOS, 'a' for Android. Confirm home route renders.
```

All four must pass.

## Step 8 — Record picks

Create `STACK.md` at the project root:

```markdown
# Stack Picks

| Concern | Pick | Reference |
|---|---|---|
| Navigation | Expo Router | [stack-navigation.md] |
| State | Zustand | [stack-state.md] |
| Server data | TanStack Query v5 | [stack-data.md] |
| Styling | NativeWind v4 | [stack-styling.md] |
| Storage | MMKV + expo-secure-store | [stack-storage.md] |
| Forms | React Hook Form + Zod | [stack-forms.md] |
| Lists | FlashList v2 | [stack-lists.md] |
| Animations | Reanimated 4 + Gesture Handler | [stack-animations.md] |
| Auth | Clerk Expo | [stack-auth.md] |
| Observability | Sentry + PostHog | [stack-observability.md] |

_Decided on YYYY-MM-DD. Switching any of these later is a deliberate migration, not a refactor._
```

This makes future agent runs (and future humans) read the existing picks instead of re-asking.

## When to Deviate from Expo

Bare React Native (not Expo) is a fallback, not a peer:

| Condition | Use bare RN |
|---|---|
| Brownfield (RN inside an existing native iOS/Android app) | Yes — use `@callstack/react-native-brownfield`. Don't `create-expo-app`. |
| Native dependency that cannot be expressed as a config plugin | Yes — but first verify no config plugin exists in the ecosystem. |
| Enterprise mandate against Expo | Yes, regrettably. |
| Wanting "more control" with no concrete blocker | **No.** Expo gives the same control through config plugins. |

For bare RN paths, this skill's menus still apply — the same picks work, you just skip `npx expo install` in favor of `npm install` + manual pod install.

## Common Pitfalls

- **Skipping menus to "be helpful"** — the user wanted to be asked. If they truly want defaults, they'll say "pick for me" and you implement the recommended option for each.
- **Inventing options not in the reference file** — the curated list is the contract. Add a new option to the reference file in a separate task before offering it.
- **Forgetting to record picks** — STACK.md prevents the next agent run from re-asking.
- **Installing packages from skipped menus** — bloats the dependency tree.
- **`npm install` for packages with native code** — always `npx expo install` for Expo SDK compatibility.
- **First `expo start` without `--clear`** — Metro caches stale config; clear it after install.
