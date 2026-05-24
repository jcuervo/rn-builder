# Stack: Authentication

## Overview

Auth is one of the most expensive picks to migrate later — user sessions, account records, social provider configurations, and password hashing all need to move. Pick deliberately.

## Menu

| Option | One-line trade-off | Subpath |
|---|---|---|
| **Clerk Expo** (Recommended for greenfield) | Fastest setup, UI components, MFA, social logins, generous free tier | `@clerk/expo` |
| Supabase Auth | Free if you use Supabase as backend, deep RLS integration | `@supabase/supabase-js` |
| Auth0 | Enterprise-grade, SSO/SAML, mature; pricey at scale | `react-native-auth0` |
| Better Auth | Open source, framework-agnostic, self-hostable | `better-auth` |
| Firebase Auth | Sensible if you're already on Firebase | `@react-native-firebase/auth` |

## Decision Flow

```
Already using Supabase / Firebase as backend?
   └─ Use their auth (Supabase Auth or Firebase Auth)

Need enterprise SSO (SAML, Okta, Azure AD) day one?
   └─ Auth0 or WorkOS

Want self-hosted, open source, no vendor lock-in?
   └─ Better Auth (Node backend required)

Greenfield, want fastest path to user accounts + social logins + MFA?
   └─ Clerk Expo

Web3 / wallet auth?
   └─ Privy or Web3Auth (out of scope here)

When in doubt → Clerk Expo.
```

---

## Fixed pick: token storage = expo-secure-store

Regardless of which auth provider you pick, tokens live in `expo-secure-store`. Never MMKV, never AsyncStorage, never Zustand-persist. See [stack-storage.md](stack-storage.md).

---

## Option A — Clerk Expo (Recommended)

### Install

```bash
npx expo install @clerk/expo expo-secure-store expo-web-browser
```

`@clerk/expo` is the current Clerk SDK (Core 3). The legacy `@clerk/clerk-expo` package is deprecated — if you find it in a brownfield project, run `npx @clerk/upgrade` to rename automatically.

`app.json`:

```json
{ "expo": { "scheme": "myapp" } }
```

### Quick Pattern

`app/_layout.tsx`:

```tsx
import { ClerkProvider, ClerkLoaded } from '@clerk/expo';
import { tokenCache } from '@clerk/expo/token-cache';

<ClerkProvider
  publishableKey={process.env.EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY!}
  tokenCache={tokenCache}
>
  <ClerkLoaded>
    <Stack />
  </ClerkLoaded>
</ClerkProvider>
```

Auth-gated layout:

```tsx
import { useAuth } from '@clerk/expo';
import { Redirect, Stack } from 'expo-router';

export default function ProtectedLayout() {
  const { isSignedIn, isLoaded } = useAuth();
  if (!isLoaded) return null;
  if (!isSignedIn) return <Redirect href="/(auth)/sign-in" />;
  return <Stack />;
}
```

