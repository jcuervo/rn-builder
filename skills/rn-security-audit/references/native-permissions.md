# Native Permissions & Plugin Audit

## Why this matters

Over-broad permissions:

- Get apps rejected at App Store / Play Store review (especially location, contacts, photo library, background modes).
- Expand the attack surface — a compromise of one feature can read data from unrelated permission scopes.
- Erode user trust visible in iOS/Android privacy labels.

The rule: **every permission must be justified by a shipped feature that the user can reach.** Permissions added "in case we need them later" are a finding.

## Scan procedure

### 1. Inventory declared permissions

For Expo managed projects, all permissions are declared in `app.json` / `app.config.js`:

```bash
# iOS Info.plist additions
grep -E "infoPlist|NS[A-Z][a-zA-Z]+UsageDescription" app.json app.config.js app.config.ts 2>/dev/null

# Android manifest additions
grep -E "android\.permission|permissions" app.json app.config.js app.config.ts 2>/dev/null
```

For each installed package that bridges a permission, check its config plugin:

```bash
grep -E '"plugins"' app.json app.config.js app.config.ts 2>/dev/null
```

Common permission-introducing plugins:

| Plugin | Permission scope |
|---|---|
| `expo-location` | `NSLocationWhenInUseUsageDescription`, `NSLocationAlwaysAndWhenInUseUsageDescription`, Android `ACCESS_FINE_LOCATION`, `ACCESS_BACKGROUND_LOCATION` |
| `expo-camera` | `NSCameraUsageDescription`, Android `CAMERA` |
| `expo-media-library` | `NSPhotoLibraryUsageDescription`, `NSPhotoLibraryAddUsageDescription`, Android `READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE` |
| `expo-contacts` | `NSContactsUsageDescription`, Android `READ_CONTACTS`, `WRITE_CONTACTS` |
| `expo-notifications` | `NSUserNotificationUsageDescription` |
| `expo-tracking-transparency` | `NSUserTrackingUsageDescription` (ATT prompt) |
| `expo-background-fetch` / `expo-task-manager` | Background modes — flagged by App Review |
| `expo-microphone` | `NSMicrophoneUsageDescription`, Android `RECORD_AUDIO` |
| `expo-bluetooth` | `NSBluetoothAlwaysUsageDescription`, Android `BLUETOOTH_*` |

### 2. For each permission, identify the feature that uses it

```bash
# Examples — grep the API surface
grep -rn "Location\.requestForegroundPermissionsAsync\|Location\.watchPositionAsync" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .

grep -rn "Camera\.requestCameraPermissionsAsync\|<Camera\|CameraView" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .

grep -rn "MediaLibrary\." --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .

grep -rn "Contacts\.getContactsAsync\|Contacts\.requestPermissionsAsync" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .
```

If a permission is declared but no API call exists for it → **remove the plugin or permission**.

### 3. Audit per-permission scope

#### Location

| Scope | Allowed only if |
|---|---|
| Foreground only | Default. Required for any location use. |
| Background | The user explicitly enables a feature that needs continuous tracking (delivery driver, fitness tracker). Auto-rejection territory if requested without a visible reason. |
| `ACCESS_FINE_LOCATION` (Android) | Need precise GPS. If approximate is enough, use `ACCESS_COARSE_LOCATION` only. |

```ts
// FOUND — requested at app launch
useEffect(() => {
  Location.requestBackgroundPermissionsAsync();
}, []);
```

**Severity: High.** Background location requested without user-visible feature context is a hard App Store reject.

**Fix:** request only inside the feature flow, after explaining what for, only when the user enables it.

#### Camera, Photos, Contacts, Microphone

Each `NS*UsageDescription` string is shown verbatim to the user. Empty or generic strings ("App needs access") cause both review rejection and low grant rates.

Check:

```bash
grep -B 1 -A 2 "UsageDescription" app.json app.config.js app.config.ts 2>/dev/null
```

Each string should answer: *what specific feature, and what the app does with the data*. Example:

```json
"NSCameraUsageDescription": "Take photos to attach to your repair requests. Photos are uploaded only when you submit the request."
```

#### Background modes (iOS)

Listed under `ios.infoPlist.UIBackgroundModes`. Every entry requires a shipping feature:

| Mode | Justification required |
|---|---|
| `audio` | The app plays audio when backgrounded (music, podcasts). |
| `location` | Continuous tracking feature. |
| `fetch` | A background data refresh — must point to a registered task. |
| `remote-notification` | Silent push handler exists. |
| `bluetooth-central` | BLE peripheral connection sustained in background. |

Unused background modes are an App Review red flag.

#### Tracking (ATT)

If `expo-tracking-transparency` is installed but the app does not actually share an `IDFA` with a tracker, remove the plugin. The presence of the ATT prompt without legitimate need is a poor UX and a rejection risk in newer review rounds.

### 4. Audit network security config

#### iOS — App Transport Security

```bash
grep -A 10 "NSAppTransportSecurity" app.json app.config.js app.config.ts 2>/dev/null
```

Any `NSAllowsArbitraryLoads: true` is a finding. Use per-domain exceptions or remove entirely.

#### Android — network_security_config.xml

Via `expo-build-properties` config plugin or a custom plugin. Confirm:

- `cleartextTrafficPermitted="false"` at the base.
- No `<domain-config cleartextTrafficPermitted="true">` for production domains.
- Pin certificates for high-value endpoints if the app handles payments or health data.

```xml
<network-security-config>
  <base-config cleartextTrafficPermitted="false">
    <trust-anchors>
      <certificates src="system"/>
    </trust-anchors>
  </base-config>
</network-security-config>
```

### 5. Audit `expo-build-properties` for risky toggles

```bash
grep -A 20 "expo-build-properties" app.json app.config.js app.config.ts 2>/dev/null
```

Watch for:

- `usesCleartextTraffic: true` (Android) — finding.
- `android.allowBackup: true` for apps with sensitive data — finding for apps handling tokens or PII.
- `ios.deploymentTarget` below the project's stated minimum — security patches missing.

## Common findings

| Finding | Severity | Fix |
|---|---|---|
| Background location requested without feature | High | Move request into feature flow, remove from launch |
| Empty / generic `NS*UsageDescription` | Medium | Rewrite with feature-specific copy |
| `READ_CONTACTS` declared, no contacts feature | Medium | Remove plugin, remove permission |
| `NSAllowsArbitraryLoads: true` | High | Remove, use per-domain exception if needed |
| `usesCleartextTraffic: true` in production | High | Remove, force HTTPS |
| `allowBackup: true` on app with PII | Medium | Set to false via plugin |
| Background mode declared, no handler registered | Medium | Remove mode or implement handler |

## Verification

After remediation:

1. `npx expo prebuild --clean` regenerates `ios/` and `android/`.
2. Inspect generated `Info.plist` and `AndroidManifest.xml` — only justified permissions should appear.
3. Run the app on a real device and confirm no permission prompts fire on first launch (they should fire only when the user enters the relevant feature).
4. Re-run `expo doctor` to catch plugin/config inconsistencies.
