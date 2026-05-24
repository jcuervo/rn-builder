# iOS Signing Credentials

## Quick Command

Let EAS manage everything (recommended):

```bash
npx eas-cli credentials --platform ios
# Interactive: pick "Set up build credentials" → "All credentials"
# EAS generates a distribution cert, push key (if needed), and provisioning profile
```

EAS stores them server-side. Future builds use them automatically.

Inspect:

```bash
npx eas-cli credentials --platform ios
```

## Default Choice

**EAS-managed credentials.** EAS:

- Generates the distribution certificate (Apple limit: 3 per team — EAS handles renewal).
- Generates and renews the provisioning profile.
- Stores the Apple Push Notification key (`.p8`) for push notifications.
- Rotates expired profiles automatically.

You only need to provide an **Apple Developer account session** (interactive sign-in) or an **App Store Connect API key**.

## When to Deviate

| Condition | Adjustment |
|---|---|
| Team manages certs in a shared keychain / Fastlane Match | Run `eas credentials` → "Use existing credentials"; upload `.p12` + provisioning profile |
| Enterprise certificates | Manual upload; EAS doesn't generate enterprise certs |
| Apple Developer account is owned by a third party (client) | Use App Store Connect API key for auth; client never shares Apple ID password |

## Deep Dive

### Apple's credential model

| Credential | What it is | EAS managed? |
|---|---|---|
| Distribution Certificate | Identifies you to Apple as the signer (a `.p12` file + private key) | Yes |
| Provisioning Profile | Maps cert + app ID + entitlements to a bundle identifier | Yes |
| App Store Connect API Key | Auth token for App Store Connect (replaces Apple ID password) | No — you provide |
| Push Notification Key (`.p8`) | Sends push notifications via APNs | Yes — generated on demand |

### App Store Connect API key (preferred auth)

1. App Store Connect → Users and Access → Keys.
2. Click + → name + role (App Manager works; Developer is minimal).
3. Download the `.p8` file. **Apple shows it once.**
4. Record Key ID and Issuer ID.

In `eas.json` for submit:

```json
{
  "submit": {
    "production": {
      "ios": {
        "ascApiKeyId": "ABC123XYZ",
        "ascApiKeyIssuerId": "00000000-0000-0000-0000-000000000000",
        "ascApiKeyPath": "./secrets/asc-api-key.p8"
      }
    }
  }
}
```

For builds (where EAS needs to talk to the Apple Developer portal to fetch a provisioning profile):

```bash
npx eas-cli credentials --platform ios
# Select "Set up App Store Connect API key"
```

EAS stores the key encrypted. CI uses `EXPO_TOKEN` to authenticate to EAS, not to Apple directly.

### Bundle identifier

`app.json`:

```json
{
  "expo": {
    "ios": {
      "bundleIdentifier": "com.example.myapp"
    }
  }
}
```

Once a bundle ID is registered in the Apple Developer portal, it can't be reused. Get it right the first time.

### Entitlements via `app.json` plugins

```json
{
  "expo": {
    "ios": {
      "entitlements": {
        "com.apple.developer.applesignin": ["Default"]
      }
    }
  }
}
```

EAS regenerates the provisioning profile to match the entitlements on the next build. Don't edit `ios/MyApp/MyApp.entitlements` directly — `prebuild` overwrites it.

### Push notifications

```bash
npx eas-cli credentials --platform ios
# Add Push Notification Key
```

EAS uploads the `.p8` and stores the Key ID + Team ID. Then in code:

```ts
import * as Notifications from 'expo-notifications';
const token = (await Notifications.getDevicePushTokenAsync()).data;
```

Send via APNs from your backend, or via Expo's push service.

### Multiple Apple Developer accounts

```bash
npx eas-cli credentials --platform ios --apple-team-id <id>
```

For agency / contractor workflows where you build for multiple clients. EAS keeps credentials scoped to the team.

### Recovering after a credential reset

If certs were deleted in the Apple portal:

```bash
npx eas-cli credentials --platform ios
# → Remove credentials → Then re-create
```

EAS will regenerate. Existing builds in TestFlight remain installable (they're signed with the old cert that already exists in app stores' records).

## Common Pitfalls

- **Sharing Apple ID password with CI** — use ASC API keys instead.
- **`bundleIdentifier` mismatch** between `app.json` and the App Store Connect listing — submit fails.
- **Editing `ios/` directly in a managed Expo project** — `prebuild` wipes changes. Use config plugins or `app.json` `ios` config.
- **Provisioning profile expired** — EAS auto-renews if you have current credentials configured. If credentials lapsed, builds fail with cryptic "no profile found" errors. Re-run `eas credentials`.
- **Hitting Apple's 3-distribution-cert limit** — `eas credentials` → "Remove distribution certificate" to free a slot.
- **Push notifications silently broken** — usually the APNs key was deleted or the wrong Key ID is in EAS. Verify with `eas credentials`.
