# Store Metadata Checklist

The non-code work that gates every store release. Skip it and your build sits in review purgatory.

## App Icon

| Asset | Size | Format | Notes |
|---|---|---|---|
| iOS app icon | 1024×1024 | PNG, no alpha, sRGB | Defined as `expo.icon` in `app.json`. Expo generates all required sizes. |
| Android legacy icon | 1024×1024 | PNG | Auto-derived from `icon` |
| Android adaptive icon foreground | 1024×1024 | PNG, transparent bg | Content within central 66% safe zone |
| Android adaptive icon background | Solid color | Hex | `backgroundColor` in `app.json` |

```json
{
  "expo": {
    "icon": "./assets/icon.png",
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      }
    }
  }
}
```

## Splash Screen

```json
{
  "expo": {
    "plugins": [
      [
        "expo-splash-screen",
        {
          "image": "./assets/splash.png",
          "resizeMode": "contain",
          "backgroundColor": "#ffffff",
          "dark": {
            "image": "./assets/splash-dark.png",
            "backgroundColor": "#000000"
          }
        }
      ]
    ]
  }
}
```

Splash sizes (recommended source: 1284×2778 PNG, Expo scales to all device sizes).

Hide splash explicitly when the app is ready:

```ts
import * as SplashScreen from 'expo-splash-screen';
SplashScreen.preventAutoHideAsync();
// ... after critical data loads ...
SplashScreen.hideAsync();
```

## Screenshots

### iOS

App Store Connect requires screenshots for **at least one** of:

| Display | Resolution | Used for |
|---|---|---|
| 6.7" iPhone (15 Pro Max) | 1290×2796 | Auto-scaled for smaller iPhones |
| 6.5" iPhone (XS Max) | 1242×2688 | Legacy fallback |
| 13" iPad Pro | 2064×2752 | Required if iPad supported |

Capture 3–10 per locale. Hide the system status bar (use `expo-status-bar` with `style="dark"` and add a fake clock for marketing screenshots).

### Android

Play Console requires:

| Type | Size | Required |
|---|---|---|
| Phone screenshots | 1080×1920 min | 2–8, yes |
| 7" tablet | 1024×600 min | If tablet supported |
| 10" tablet | 1024×768 min | If tablet supported |
| Feature graphic | 1024×500 | Yes |

### Capture tooling

Maestro flows can auto-capture screenshots:

```yaml
- launchApp
- takeScreenshot: home.png
- tapOn: "Products"
- takeScreenshot: products.png
```

Run on each device size; collect into `store/screenshots/<locale>/`.

## Store Listing Copy

### iOS (App Store Connect)

| Field | Limit | Notes |
|---|---|---|
| App Name | 30 chars | Indexed for search |
| Subtitle | 30 chars | Indexed for search |
| Promotional Text | 170 chars | Editable without resubmission |
| Description | 4000 chars | First 3 lines visible without "more" |
| Keywords | 100 chars total (CSV) | Comma-separated, no spaces |
| Support URL | URL | Required |
| Marketing URL | URL | Optional |
| Privacy Policy URL | URL | Required |
| What's New | 4000 chars per version | Per-locale |

### Android (Play Console)

| Field | Limit | Notes |
|---|---|---|
| App Name | 30 chars | |
| Short Description | 80 chars | Visible without "Read more" |
| Full Description | 4000 chars | |
| Recent Changes | 500 chars | Per-locale, per release |
| Privacy Policy URL | URL | Required for all apps |
| Category | Pick from list | |
| Tags | 5 max | From Play's list |

### Tone

- Lead with what the user gets, not what the app does ("Track miles for tax deductions" not "Mileage tracker app").
- Keywords for SEO; copy for humans.
- Localize at least to your top 5 markets. Auto-translation hurts more than it helps.

## Privacy

### iOS — App Privacy

App Store Connect → App Privacy → Manage. For each data type collected, declare:

- Used for tracking? (yes = ATT prompt required)
- Linked to user identity? (yes/no)
- Purpose (Analytics, Product Personalization, App Functionality, etc.)

Common pitfalls: Sentry collects crash reports (declare), PostHog identifies users (declare).

### Android — Data Safety

Play Console → App content → Data safety. Same exercise; different UI. Declare every SDK that collects data.

If you ship Sentry, PostHog, Clerk, or any analytics SDK, you have data collection — declare it honestly. Misrepresentation gets the app pulled.

### App Tracking Transparency (iOS)

Required prompt if you track users across apps:

```bash
npx expo install expo-tracking-transparency
```

```ts
import * as Tracking from 'expo-tracking-transparency';

const { status } = await Tracking.requestTrackingPermissionsAsync();
if (status === 'granted') {
  // OK to use IDFA, third-party trackers
}
```

Skip if you don't track. Don't show the prompt for no reason — users hate it.

## Compliance Bits

| Item | iOS | Android | Notes |
|---|---|---|---|
| Privacy Policy URL | Required | Required | Even if you collect nothing |
| Age rating questionnaire | Required | Required | Honest answers; lying = pulled app |
| Encryption export compliance | `ITSAppUsesNonExemptEncryption` in `Info.plist` | N/A | Set `false` if you only use HTTPS + standard crypto |
| EULA | Optional | Optional | Default store EULA usually fine |
| Account deletion | Required (Apple guideline 5.1.1(v)) | Required (Play Account deletion) | Must be in-app and accessible |

Account deletion is the rejection cause for ~20% of first-time submissions. Build it in.

## Pre-Submission Checklist

Run this before every production submit:

- [ ] `version` in `app.json` bumped
- [ ] `whatsnew/whatsnew-*` files updated for every locale
- [ ] App icon updated if rebranded
- [ ] Screenshots updated if UI changed materially
- [ ] Privacy policy URL still resolves
- [ ] Account deletion flow works end-to-end
- [ ] Sentry source maps uploaded (verify in build logs)
- [ ] Smoke test on TestFlight / Play Internal track on a real device
- [ ] Production analytics receiving events
- [ ] OTA channel matches build profile

## Common Pitfalls

- **No account deletion flow** — auto-reject on first submission.
- **Privacy disclosures don't include SDKs** — Apple App Privacy enforcement is strict.
- **Stale screenshots** — Apple's reviewers actually look. Mismatched screenshots = rejection.
- **Missing `whatsnew/` files** — release notes carry over from the previous version, which is almost never what you wanted.
- **First submission with track `production`** — go to internal first. Always.
- **Icon with alpha channel** — iOS rejects. Flatten the PNG.
- **Splash mismatched with launch UI** — flash of wrong content on app open. Test on a real device.
