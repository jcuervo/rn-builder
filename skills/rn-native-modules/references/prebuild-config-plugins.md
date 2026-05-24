# Prebuild Config Plugins

Modify native files (`Info.plist`, `AndroidManifest.xml`, `build.gradle`, Xcode project, etc.) during `expo prebuild`. The Expo-managed way to add native config without ejecting.

## When to Use

- Add a permission usage description (`NSCameraUsageDescription`) to `Info.plist`
- Add a permission to `AndroidManifest.xml`
- Add a Gradle dependency or repository
- Modify `Info.plist` keys for a third-party SDK
- Add a Swift code snippet to `AppDelegate.swift`
- Patch any other native file that prebuild generates

If a community module already ships its own config plugin (most do), use that. Only write your own when no plugin exists.

## Quick Pattern

`plugins/with-my-config.ts`:

```ts
import {
  ConfigPlugin,
  withInfoPlist,
  withAndroidManifest,
  AndroidConfig,
} from '@expo/config-plugins';

const withMyConfig: ConfigPlugin = (config) => {
  // iOS — add Info.plist key
  config = withInfoPlist(config, (cfg) => {
    cfg.modResults.NSCameraUsageDescription =
      'We use the camera to scan QR codes.';
    return cfg;
  });

  // Android — add permission
  config = withAndroidManifest(config, (cfg) => {
    AndroidConfig.Permissions.ensurePermissions(cfg.modResults, [
      'android.permission.CAMERA',
    ]);
    return cfg;
  });

  return config;
};

export default withMyConfig;
```

Reference in `app.json`:

```json
{
  "expo": {
    "plugins": [
      "./plugins/with-my-config"
    ]
  }
}
```

Apply:

```bash
npx expo prebuild --clean
```

## Default Choice

- **One plugin per concern.** A plugin that adds Stripe is separate from a plugin that configures Sentry.
- **TypeScript** — `@expo/config-plugins` ships types. Use them.
- **`--clean` after every plugin change.** Stale `ios/`/`android/` cause confusing errors.
- **Idempotent operations.** Plugins run on every prebuild; running twice should produce the same result.

## When to Deviate

| Condition | Adjustment |
|---|---|
| Already in bare RN with checked-in `ios/`/`android/` | Don't use config plugins; edit native files directly. |
| The change is a one-time addition to an existing app | Still use a plugin — it survives the next `prebuild --clean`. |

## Deep Dive

### Available `with*` hooks

| Hook | Modifies |
|---|---|
| `withInfoPlist` | `ios/<app>/Info.plist` |
| `withEntitlementsPlist` | `ios/<app>/<app>.entitlements` |
| `withAppDelegate` | `ios/<app>/AppDelegate.swift` (string-patching; brittle) |
| `withXcodeProject` | `ios/<app>.xcodeproj/project.pbxproj` |
| `withPodfile` (via `withPodfileProperties`) | `ios/Podfile`, `ios/Podfile.properties.json` |
| `withAndroidManifest` | `android/app/src/main/AndroidManifest.xml` |
| `withAppBuildGradle` | `android/app/build.gradle` (string-patching) |
| `withProjectBuildGradle` | `android/build.gradle` |
| `withSettingsGradle` | `android/settings.gradle` |
| `withGradleProperties` | `android/gradle.properties` |
| `withStringsXml` | `android/app/src/main/res/values/strings.xml` |
| `withDangerousMod` | Arbitrary file operations (last resort) |

Prefer the structured hooks. `withDangerousMod` runs a raw filesystem mutation — easy to break, hard to debug.

### Adding multiple iOS permissions

```ts
import { ConfigPlugin, withInfoPlist } from '@expo/config-plugins';

const withPermissions: ConfigPlugin<{
  camera?: string;
  microphone?: string;
  location?: string;
}> = (config, { camera, microphone, location } = {}) => {
  return withInfoPlist(config, (cfg) => {
    if (camera) cfg.modResults.NSCameraUsageDescription = camera;
    if (microphone) cfg.modResults.NSMicrophoneUsageDescription = microphone;
    if (location) cfg.modResults.NSLocationWhenInUseUsageDescription = location;
    return cfg;
  });
};

export default withPermissions;
```

Pass props via `app.json`:

```json
{
  "expo": {
    "plugins": [
      [
        "./plugins/with-permissions",
        {
          "camera": "We scan QR codes.",
          "location": "We show nearby stores."
        }
      ]
    ]
  }
}
```

### Adding Android Gradle dependencies

```ts
import { ConfigPlugin, withAppBuildGradle } from '@expo/config-plugins';

const withMyLib: ConfigPlugin = (config) => {
  return withAppBuildGradle(config, (cfg) => {
    const dep = 'implementation "com.example:my-lib:1.2.3"';
    if (!cfg.modResults.contents.includes(dep)) {
      cfg.modResults.contents = cfg.modResults.contents.replace(
        /dependencies\s*\{/,
        `dependencies {\n    ${dep}`,
      );
    }
    return cfg;
  });
};

export default withMyLib;
```

String-patching is fragile — the regex must match the generated `build.gradle` exactly. Test on a clean `prebuild --clean` after every Expo SDK upgrade.

### Patching AppDelegate.swift

```ts
import { ConfigPlugin, withAppDelegate } from '@expo/config-plugins';

const withAppDelegateImport: ConfigPlugin = (config) => {
  return withAppDelegate(config, (cfg) => {
    if (!cfg.modResults.contents.includes('import MyLib')) {
      cfg.modResults.contents = cfg.modResults.contents.replace(
        'import Expo',
        'import Expo\nimport MyLib',
      );
    }
    return cfg;
  });
};

export default withAppDelegateImport;
```

Same fragility caveat. Re-test after every SDK upgrade — Expo periodically changes the template AppDelegate.

### Testing a plugin

```bash
# Apply
npx expo prebuild --clean

# Inspect generated files
cat ios/<App>/Info.plist
cat android/app/src/main/AndroidManifest.xml
cat android/app/build.gradle

# Build to verify
npx expo run:ios
npx expo run:android
```

Don't commit `ios/` or `android/`. Verify the plugin produces the expected output on a fresh `prebuild --clean` from CI.

### Distributing a plugin via npm

For modules with native dependencies you want to publish, ship the plugin alongside:

```json
{
  "name": "my-rn-package",
  "main": "build/index.js",
  "expo": {
    "configPlugin": "./build/plugin.js"
  }
}
```

Users add `"my-rn-package"` to their `app.json` plugins array — Expo discovers the plugin automatically.

## Common Pitfalls

- **String patching that fails silently** — regex doesn't match, plugin no-ops, native file unchanged. Always verify the file after `prebuild --clean`.
- **Non-idempotent plugins** — adding the same line twice on re-prebuild. Always check `includes()` first.
- **Editing `ios/` or `android/` directly in a managed project** — prebuild wipes it. Use a plugin.
- **Plugin throws at runtime** — `prebuild` fails with cryptic stack trace. Log inputs early.
- **Forgetting `--clean`** — stale generated files mask the bug. Always `--clean` after a plugin change.
- **Hard-coded SDK-version-specific patches** — break on the next Expo SDK upgrade. Pin SDK or guard with version checks.
