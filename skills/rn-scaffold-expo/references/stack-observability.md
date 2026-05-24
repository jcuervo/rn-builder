# Stack: Observability

## Overview

Observability covers two related but distinct concerns:

1. **Errors / performance** — uncaught exceptions, crashes, traces, slow transactions
2. **Product analytics** — user behavior, funnels, feature flags, A/B tests

Each menu option below either covers one or both. A typical project picks one *errors* tool and one *analytics* tool.

## Menu

| Option | Errors | Analytics | One-line trade-off | Subpath |
|---|---|---|---|---|
| **Sentry + PostHog** (Recommended) | ✓ | ✓ | Best-in-class errors + best-in-class product analytics; first-class Expo plugins | `@sentry/react-native` + `posthog-react-native` |
| Firebase Crashlytics + Firebase Analytics | ✓ | ✓ | Free, Google ecosystem, weak session replay | `@react-native-firebase/crashlytics` + `@react-native-firebase/analytics` |
| Bugsnag + Mixpanel | ✓ | ✓ | Bugsnag has stricter quotas; Mixpanel has stronger funnel UI | `@bugsnag/react-native` + `mixpanel-react-native` |
| LogRocket | ✓ | partial | Full session replay; expensive at scale | `@logrocket/react-native` |

## Decision Flow

```
Already in the Firebase ecosystem (FCM, Firestore, Auth)?
   └─ Crashlytics + Firebase Analytics

Need full-fidelity session replay for debugging UX?
   └─ LogRocket (paired with Sentry if you want stronger error grouping)

EU data residency strict?
   └─ Sentry self-hosted + PostHog Cloud EU (both support EU regions)

Default greenfield?
   └─ Sentry + PostHog

Never run two error trackers at once (signal-to-noise tanks).
Two analytics tools is OK if they have different roles (e.g., product analytics + marketing attribution).
```

---

## Option A — Sentry + PostHog (Recommended)

### Install

```bash
npx expo install @sentry/react-native posthog-react-native expo-application expo-localization expo-device expo-file-system
npx @sentry/wizard@latest -i reactNative
```

### Quick Pattern — Sentry

`app/_layout.tsx`:

```tsx
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  enabled: !__DEV__,
  tracesSampleRate: 0.2,
  profilesSampleRate: 0.2,
  integrations: [Sentry.reactNativeTracingIntegration()],
});

function RootLayout() { /* ... */ }

export default Sentry.wrap(RootLayout);
```

`app.json`:

```json
{
  "expo": {
    "plugins": [
      [
        "@sentry/react-native/expo",
        { "url": "https://sentry.io/", "project": "my-app", "organization": "my-org" }
      ]
    ]
  }
}
```

### Quick Pattern — PostHog

`src/lib/posthog.ts`:

```ts
import PostHog from 'posthog-react-native';

export const posthog = new PostHog(process.env.EXPO_PUBLIC_POSTHOG_API_KEY!, {
  host: 'https://us.i.posthog.com',
  captureAppLifecycleEvents: true,
});
```

`app/_layout.tsx`:

```tsx
import { PostHogProvider } from 'posthog-react-native';
import { posthog } from '@/lib/posthog';

<PostHogProvider client={posthog}>
  <Stack />
</PostHogProvider>
```

Usage:

```ts
import { posthog } from '@/lib/posthog';

posthog.capture('signed_up', { plan: 'free' });
posthog.identify(userId, { email });
posthog.reset(); // on sign-out
```

### When to pick Sentry + PostHog

- Default for greenfield
- Need both error tracking and product analytics
- Want feature flags + A/B testing (PostHog)

### When NOT to pick this combo