Sign-in form (use Clerk's primitives or RHF — RHF version):

```tsx
import { useSignIn } from '@clerk/expo';

const { signIn, setActive } = useSignIn();

const onSubmit = async ({ email, password }: SignInForm) => {
  const attempt = await signIn!.create({ identifier: email, password });
  if (attempt.status === 'complete') {
    await setActive!({ session: attempt.createdSessionId });
  }
};
```

### When to pick Clerk

- Default for greenfield
- Want MFA, social logins, magic links without writing them
- Like the prebuilt UI components (optional)

### When NOT to pick Clerk

- Already using Supabase / Firebase (use their auth)
- Need SSO/SAML day one (Auth0 is more enterprise-mature)
- Self-hosted requirement (Better Auth)

### Deep Dive

**Social providers** (Google, Apple, etc.) — configured in Clerk dashboard, called via:

```tsx
import { useOAuth } from '@clerk/expo';

const { startOAuthFlow } = useOAuth({ strategy: 'oauth_google' });
const { createdSessionId, setActive } = await startOAuthFlow();
if (createdSessionId) await setActive!({ session: createdSessionId });
```

Core 3 (`@clerk/expo` 3.1+) also exposes a native Google Sign-In path that skips the `expo-web-browser` redirect entirely. Use it when shaving the browser hop matters for TTI on Android low-end devices.

**Session bridging to Zustand** (or other client state) — mirror Clerk state:

```ts
import { useAuth, useUser } from '@clerk/expo';
import { useEffect } from 'react';
import { useAuthStore } from '@/features/auth/store';

function AuthSync() {
  const { isSignedIn, userId } = useAuth();
  const { user } = useUser();

  useEffect(() => {
    useAuthStore.setState({ isSignedIn: !!isSignedIn, userId: userId ?? null, email: user?.primaryEmailAddress?.emailAddress });
  }, [isSignedIn, userId, user]);

  return null;
}
```

Mount `<AuthSync />` once at the root. Clerk is source of truth; Zustand mirrors for non-React code paths.

### Common Pitfalls (Clerk)

- **Sharing Apple ID password with CI** — irrelevant; Clerk uses its own auth backend.
- **Missing `tokenCache`** — sessions don't persist across launches.
- **Not handling `isLoaded`** — flickers the auth screen on cold start.
- **Mixing Clerk hooks with manual session state** — drift. Mirror, don't fork.

---

## Option B — Supabase Auth

### Install

```bash
npx expo install @supabase/supabase-js react-native-url-polyfill expo-secure-store
```

### Quick Pattern

`src/lib/supabase.ts`:

```ts
import 'react-native-url-polyfill/auto';
import { createClient } from '@supabase/supabase-js';
import * as SecureStore from 'expo-secure-store';

const SecureStoreAdapter = {
  getItem: (key: string) => SecureStore.getItemAsync(key),
  setItem: (key: string, value: string) => SecureStore.setItemAsync(key, value),
  removeItem: (key: string) => SecureStore.deleteItemAsync(key),
};

export const supabase = createClient(
  process.env.EXPO_PUBLIC_SUPABASE_URL!,
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!,
  {
    auth: {
      storage: SecureStoreAdapter,
      autoRefreshToken: true,
      persistSession: true,
      detectSessionInUrl: false, // RN has no URL bar
    },
  },
);
```

Session hook:

```ts
// src/features/auth/useSession.ts
import { useEffect, useState } from 'react';
import { supabase } from '@/lib/supabase';
import type { Session } from '@supabase/supabase-js';

export function useSession() {
  const [session, setSession] = useState<Session | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    supabase.auth.getSession().then(({ data }) => {
      setSession(data.session);
      setLoading(false);
    });

    const { data: { subscription } } = supabase.auth.onAuthStateChange((_e, s) => {
      setSession(s);
    });

    return () => subscription.unsubscribe();
  }, []);

  return { session, loading };
}
```

Sign in:

```ts
const { data, error } = await supabase.auth.signInWithPassword({ email, password });
```

### When to pick Supabase Auth

- Backend already on Supabase (RLS integration is the killer feature)
- Want bundled auth + DB + storage + realtime
- Open-source friendly, self-host option

### When NOT to pick Supabase Auth

- Not using Supabase backend (don't add it just for auth)
- Need MFA TOTP without rolling your own (Clerk has it; Supabase requires plumbing)

### Deep Dive

**RLS (Row-Level Security)** lets you define `auth.uid()`-based policies in Postgres:

```sql
CREATE POLICY "users can only read their own data"
ON profiles FOR SELECT
USING (auth.uid() = id);
```

The Supabase client passes the session JWT on every request; RLS enforces server-side.

### Common Pitfalls (Supabase Auth)

- **Missing `react-native-url-polyfill/auto`** — auth flows that depend on URL parsing fail.
- **`detectSessionInUrl: true`** — RN has no URL bar; set false.
- **Storing the session anywhere other than via the SecureStore adapter** — security risk.

---

## Option C — Auth0

### Install

```bash
npx expo install react-native-auth0
```

Auth0 needs a custom dev client (not Expo Go) because of native config plugin requirements.

### Quick Pattern

`app.json`:

```json
{
  "expo": {
    "plugins": [
      [
        "react-native-auth0",
        { "domain": "your-tenant.auth0.com" }
      ]
    ]
  }
}
```

```tsx
import { Auth0Provider, useAuth0 } from 'react-native-auth0';

<Auth0Provider domain="your-tenant.auth0.com" clientId="...">
  <Stack />
</Auth0Provider>
```

Sign in:

```tsx
const { authorize, user, getCredentials } = useAuth0();
await authorize({ scope: 'openid profile email' });
const credentials = await getCredentials();
```

### When to pick Auth0

- Enterprise customers requiring SAML/SSO
- Regulated industries needing certified auth provider
- Complex compliance (HIPAA, FedRAMP)

### When NOT to pick Auth0

- Greenfield consumer app — overkill and expensive at scale
- Want fast iteration on auth UX

### Deep Dive

Auth0's value is enterprise integrations (SAML, Active Directory, custom rules engine). The RN SDK is solid but the price scales aggressively with MAUs.

### Common Pitfalls (Auth0)

- **Trying to use Expo Go** — won't work, native config plugin required.
- **Underestimating cost** at scale — Auth0 pricing climbs fast above the free tier.

---

## Option D — Better Auth

### Install

Better Auth is a backend library; the RN side calls its HTTP endpoints. Install the client helper:

```bash
npx expo install better-auth
```

You also need a Node backend (Express, Hono, Next.js, etc.) running `better-auth`.

### Quick Pattern

Backend (e.g., Hono):

```ts
import { betterAuth } from 'better-auth';
import { expoClient } from 'better-auth/client/plugins';

export const auth = betterAuth({
  database: /* your db adapter */,
  emailAndPassword: { enabled: true },
  socialProviders: { google: { clientId, clientSecret } },
  plugins: [expoClient()],
});
```

RN client:

```ts
import { createAuthClient } from 'better-auth/react';
import { expoClient } from 'better-auth/client/plugins';

export const authClient = createAuthClient({
  baseURL: process.env.EXPO_PUBLIC_AUTH_BACKEND_URL!,
  plugins: [expoClient()],
});
```

Sign in:

```ts
await authClient.signIn.email({ email, password });
```

### When to pick Better Auth

- Want full ownership of auth code and data
- Self-hosted requirement
- TypeScript-first, type-safe API across client and server
- No vendor lock-in

### When NOT to pick Better Auth

- Don't have a Node backend or aren't comfortable running one
- Need pre-built UI components (Better Auth is headless)
- Greenfield app where you'd rather pay than maintain auth

### Deep Dive

Better Auth ships plugins for organizations, 2FA, magic links, OAuth providers, passkeys. The Expo plugin handles redirect URIs and SecureStore session storage.

### Common Pitfalls (Better Auth)

- **Underestimating Node backend ops** — you own incident response.
- **Misconfigured `baseURL`** — auth endpoints fail silently in production.

---

## Option E — Firebase Auth

### Install

```bash
npx expo install @react-native-firebase/app @react-native-firebase/auth
```

Requires native config (`google-services.json`, `GoogleService-Info.plist`).

### Quick Pattern

```tsx
import auth from '@react-native-firebase/auth';

await auth().signInWithEmailAndPassword(email, password);

auth().onAuthStateChanged((user) => {
  // user is null when signed out
});
```

### When to pick Firebase Auth

- Already using Firebase (Firestore, FCM, Crashlytics)
- Need anonymous auth (easy with Firebase)
- Need phone auth at scale

### When NOT to pick Firebase Auth

- Not using Firebase elsewhere
- Want first-class Expo managed-workflow experience (Firebase needs config plugins, custom dev client)
- Vendor-lock-in concerns

### Deep Dive

Firebase Auth pairs naturally with Firestore RLS-equivalent (security rules). If you're already on Firebase, the integration story is best-in-class. Standalone, it's just another auth provider.

### Common Pitfalls (Firebase Auth)

- **Mixing `@react-native-firebase/auth` with `firebase` web SDK** — they're separate; don't import both.
- **Native config files in repo** — `google-services.json` and `GoogleService-Info.plist` shouldn't be in version control if they contain secrets (per Firebase: usually safe, but verify with your security team).

---

## Cross-Option Notes

- **Tokens always go to `expo-secure-store`** — all options above support this via official adapters.
- **Auth state mirroring to client state** — pattern is the same regardless of provider: subscribe to provider's auth state, mirror into Zustand/Jotai/RTK for non-React consumers.
- **Session expiration handling** — wrap your API client so 401 triggers sign-out and redirect to `/(auth)/sign-in`.
- **Biometric re-auth** is provider-agnostic — use `expo-local-authentication` for sensitive actions.
- **Switching auth providers** = user migration. Plan the migration before, not after.
