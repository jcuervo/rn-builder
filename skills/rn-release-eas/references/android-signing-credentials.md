# Android Signing Credentials

## Quick Command

Let EAS generate and manage:

```bash
npx eas-cli credentials --platform android
# Interactive: "Set up upload key" → EAS generates a keystore
```

Inspect:

```bash
npx eas-cli credentials --platform android
```

## Default Choice

**EAS-managed upload key** + **Google Play App Signing**.

- EAS generates and stores the **upload keystore** (used to sign builds before uploading to Play).
- Google Play re-signs uploads with a separate **app signing key** that Google generates and holds.
- This is the modern Android signing model. You never lose the ability to release if your upload key is compromised — just rotate it via Play Console.

## When to Deviate

| Condition | Adjustment |
|---|---|
| Existing project with a self-managed keystore | Upload the `.jks` to EAS: `eas credentials` → "Use existing credentials" |
| Pre-2017 app using legacy signing (no Play App Signing) | Enroll in Play App Signing now. Future-proof. |
| Strict compliance requiring offline key storage | Self-managed keystore in HSM; never upload to EAS |

## Deep Dive

### The two-key model

| Key | Who has it | What it signs |
|---|---|---|
| Upload key (keystore) | You / EAS | The AAB/APK you upload to Play |
| App signing key | Google Play (HSM) | What end users actually install |

If your upload key leaks: rotate it via Play Console → App Signing → Request upload key reset. The app signing key never changes; users update normally.

If you lose your upload key without Play App Signing enrolled: catastrophic. You can never update the app.

### Generating an upload key (if not using EAS)

```bash
keytool -genkey -v \
  -keystore upload.keystore \
  -alias upload \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

Save:

- Keystore file (`upload.keystore`)
- Keystore password
- Key alias
- Key password

In `eas.json` (rarely needed — prefer EAS-managed):

```json
{
  "build": {
    "production": {
      "android": {
        "credentialsSource": "local"
      }
    }
  }
}
```

`credentials.json` (gitignored):

```json
{
  "android": {
    "keystore": {
      "keystorePath": "./secrets/upload.keystore",
      "keystorePassword": "...",
      "keyAlias": "upload",
      "keyPassword": "..."
    }
  }
}
```

### Enrolling in Play App Signing

For a brand-new app: Play Console enrolls automatically on first upload.

For a legacy app: Play Console → App signing → Use Play App Signing → Upload your existing keystore to "transfer" signing to Google. After that, you upload with the upload key; Google re-signs with the original.

### Service account for EAS Submit

See [eas-submit-stores.md](eas-submit-stores.md) for the full Play Console service account setup. Required permissions:

- Service account in GCP IAM
- Granted access in Play Console → Users & permissions
- Roles: View app information, Manage testing tracks, Release to production (as needed)

Download the JSON key. Reference it from `eas.json`:

```json
{
  "submit": {
    "production": {
      "android": {
        "serviceAccountKeyPath": "./secrets/play-service-account.json",
        "track": "internal"
      }
    }
  }
}
```

### Application ID

`app.json`:

```json
{
  "expo": {
    "android": {
      "package": "com.example.myapp"
    }
  }
}
```

Once published to Play, this can't change. Get it right.

### Adaptive icons

```json
{
  "expo": {
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      }
    }
  }
}
```

Foreground image: 1024×1024 PNG, transparent background. Visible safe zone is the central 66%.

### Permissions

Declare in `app.json`:

```json
{
  "expo": {
    "android": {
      "permissions": ["CAMERA", "ACCESS_FINE_LOCATION"]
    }
  }
}
```

Adding permissions requires a new binary build — they go into `AndroidManifest.xml` during prebuild, not in the JS bundle. Cannot ship via OTA.

For dangerous permissions, also declare the runtime request flow with `expo-camera`, `expo-location`, etc.

### Targeting requirements

Google Play requires apps to target a recent API level (the floor moves yearly). `app.json`:

```json
{
  "expo": {
    "android": {
      "targetSdkVersion": 34,
      "compileSdkVersion": 34
    }
  }
}
```

Expo SDK sets sensible defaults; only override when Play rejects.

### 16 KB page-size alignment

Android requires 16 KB page-size alignment for native libraries starting with newer devices. See `~/.claude/skills/react-native-best-practices/references/native-android-16kb-alignment.md` (delegated). This affects third-party libraries with `.so` files — most Expo modules are already aligned; community packages may not be.

## Common Pitfalls

- **Skipping Play App Signing enrollment** — if your upload key is lost, you can never update the app. Enroll immediately.
- **Self-managing keystore without Play App Signing** — single point of failure.
- **Wrong service account permissions** — submit fails with a permission error. Service account needs roles in *both* GCP IAM and Play Console.
- **`package` name changed after publication** — Play treats it as a new app. Old users never get updates.
- **Adaptive icon's safe zone ignored** — content gets clipped on round-mask launchers.
- **Permissions added at the JS layer only** — runtime request shows but the system never grants because the manifest doesn't declare them.