- Already on Firebase (Crashlytics + Firebase Analytics is simpler)
- Quota concerns (Sentry's free tier is generous but capped)

### Deep Dive

**What goes where**:

| Signal | Tool |
|---|---|
| Uncaught exceptions, crashes | Sentry |
| Performance traces, slow transactions | Sentry |
| Source-mapped stack traces | Sentry |
| User signed up | PostHog |
| Funnel: viewed → started → completed | PostHog |
| Feature flag evaluation | PostHog |
| A/B experiment | PostHog |

Never double-instrument. Errors → Sentry. Product events → PostHog.

**User identification** — tie both tools to the same user ID:

```ts
// On sign-in (subscribe to your auth store)
Sentry.setUser({ id: userId, email });
posthog.identify(userId, { email });

// On sign-out
Sentry.setUser(null);
posthog.reset();
```

**Source maps** — uploaded automatically on EAS Build with the config plugin. Without them, prod stack traces are minified gibberish.

**Sampling** — production at 100% is unaffordable:

```ts
tracesSampleRate: 0.2,     // 20% of transactions
profilesSampleRate: 0.2,
```

**Privacy** — both support PII redaction. Configure `sendDefaultPii: false` in Sentry and mask sensitive fields. Disclose in privacy policy.

### Common Pitfalls (Sentry + PostHog)

- **Forgetting `Sentry.wrap()` on the root layout** — navigation transitions don't get traced.
- **`enabled: true` in dev** — floods Sentry with junk; always gate on `!__DEV__`.
- **No source maps uploaded** — prod crash traces unreadable.
- **PostHog `capture` on every render** — generates millions of useless events. Capture on user actions.
- **Sending PII in event payloads** — GDPR violation. Configure redaction up front.

---

## Option B — Firebase Crashlytics + Firebase Analytics

### Install

```bash
npx expo install @react-native-firebase/app @react-native-firebase/crashlytics @react-native-firebase/analytics
```

Requires `google-services.json` (Android) and `GoogleService-Info.plist` (iOS), added via config plugin in `app.json`:

```json
{
  "expo": {
    "plugins": [
      "@react-native-firebase/app",
      "@react-native-firebase/crashlytics"
    ]
  }
}
```

### Quick Pattern

```ts
import crashlytics from '@react-native-firebase/crashlytics';
import analytics from '@react-native-firebase/analytics';

// Errors
crashlytics().recordError(new Error('Something broke'));
crashlytics().setUserId(userId);
crashlytics().setAttribute('plan', 'premium');

// Analytics
analytics().logEvent('signed_up', { plan: 'free' });
analytics().setUserId(userId);
```

### When to pick Firebase Crashlytics + Analytics

- Already in the Firebase ecosystem
- Cost-sensitive (free, no quota for most apps)
- Don't need session replay or feature flag UI

### When NOT to pick

- Not using Firebase elsewhere
- Need session replay or product-analytics-grade funnel UI (Sentry/PostHog are better)

### Deep Dive

**Custom dev client required** — Firebase needs native module init, doesn't run in Expo Go.

**Analytics has Google Analytics 4 UI** — designed for marketing, not product. Funnels are possible but clunky compared to PostHog/Mixpanel.

### Common Pitfalls (Firebase)

- **Trying to use Expo Go** — config plugins required.
- **Crashlytics not capturing in dev** — by design; verify with a release build.
- **Mixing `firebase` web SDK with `@react-native-firebase`** — they're separate.

---

## Option C — Bugsnag + Mixpanel

### Install

```bash
npx expo install @bugsnag/react-native @bugsnag/plugin-react mixpanel-react-native
```

### Quick Pattern

```tsx
import Bugsnag from '@bugsnag/react-native';
import BugsnagPluginReact from '@bugsnag/plugin-react';

Bugsnag.start({
  apiKey: process.env.EXPO_PUBLIC_BUGSNAG_API_KEY!,
  plugins: [new BugsnagPluginReact()],
  enabledReleaseStages: ['production', 'staging'],
});

const ErrorBoundary = Bugsnag.getPlugin('react')!.createErrorBoundary(React);

<ErrorBoundary>
  <Stack />
</ErrorBoundary>
```

```ts
import { Mixpanel } from 'mixpanel-react-native';

const mixpanel = new Mixpanel(process.env.EXPO_PUBLIC_MIXPANEL_TOKEN!, true);
mixpanel.init();
mixpanel.track('signed_up', { plan: 'free' });
mixpanel.identify(userId);
```

### When to pick Bugsnag + Mixpanel

- Existing investment in either tool
- Mixpanel's funnel UI is preferred over PostHog (some teams)
- Need Bugsnag-specific features (stability score, etc.)

### When NOT to pick

- Greenfield (Sentry + PostHog covers more ground)
- Cost-sensitive

### Common Pitfalls (Bugsnag + Mixpanel)

- **Two separate dashboards to monitor** — workflow friction.
- **Bugsnag's quota model** is event-based, not user-based — can spike under traffic.

---

## Option D — LogRocket

### Install

```bash
npx expo install @logrocket/react-native
```

### Quick Pattern

```ts
import LogRocket from '@logrocket/react-native';

LogRocket.init('your-org/your-app');
LogRocket.identify(userId, { email });
```

### When to pick LogRocket

- Need full-fidelity session replay for UX debugging
- Customer support workflows benefit from "show me what the user did"

### When NOT to pick

- Cost-sensitive (LogRocket is the most expensive tier)
- Don't need session replay
- Strict privacy / data residency

### Deep Dive

LogRocket records every interaction, then redacts via configuration. For mobile, the replay is less complete than web — be sure the value justifies the cost.

Pair with Sentry if you want stronger error grouping; LogRocket alone is weak on stack-trace clustering.

### Common Pitfalls (LogRocket)

- **Recording PII unintentionally** — must explicitly mask. Default behavior is record-everything.
- **Surprise bill at scale** — pricing tiers ramp fast above the free quota.

---

## Cross-Option Notes

- **One error tracker only.** Two competing services tank signal-to-noise.
- **Two analytics tools** can be OK if they have different roles (e.g., PostHog for product, Mixpanel for marketing attribution). Usually overkill.
- **Always upload source maps** to whichever error tool you pick. Without them, prod crashes are unreadable.
- **Always identify users** — tie events and errors to a user ID so support workflows are possible.
- **Always document data collection** in your privacy policy and the iOS App Privacy / Android Data Safety questionnaires (see `../../rn-release-eas/references/store-metadata-checklist.md`).
