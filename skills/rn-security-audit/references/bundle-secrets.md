# Bundle Secret Scan

## What you are looking for

Anything sensitive that ships inside the JS bundle. The bundle lives in the IPA/AAB and can be extracted in under a minute by anyone who downloads the app. Hermes bytecode is not protection — `hermes-dec` and `hbcdump` recover readable JS.

Common leaks:

- Backend API keys with broad scope (Supabase service role, Firebase admin, AWS access keys)
- Stripe / payment processor **secret** keys (only the publishable `pk_live_*` should ever ship)
- Third-party SDK secrets that the vendor explicitly marks "server-only"
- OAuth client secrets for confidential clients (mobile apps must use PKCE, not client secrets)
- Webhook signing secrets
- Private keys (`-----BEGIN PRIVATE KEY-----`, JWK with `d` field present)
- Hardcoded admin credentials, test accounts left in source
- Backend hostnames that should not be public (internal staging URLs)

## Scan procedure

### 1. Build the bundle locally

```bash
# Production export, both platforms
npx expo export --platform all --output-dir dist
```

This produces the same bundle EAS would ship. The JS lives under `dist/_expo/static/js/`.

### 2. Scan the bundle with `trufflehog`

```bash
# Install once
brew install trufflehog

# Scan the exported bundle directory
trufflehog filesystem dist/ --only-verified --json > security-bundle-scan.json
```

`--only-verified` filters to credentials TruffleHog can confirm against the live API. Unverified hits go in a separate pass:

```bash
trufflehog filesystem dist/ --json > security-bundle-scan-all.json
```

### 3. Scan the source tree as well

The bundle scan catches what shipped; the source scan catches what is queued to ship.

```bash
trufflehog filesystem . --exclude-paths .trufflehogignore --json > security-source-scan.json
```

`.trufflehogignore` should exclude `node_modules/`, `ios/`, `android/`, `dist/`, `.expo/`.

### 4. Targeted greps for RN-specific leaks

```bash
# Stripe secret keys (should never appear)
grep -rn "sk_live_\|sk_test_" --include="*.ts" --include="*.tsx" --include="*.js" .

# AWS access keys
grep -rEn "AKIA[0-9A-Z]{16}" --include="*.ts" --include="*.tsx" --include="*.js" .

# Generic high-entropy strings near auth keywords
grep -rEn "(apiKey|api_key|secret|token|password)\s*[:=]\s*['\"][A-Za-z0-9+/=_-]{20,}['\"]" \
  --include="*.ts" --include="*.tsx" --include="*.js" \
  --exclude-dir=node_modules --exclude-dir=ios --exclude-dir=android .

# Firebase service account fragments
grep -rn "private_key_id\|client_email.*iam.gserviceaccount" \
  --include="*.json" --include="*.ts" --include="*.tsx" .
```

### 5. Audit `EXPO_PUBLIC_*` env vars

Any env var prefixed `EXPO_PUBLIC_` is inlined into the bundle at build time. Treat them as public.

```bash
# Find every EXPO_PUBLIC_ reference
grep -rEn "EXPO_PUBLIC_[A-Z_]+" --include="*.ts" --include="*.tsx" --include="*.js" \
  --exclude-dir=node_modules .

# Cross-check with .env files
grep -rEn "^EXPO_PUBLIC_" .env* 2>/dev/null
```

For each match, ask: *would a competitor or attacker reading this string gain anything?* If yes, it does not belong in `EXPO_PUBLIC_*` — move it server-side and call a backend endpoint instead.

### 6. Audit `app.json` / `app.config.js` extras

```bash
grep -E '"(extra|ios|android)"' app.json app.config.js app.config.ts 2>/dev/null
```

Anything under `expo.extra` ships in the bundle via `Constants.expoConfig.extra`. Same rule: assume public.

## What to do with findings

| Finding | Required action |
|---|---|
| Verified live secret in bundle | **Rotate immediately**, then remove from source. Rotation is non-negotiable — even a 5-minute exposure on the App Store is a full breach. |
| Verified live secret in source (not yet shipped) | Remove, rewrite git history if already committed, rotate as precaution. |
| Stripe `sk_*` anywhere | Treat as Critical regardless of which environment. |
| Backend URL pointing to internal/staging | Move to per-environment config, ensure prod build does not embed staging URL. |
| OAuth client secret in source | Switch to PKCE-only flow (Expo Auth Session supports this). |

Never instruct the user to "just remove it from the next build". A shipped secret is a compromised secret.

## Verification after fix

```bash
# Rebuild and rescan
rm -rf dist/
npx expo export --platform all --output-dir dist
trufflehog filesystem dist/ --only-verified --fail
```

`--fail` exits non-zero if any verified finding is present — wire this into CI to prevent regression.

## CI integration

Add to the EAS pre-build hook or a GitHub Actions job:

```yaml
- name: Bundle secret scan
  run: |
    npx expo export --platform all --output-dir dist
    docker run --rm -v "$PWD/dist:/scan" trufflesecurity/trufflehog:latest \
      filesystem /scan --only-verified --fail
```

The build fails before the IPA/AAB is ever produced.
