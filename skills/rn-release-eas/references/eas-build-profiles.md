# EAS Build Profiles

## Quick Config

```bash
npm i -D eas-cli
npx eas-cli login
npx eas-cli build:configure
```

`eas.json`:

```json
{
  "cli": {
    "version": ">= 13.0.0",
    "appVersionSource": "remote"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "ios": { "simulator": true },
      "channel": "development"
    },
    "preview": {
      "distribution": "internal",
      "ios": { "simulator": false },
      "android": { "buildType": "apk" },
      "channel": "preview",
      "env": {
        "EXPO_PUBLIC_API_URL": "https://staging.api.example.com"
      }
    },
    "production": {
      "autoIncrement": true,
      "channel": "production",
      "env": {
        "EXPO_PUBLIC_API_URL": "https://api.example.com"
      }
    }
  },
  "submit": {
    "production": {
      "ios": {
        "appleId": "ci@example.com",
        "ascAppId": "0000000000",
        "appleTeamId": "ABCDE12345"
      },
      "android": {
        "serviceAccountKeyPath": "./secrets/play-service-account.json",
        "track": "internal"
      }
    }
  }
}
```

Commands:

```bash
# Dev client build (one-time per native dependency change)
npx eas-cli build --profile development --platform all

# Preview build for QA
npx eas-cli build --profile preview --platform all

# Production build (also use --auto-submit to chain into Submit)
npx eas-cli build --profile production --platform all
npx eas-cli build --profile production --platform all --auto-submit
```

## Default Choice

| Profile | `distribution` | iOS target | Android format | Purpose |
|---|---|---|---|---|
| `development` | `internal` | simulator + device | APK | Daily dev with `expo-dev-client` |
| `preview` | `internal` | device only | APK | TestFlight internal + Play Internal Testing |
| `production` | (default) | device | AAB | Store submission |

`appVersionSource: "remote"` lets EAS auto-increment `buildNumber` and `versionCode`. Marketing version (`version` in `app.json`) is still manual — bump it in a commit before the release.

## When to Deviate

| Condition | Adjustment |
|---|---|
| Enterprise distribution (no public store) | Add an `enterprise` profile with `distribution: "internal"` and ad-hoc provisioning |
| Multiple environments (staging / canary / prod) | Add per-env profiles with distinct `channel` and `env` |
| Bare RN | EAS Build still works, but `prebuild` is skipped — native dirs are committed |

## Deep Dive

### Channels vs profiles

- **Build profile** = how the binary is built (config, env, distribution).
- **Channel** = which OTA updates the binary receives.

A `preview` build with `channel: "preview"` only receives `eas update --channel preview` pushes. A production build receives only `production` updates. Channels protect production users from staging updates.

### Env vars at build time

```json
"env": {
  "EXPO_PUBLIC_API_URL": "https://api.example.com",
  "EXPO_PUBLIC_SENTRY_DSN": "https://...@sentry.io/..."
}
```

`EXPO_PUBLIC_*` vars are inlined into the JS bundle and visible to anyone who downloads the app. Use EAS Secrets (`eas secret:create`) for actual secrets — those are exposed only during the build, not in the bundle.

```bash
npx eas-cli secret:create --scope project --name SENTRY_AUTH_TOKEN --value <token>
```

### `autoIncrement` semantics

| Setting | Behavior |
|---|---|
| `autoIncrement: true` | Bumps `buildNumber` (iOS) and `versionCode` (Android) on every build |
| `autoIncrement: "version"` | Bumps the marketing version too (rare; usually you want manual control) |
| `appVersionSource: "remote"` | Source of truth is EAS, not `app.json` — preferred |

### Local builds

```bash
npx eas-cli build --profile preview --platform ios --local
```

Builds on the local machine. Faster iteration, useful for debugging build failures. Requires Xcode (iOS) or Android SDK (Android) locally.

### Resource class (cheaper / faster builds)

```json
"production": {
  "resourceClass": "m-medium"
}
```

| Class | When |
|---|---|
| `default` | Most projects |
| `m-medium` (iOS) / `medium` (Android) | Faster, costs more |
| `large` | Heavy projects with C++ compilation |

Default is fine until builds exceed 15 minutes.

### Build hooks

`eas-hooks/post-install.sh` runs after `npm install`:

```bash
#!/usr/bin/env bash
set -e
npx tsc --noEmit
```

Catches type errors before the long native build step.

Reference in `eas.json`:

```json
"production": {
  "prebuildCommand": "expo prebuild --clean",
  "node": "20.11.0"
}
```

## Common Pitfalls

- **Wrong channel mapping** — preview build subscribed to production channel = staging code shipped to users. Always verify with `eas channel:view`.
- **Forgetting `--auto-submit`** — build succeeds, then sits in the queue until manually submitted.
- **`EXPO_PUBLIC_*` for real secrets** — they end up in the bundle. Use EAS Secrets.
- **No `appVersionSource: "remote"`** — manual `buildNumber` management, conflicts on parallel branches.
- **Building production from a dirty working tree** — version mismatches and Sentry source map drift. CI should refuse.
- **`developmentClient: true` on a production profile** — ships a dev menu and React DevTools hooks to users.
