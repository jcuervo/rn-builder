# WebView Hardening

## When this matters

Only apply if `react-native-webview` (or `expo-webview` / `WebBrowser` with custom HTML) is in `package.json`. If not, skip — there is no WebView attack surface.

```bash
grep -E '"react-native-webview"' package.json
```

A WebView inside a native app is a browser the user did not choose, with no URL bar. If it loads untrusted content or uses `injectedJavaScript` against attacker-controlled pages, the consequences include:

- Exfiltration of bridged native methods to attacker JS
- Cookie/token theft from the app's session
- File-system read on Android (via `file://` URLs if enabled)
- Mixed-content downgrade to HTTP on iOS

## Required configuration

Every `<WebView>` in the app must pass this checklist:

```tsx
<WebView
  source={{ uri: trustedUrl }}

  // Lock origins — never use ['*']
  originWhitelist={['https://yourapp.com', 'https://*.yourapp.com']}

  // Block JS unless this specific WebView needs it
  javaScriptEnabled={needsJs}

  // No DOM storage / IndexedDB unless required
  domStorageEnabled={false}

  // iOS: do not allow inline HTML execution from arbitrary sources
  allowsInlineMediaPlayback={false}

  // Android: never enable file access for third-party content
  allowFileAccess={false}
  allowFileAccessFromFileURLs={false}
  allowUniversalAccessFromFileURLs={false}

  // Block mixed content
  mixedContentMode="never"

  // Prevent navigation to untrusted origins
  onShouldStartLoadWithRequest={(req) => {
    const url = new URL(req.url);
    return url.protocol === 'https:' && url.hostname.endsWith('yourapp.com');
  }}

  // Required for production logging
  onError={(e) => Sentry.captureMessage(`WebView error: ${e.nativeEvent.description}`)}
/>
```

## Scan procedure

### 1. Find every WebView instantiation

```bash
grep -rn "<WebView\|from ['\"]react-native-webview['\"]" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .
```

### 2. For each, audit the props

Check against this table:

| Prop | Required value | If wrong |
|---|---|---|
| `originWhitelist` | Explicit allowlist of HTTPS origins | **Critical** if `['*']` or missing |
| `javaScriptEnabled` | `false` unless required | **High** if `true` for untrusted content |
| `mixedContentMode` (Android) | `"never"` | **High** if `"always"` or `"compatibility"` |
| `allowFileAccess` (Android) | `false` | **High** if `true` |
| `allowFileAccessFromFileURLs` | `false` | **Critical** if `true` |
| `allowUniversalAccessFromFileURLs` | `false` | **Critical** if `true` — allows reading any file via crafted HTML |
| `injectedJavaScript` / `injectedJavaScriptBeforeContentLoaded` | Only with trusted content | **High** if injected against third-party URL |
| `onMessage` handler | Validates origin and payload shape | **High** if it executes commands without validation |
| `onShouldStartLoadWithRequest` | Returns false for unknown origins | **Medium** if missing — allows navigation to attacker site within the WebView |

### 3. Audit `onMessage` handlers carefully

The bridge from WebView → native via `postMessage` is the most common WebView exploit path. A handler that `eval`s the message, or routes by message type to native actions, is a remote-execution path if the WebView ever loads attacker-controlled content.

```tsx
// BAD
onMessage={(e) => {
  const { type, payload } = JSON.parse(e.nativeEvent.data);
  if (type === 'navigate') router.push(payload);
  if (type === 'auth') useAuthStore.getState().setToken(payload);
}}

// GOOD
onMessage={(e) => {
  let msg;
  try { msg = MessageSchema.parse(JSON.parse(e.nativeEvent.data)); }
  catch { return; }
  // Allowlist of actions; no token writes from WebView ever
  if (msg.type === 'analytics') analytics.track(msg.event);
}}
```

Rule: **never accept auth state, tokens, or privileged actions from a WebView bridge.** Even your own first-party content should not be trusted to write to the session — if the WebView ever loads a compromised CDN, the session is gone.

### 4. Audit `injectedJavaScript`

```bash
grep -A 10 "injectedJavaScript" --include="*.ts" --include="*.tsx" \
  --exclude-dir=node_modules -rn .
```

If the WebView loads anything other than the app's own HTTPS pages, injected JS leaks to that origin. Move injection inside an `onLoadEnd` guard that checks `nativeEvent.url`.

## Alternatives to WebView for common use cases

Many WebView usages can be replaced with safer options:

| Use case | Safer option |
|---|---|
| OAuth flow | `expo-auth-session` (uses `ASWebAuthenticationSession` / Custom Tabs — isolated browser process, no cookie sharing) |
| Showing external URL (T&Cs, support) | `expo-web-browser` (`openBrowserAsync`) — opens system browser, no bridge |
| Embedded payment | Vendor-provided native SDK (Stripe React Native, Adyen RN) |
| Marketing/CMS content | Render markdown natively, not embed HTML |

Default position: if the use case fits one of these, **remove the WebView entirely**. The most secure WebView is the one that does not exist.

## Verification

After hardening or removal:

1. Load every remaining WebView and exercise the user flow.
2. Use Charles or mitmproxy to confirm:
   - No HTTP requests slip through (`mixedContentMode: never`).
   - The WebView does not attempt to load `file://` URLs.
3. Send a malformed `postMessage` from devtools (if testing first-party content) and confirm the handler rejects it without crashing.
4. Confirm the OAuth flow uses `expo-auth-session`, not a WebView with a returned URL.
