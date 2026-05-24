# On-Device Storage Audit

## The rule

| Data class | Storage | Why |
|---|---|---|
| Auth tokens (access + refresh), session IDs | `expo-secure-store` | Backed by iOS Keychain / Android Keystore. Hardware-backed on modern devices. |
| Encryption keys | `expo-secure-store` | Same reason. Never derive a key and store it in MMKV. |
| PII (email, name, DOB, address) where the app must work offline | MMKV with `encryptionKey` from `expo-secure-store` | MMKV is fast but plaintext on disk by default. The encryption key itself must live in Keychain/Keystore. |
| User preferences, feature flags, non-sensitive cache | MMKV or AsyncStorage | Plaintext is fine; assume the device owner can read it. |
| Server-side query cache (TanStack Query persistence) | MMKV persister, **excluding** sensitive keys | Use `dehydrate` with a filter to drop queries containing tokens or PII. |
| Anything subject to HIPAA / PCI / GDPR sensitive categories | `expo-secure-store` + backend-side encryption | And consult legal before storing on device at all. |

This is the only rule the agent enforces. Every finding in this audit reduces to *the wrong data class is in the wrong storage*.

## Scan procedure

### 1. Find every storage call

```bash
# expo-secure-store usage
grep -rn "SecureStore\.\|expo-secure-store" --include="*.ts" --include="*.tsx" \
  --exclude-dir=node_modules .

# MMKV usage
grep -rn "from ['\"]react-native-mmkv['\"]\|new MMKV\|\.set(\|\.getString(\|\.getNumber(" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules . | grep -i mmkv

# AsyncStorage usage
grep -rn "@react-native-async-storage/async-storage\|AsyncStorage\." \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .

# Zustand persist
grep -rn "persist(" --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .
```

### 2. For each storage call, identify what is stored

Open each file and classify the keys/values:

- Look at the key name and the value type.
- Trace where the value comes from — auth response, user input, server data.
- Map it against the rule table above.

### 3. Common findings

#### Token in AsyncStorage or unencrypted MMKV

```ts
// FOUND
await AsyncStorage.setItem('accessToken', response.token);

// or
storage.set('refreshToken', token);
```

**Severity: Critical.** Tokens give an attacker the user's session. On a jailbroken/rooted device or via backup extraction, plaintext storage is trivially accessible.

**Fix:**
```ts
import * as SecureStore from 'expo-secure-store';
await SecureStore.setItemAsync('accessToken', response.token, {
  keychainAccessible: SecureStore.WHEN_UNLOCKED_THIS_DEVICE_ONLY,
});
```

`WHEN_UNLOCKED_THIS_DEVICE_ONLY` prevents the token from syncing via iCloud Keychain and from being readable while the device is locked.

#### Zustand persist storing auth state in AsyncStorage

```ts
// FOUND
export const useAuthStore = create(
  persist(
    (set) => ({ user: null, token: null, setAuth: (...) => ... }),
    { name: 'auth', storage: createJSONStorage(() => AsyncStorage) }
  )
);
```

**Severity: Critical.** `token` is now in AsyncStorage in plaintext.

**Fix:** split the store. Persist non-sensitive fields (`user.id`, `user.preferences`) to MMKV; keep tokens in SecureStore only, loaded on app start.

```ts
// Persisted (non-sensitive)
export const useAuthStore = create(persist(
  (set) => ({ userId: null, preferences: {}, ... }),
  { name: 'auth', storage: createJSONStorage(() => mmkvStorage) }
));

// In-memory only, hydrated from SecureStore on app boot
export const useSession = create((set) => ({ token: null, setToken: ... }));
```

#### MMKV without an encryption key, storing PII

```ts
// FOUND
const storage = new MMKV(); // no encryption
storage.set('userProfile', JSON.stringify({ email, dob, ssn }));
```

**Severity: High** (Critical if regulated data like SSN, health, or payment info).

**Fix:**
```ts
import * as SecureStore from 'expo-secure-store';

let encryptionKey = await SecureStore.getItemAsync('mmkv-key');
if (!encryptionKey) {
  encryptionKey = randomKey(); // 32 bytes, base64
  await SecureStore.setItemAsync('mmkv-key', encryptionKey);
}

const storage = new MMKV({ id: 'app', encryptionKey });
```

If the data is regulated (HIPAA/PCI), the next question is *should this be on the device at all?* — escalate to the user.

#### TanStack Query persister leaking auth queries

```ts
// FOUND
persistQueryClient({ queryClient, persister: createSyncStoragePersister({ storage: mmkv }) });
```

If any query response contains tokens, refresh data, or PII, those land in MMKV.

**Fix:** filter on dehydrate:
```ts
persistQueryClient({
  queryClient,
  persister: createSyncStoragePersister({ storage: mmkv }),
  dehydrateOptions: {
    shouldDehydrateQuery: (query) =>
      !query.queryKey.some((k) => typeof k === 'string' && /auth|token|session/i.test(k)),
  },
});
```

#### Logging tokens / PII to the console or analytics

```bash
grep -rn "console\.log\|Sentry\.\|posthog\.\|analytics\." \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules . \
  | grep -iE "token|password|secret|email|jwt"
```

**Severity: High** if it ships to a third party (Sentry, PostHog). Sentry breadcrumbs are uploaded with every error event.

**Fix:** configure Sentry `beforeSend` and `beforeBreadcrumb` to scrub fields. Never log tokens at all.

## What to check per platform

### iOS

- `keychainAccessible` is set on every `SecureStore` call. The default `WHEN_UNLOCKED` allows iCloud Keychain sync — usually wrong for tokens.
- App is excluded from iCloud backup if the data must not leave the device. Set `NSURLIsExcludedFromBackupKey` via a config plugin if needed.

### Android

- `expo-secure-store` uses AES-256 with the Android Keystore. On API < 23 fallback uses SharedPreferences — flag if `minSdkVersion` is below 23.
- `android:allowBackup` in the manifest. For apps handling sensitive data, set `false` via a config plugin:
  ```json
  // app.json
  { "expo": { "android": { "allowBackup": false } } }
  ```

## Verification

After remediation:

1. `npx tsc --noEmit` passes (storage refactors often miss types).
2. App boots and the user can sign in / sign out cleanly — session restore must still work.
3. Clear app storage and confirm no orphaned plaintext tokens remain:
   ```bash
   # iOS simulator
   xcrun simctl get_app_container booted <bundle-id> data
   # then inspect Library/Preferences/ and any MMKV files
   ```
4. Re-run the grep scans — no `accessToken`/`refreshToken` should appear in AsyncStorage or plain MMKV call sites.
