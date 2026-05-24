# Deep Link & Universal Link Audit

## The threat

A deep link is an unauthenticated entry point into the app. Any URL that opens the app from outside can be triggered by:

- A link in an email or SMS (phishing)
- A malicious website the user visits
- Another app on the device with a registered scheme handler

If the deep link triggers a privileged action — a payment, a profile change, an account deletion, a password reset confirmation — without explicit user confirmation inside the app, that is a one-tap CSRF.

## Scan procedure

### 1. Inventory every URL surface the app exposes

```bash
# Custom scheme in app config
grep -E '"scheme"' app.json app.config.js app.config.ts 2>/dev/null

# Universal/App Links — iOS associatedDomains
grep -A 5 "associatedDomains" app.json app.config.js app.config.ts 2>/dev/null

# Android intent filters
grep -A 10 "intentFilters" app.json app.config.js app.config.ts 2>/dev/null

# Expo Router routes that handle URL params
grep -rn "useLocalSearchParams\|useGlobalSearchParams\|getInitialURL\|addEventListener.*url" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .
```

### 2. Inventory every handler that consumes link params

For Expo Router:

```bash
# Every route file under app/ that reads search params
grep -rln "useLocalSearchParams\|useGlobalSearchParams" app/
```

For React Navigation:

```bash
grep -rn "linking\.config\|Linking\.getInitialURL\|Linking\.addEventListener" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .
```

### 3. Classify each handler by what it does

| Handler does | Risk | Required guard |
|---|---|---|
| Navigates to a public screen (home, product detail) | Low | None beyond input validation |
| Pre-fills a form the user must submit | Low | Validate inputs, do not auto-submit |
| Reads a token from the URL (magic link, OAuth callback) | High | Validate token format with Zod, exchange server-side, never store from URL into long-lived storage without server confirmation |
| Triggers a state change (subscribe, follow, accept invite) | High | Require an explicit in-app confirm tap before executing |
| Triggers a payment or money movement | Critical | Require biometric or PIN re-auth before executing |
| Triggers an account-level change (email change confirm, delete) | Critical | Require fresh re-authentication |

### 4. Validate every parameter

Every parameter pulled from a deep link must be parsed through Zod before use. Untyped string concatenation into a fetch URL is a classic mobile-to-backend SSRF:

```ts
// BAD
const { redirectUrl } = useLocalSearchParams();
window.location = redirectUrl as string;

// GOOD
const schema = z.object({
  redirectUrl: z.string().url().refine((u) => {
    const url = new URL(u);
    return url.hostname.endsWith('.yourapp.com');
  }, 'External redirect blocked'),
});
const { redirectUrl } = schema.parse(useLocalSearchParams());
```

## Common findings

### Open redirect via deep link

```ts
// FOUND
const { next } = useLocalSearchParams();
router.replace(next as string);
```

**Severity: High.** An attacker sends `yourapp://login?next=https://phishing.com` and after sign-in the user lands on the attacker site already inside the app context.

**Fix:** allowlist internal paths only.
```ts
const safeNext = typeof next === 'string' && next.startsWith('/') ? next : '/';
router.replace(safeNext);
```

### Magic-link token accepted client-side

```ts
// FOUND
const { token } = useLocalSearchParams();
useAuthStore.getState().setToken(token as string);
```

**Severity: Critical.** Any URL with `?token=...` now grants session access. The link could be in browser history, server logs, an analytics referer header.

**Fix:** POST the token to the backend to exchange for a session, then store the *response* token via SecureStore. Never trust the URL token directly.

### Universal link without `apple-app-site-association` verification

iOS Universal Links require a verified `apple-app-site-association` (AASA) file on the domain. If `associatedDomains` is configured but AASA is missing or wrong, iOS silently falls back to opening the URL in Safari — but Android's App Links require `assetlinks.json` verification.

Check the live files:

```bash
curl -s https://yourapp.com/.well-known/apple-app-site-association | jq
curl -s https://yourapp.com/.well-known/assetlinks.json | jq
```

If either is missing, links that look like universal links are actually opening in the browser, and any in-app handler is reachable via a forged custom-scheme variant.

### Intent filter with `autoVerify: false` on Android

```json
// FOUND in app.json
{
  "intentFilters": [
    { "action": "VIEW", "data": [{ "scheme": "https", "host": "yourapp.com" }], "autoVerify": false }
  ]
}
```

**Severity: Medium.** Without `autoVerify: true`, any app can claim to handle `https://yourapp.com/*` links and intercept them.

**Fix:** set `"autoVerify": true` and publish `assetlinks.json`.

### Deep link that triggers state change without confirm

```ts
// FOUND — app/invite/[code].tsx
export default function InviteAccept() {
  const { code } = useLocalSearchParams();
  useEffect(() => { acceptInvite(code); }, [code]);
  return <Text>Joining...</Text>;
}
```

**Severity: High.** A link `yourapp://invite/xyz` auto-joins any group/team without user confirmation.

**Fix:** render a confirmation screen first. The accept call only fires on explicit button tap.

## Verification

For each deep link route after fixes:

1. Trigger from a cold-start state (`xcrun simctl openurl booted yourapp://...` on iOS, `adb shell am start -W -a android.intent.action.VIEW -d "yourapp://..."` on Android).
2. Trigger from a warm state (app already open).
3. Trigger with malformed and missing params — the handler must not crash, must show a recoverable error.
4. Trigger the high-risk routes and confirm explicit user confirmation is required.
