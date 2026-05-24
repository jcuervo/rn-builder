# EAS Update (OTA)

JS-only over-the-air updates. Ship bug fixes without a store review.

## Quick Command

```bash
npx expo install expo-updates
npx eas-cli update:configure
```

`app.json`:

```json
{
  "expo": {
    "runtimeVersion": { "policy": "appVersion" },
    "updates": {
      "url": "https://u.expo.dev/<project-id>",
      "fallbackToCacheTimeout": 0,
      "checkAutomatically": "ON_LOAD"
    }
  }
}
```

Push an update:

```bash
# Always preview first
npx eas-cli update --channel preview --message "Fix tax calc on checkout"

# Then production once verified
npx eas-cli update --channel production --message "Fix tax calc on checkout"
```

Rollback (republish a previous update as latest):

```bash
npx eas-cli update --channel production --branch <branch> --republish
```

## Default Choice

| Setting | Value | Why |
|---|---|---|
| `runtimeVersion.policy` | `"appVersion"` | Update matches binary's app version. Bumping native version invalidates old OTAs cleanly. |
| `checkAutomatically` | `"ON_LOAD"` | Check on app launch — fast, no UX impact |
| `fallbackToCacheTimeout` | `0` | Don't block launch on update download |
| Channel naming | `production`, `preview`, `staging` | Matches build profiles |

## What CAN ship via OTA

- JavaScript code changes
- Static assets in JS-bundled paths (images imported via `require`)
- Updated env vars referenced through `expo-constants` extras

## What CANNOT ship via OTA

- Native module additions / removals
- Native code changes (anything in `ios/` or `android/` post-prebuild)
- Permission additions (`Info.plist`, `AndroidManifest.xml`)
- Config plugin changes that alter native config
- Expo SDK upgrade
- New native dependencies

If you change any of the above, the OTA will install but the runtime version mismatch will keep users on the old bundle, or worse — crash. Bump the binary instead.

## When to Deviate

| Condition | Adjustment |
|---|---|
| Self-hosted update server | Set `updates.url` to your own server; implement the Expo Updates protocol |
| Critical compliance environment | Disable OTA (`expo-updates` removed) — every change goes through store review |
| Single-environment app (no preview channel) | One `production` channel only |

## Deep Dive

### Runtime version policies

| Policy | Behavior | When to use |
|---|---|---|
| `"appVersion"` | Tied to `version` in `app.json` (e.g., `1.2.3`) | **Default**. Bumping the marketing version invalidates old OTAs cleanly. |
| `"nativeVersion"` | Tied to `version` + `buildNumber`/`versionCode` | If every native build is its own runtime |
| `"sdkVersion"` | Tied to Expo SDK version | Rare; allows OTAs across multiple app versions |
| Fixed string | e.g., `"runtimeVersion": "1"` | Manual control |

`"appVersion"` is right for ~95% of projects.

### Channel + branch mental model

```
channel "production"  ←  branch "release-1.2"  ←  update history
                       └─ branch "hotfix-1.2"  ←  update history
```

- **Channel**: subscribed by a binary based on build profile.
- **Branch**: a sequence of updates. Multiple branches can target one channel; the latest update on each branch wins.

You don't usually need multiple branches per channel until you're rolling back or A/B-testing.

### Rollback strategies

**Republish a known-good update:**

```bash
npx eas-cli update:list --channel production
# Find a known-good update ID, then:
npx eas-cli update:republish --group <group-id>
```

**Roll back by pushing a fresh build of the prior commit:**

```bash
git checkout <prior-sha>
npx eas-cli update --channel production --message "Rollback to <sha>"
```

**Kill switch:**

```bash
npx eas-cli channel:edit production --branch rollback-branch
```

Where `rollback-branch` contains a stable last-known-good update.

### Verifying users got the update

In code, log the running update ID on launch:

```ts
import * as Updates from 'expo-updates';

console.log('Update ID:', Updates.updateId);
console.log('Channel:', Updates.channel);
console.log('Runtime version:', Updates.runtimeVersion);
```

Wire to Sentry / PostHog as a tag so you can correlate crashes with update versions:

```ts
Sentry.setTag('update_id', Updates.updateId ?? 'embedded');
```

### Force-update flow

When you must require users to update (security fix, breaking change):

```ts
import * as Updates from 'expo-updates';

const update = await Updates.checkForUpdateAsync();
if (update.isAvailable) {
  await Updates.fetchUpdateAsync();
  await Updates.reloadAsync();   // restarts app with new bundle
}
```

Show a loading state while fetching. Don't reload mid-interaction.

### Update size

Keep bundle deltas reasonable. EAS Update sends diffs, but a 5MB asset import will still ship 5MB to every user. Profile bundle size after major changes — see Callstack's `bundle-analyze-js.md` reference.

## Common Pitfalls

- **OTA includes a native change** — silently no-ops or crashes. Always rebuild the binary if you touched `app.json` plugins, native deps, or permissions.
- **Wrong channel for the build** — pushing to `production` while the binary subscribes to `preview` ships nothing. Verify with `eas channel:view production`.
- **No rollback plan** — every OTA needs a known-good update ID to republish if something goes wrong.
- **`runtimeVersion: "1.0.0"` hard-coded** — every binary version is the same runtime, so a future native change still ships an OTA to old binaries. Use `policy: "appVersion"`.
- **Pushing OTAs from a dirty working tree** — what's deployed doesn't match git. CI should refuse.
- **No update verification in app** — users on stale bundles silently. Log `Updates.updateId` to your observability tool.
