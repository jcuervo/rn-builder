# Maestro E2E Setup

## Quick Command

Install Maestro CLI (one-time, host machine):

```bash
curl -Ls "https://get.maestro.mobile.dev" | bash
maestro --version
```

Create `e2e/sign-in.yaml`:

```yaml
appId: com.example.myapp
---
- launchApp:
    clearState: true
- assertVisible: "Sign in"
- tapOn:
    id: "email"
- inputText: "user@example.com"
- tapOn:
    id: "password"
- inputText: "longenough"
- tapOn: "Sign in"
- assertVisible: "Welcome"
```

Run against a booted iOS simulator or Android emulator:

```bash
maestro test e2e/sign-in.yaml
```

Run the whole suite:

```bash
maestro test e2e/
```

## Default Choice

**Maestro** for new projects. Reasons:

- YAML flows — no programming environment to maintain.
- No native build step — runs against the existing dev build or release build.
- Cloud runs available (`maestro cloud`) without setting up your own farm.
- Cross-platform — the same flow works on iOS and Android.

## When to Deviate

| Condition | Use this instead |
|---|---|
| Existing project standardized on Detox | Stay on Detox. Migration is a separate project. |
| Need to interact with a native modal that has no accessibility hook | Detox (it can drive native UI directly). |
| Need device-farm parallelism beyond Maestro Cloud's limits | BrowserStack, Sauce Labs, or Firebase Test Lab. |

## Deep Dive

### Element selection

Selectors, in order of preference:

```yaml
- tapOn:
    id: "submit-button"          # testID prop in RN
- tapOn: "Sign in"               # visible text
- tapOn:
    text: "Sign in"
    index: 1                     # disambiguate duplicates
```

Add `testID` to interactive elements in components:

```tsx
<Pressable testID="submit-button" accessibilityRole="button">
  <Text>Sign in</Text>
</Pressable>
```

Use the same `testID` value in the Maestro flow and the component.

### Auth setup

Wrap each test in a clean state:

```yaml
appId: com.example.myapp
---
- launchApp:
    clearState: true        # wipes app data, fresh auth state
    arguments:
      maestroMode: true     # flag your app to skip animations, use test backend
```

Read `process.env.EXPO_PUBLIC_MAESTRO_MODE` in the app and:

- Disable splash/intro animations
- Point at a test backend or use MSW-style mocks
- Pre-seed any deterministic state

### Flows that share setup

`e2e/auth/sign-in-then.yaml`:

```yaml
appId: com.example.myapp
---
- runFlow: ./sign-in.yaml
- tapOn: "Profile"
- assertVisible: "Welcome, Test User"
```

Use `runFlow` to compose. Don't duplicate sign-in across every test.

### Test data

Best path: a "Maestro mode" in the app that swaps the API base URL to a deterministic test server (Mock Service Worker, a staging environment with seeded data, or a local Node process).

Worst path: hitting production. Don't.

### Local iOS run

```bash
# Boot a simulator
xcrun simctl boot "iPhone 15"

# Install the dev build
npx expo run:ios

# Run Maestro
maestro test e2e/sign-in.yaml
```

### Local Android run

```bash
# Boot an emulator
emulator -avd Pixel_8_API_34 &

# Install the dev build
npx expo run:android

# Run Maestro
maestro test e2e/sign-in.yaml
```

### Maestro Cloud

```bash
maestro cloud build/ios/MyApp.app e2e/
maestro cloud build/android/MyApp.apk e2e/
```

Pass an `EAS Build` artifact directly — see `../rn-release-eas/SKILL.md` for build commands.

### Coverage scope

E2E covers golden paths only:

- Sign in → home
- Sign up → first-run experience
- Primary CTA flow (checkout, send message, create entity, etc.)
- Sign out → returns to sign-in

Edge cases live in component tests, not E2E.

## Common Pitfalls

- **No `testID` on critical buttons** — Maestro falls back to text matching, which breaks when copy changes.
- **`launchApp` without `clearState`** — flows depend on the previous test's state and flake randomly.
- **Hitting production from a CI test** — pollutes analytics, risks data corruption. Use a test backend.
- **Long sleeps** — `waitFor:` and `assertVisible:` are smarter than `wait: 5000`. Use them.
- **Maestro mode flag not honored in the app** — animations still play, tests time out. Verify the flag is read in `_layout.tsx`.
- **One giant flow** — break into small flows + `runFlow` composition. Easier to debug.
