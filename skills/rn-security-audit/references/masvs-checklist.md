# OWASP MASVS L1 Pre-Submission Checklist

A condensed, Expo-RN-specific version of the OWASP Mobile Application Security Verification Standard Level 1. Run this before App Store / Play Store submission and before responding to vendor security questionnaires.

This is a checklist, not a deep dive — each row links to the detailed reference file that has the actual scan procedure and fix patterns.

L1 ("Standard Security") is the baseline for any production app. L2 ("Defense-in-Depth") is required for apps handling regulated data (health, payments, government); if the user is in L2 territory, flag it and escalate to Security Engineer for a deeper engagement.

## MASVS-STORAGE

| Control | Check | Reference |
|---|---|---|
| Sensitive data not in shared storage | No tokens or PII in AsyncStorage or unencrypted MMKV | [secure-storage.md](secure-storage.md) |
| Sensitive data not in app backups | `allowBackup: false` on Android for sensitive apps; iCloud backup exclusion on iOS | [secure-storage.md](secure-storage.md) + [native-permissions.md](native-permissions.md) |
| Sensitive data not in logs | No `console.log` of tokens, passwords, emails, or PII; Sentry `beforeSend` scrubs | [secure-storage.md](secure-storage.md) |
| Sensitive data wiped on logout | `SecureStore.deleteItemAsync` for every key on sign-out; query cache cleared | Manual — verify the `signOut` implementation |

## MASVS-CRYPTO

| Control | Check |
|---|---|
| No custom crypto | Grep for `crypto-js`, `node-forge`, hand-rolled `AES` — flag any case where the app implements its own encryption rather than relying on `expo-secure-store` / platform APIs |
| Strong randomness | Any key generation uses `expo-crypto` `getRandomBytes`, never `Math.random()` |
| No hardcoded keys | Bundle secret scan (see [bundle-secrets.md](bundle-secrets.md)) confirms no embedded keys |

```bash
grep -rn "Math\.random\(\).*key\|crypto-js\|node-forge" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .
```

## MASVS-AUTH

| Control | Check |
|---|---|
| Session tokens stored in Keychain/Keystore | `expo-secure-store`, not MMKV/AsyncStorage |
| Refresh tokens rotated on use | Confirm with backend team that refresh tokens are single-use |
| Biometric re-auth for sensitive actions | Payments, account changes, large transfers gated by `expo-local-authentication` |
| OAuth uses PKCE, not client secret | `expo-auth-session` with `useAutoDiscovery` + `usePKCE: true` |
| No magic-link token consumed client-side | Token POSTed to backend for exchange (see [deep-links.md](deep-links.md)) |

## MASVS-NETWORK

| Control | Check |
|---|---|
| All network traffic is HTTPS | `NSAllowsArbitraryLoads: false`, `usesCleartextTraffic: false` ([native-permissions.md](native-permissions.md)) |
| Certificate validation not disabled | Grep for `rejectUnauthorized: false`, custom `trustAllCerts`, `fetch` config that disables TLS verification |
| Certificate pinning for high-value apps | Required for payments/health. Use `react-native-ssl-pinning` or platform network security config |
| WebView blocks mixed content | `mixedContentMode: "never"` ([webview-hardening.md](webview-hardening.md)) |

```bash
grep -rn "rejectUnauthorized\s*:\s*false\|trustAllCerts" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules .
```

## MASVS-PLATFORM

| Control | Check |
|---|---|
| Exported components are intentional | Audit Android `exported: true` activities/receivers from config plugins |
| Deep links validate input | Every `useLocalSearchParams` consumer parses via Zod ([deep-links.md](deep-links.md)) |
| WebView has hardened defaults | Per [webview-hardening.md](webview-hardening.md) |
| App does not unnecessarily grant permissions | Per [native-permissions.md](native-permissions.md) |
| App does not expose sensitive functionality via IPC | No custom intents that trigger privileged actions without auth check |

## MASVS-CODE

| Control | Check |
|---|---|
| Dependencies are current | `npm outdated` returns no major version drift on security-critical packages | See `../rn-dependency-audit/SKILL.md` |
| No known-vulnerable dependencies | `npm audit` clean for `high` and `critical` | Same |
| App is built in release mode for production | EAS profile `production` has `developmentClient: false`, `distribution: store` |
| Source maps not shipped to stores | EAS build does not upload source maps inside the IPA/AAB (upload to Sentry separately) |
| Debug logging disabled in production | `__DEV__` gates around every `console.*` |

```bash
grep -rn "console\.\(log\|warn\|error\|info\|debug\)" \
  --include="*.ts" --include="*.tsx" --exclude-dir=node_modules . | grep -v "__DEV__"
```

## MASVS-RESILIENCE (L2 — flag if applicable)

L1 does not require resilience controls. If the app handles regulated data, flag for L2:

- Jailbreak / root detection (`jail-monkey` or equivalent)
- Anti-tampering checks (signature verification on launch)
- Anti-debugging (production builds detect and exit if a debugger is attached)
- Hermes bytecode does not count as obfuscation — flag this explicitly to stakeholders who assume it does

If the user is shipping a banking, health, or government app with no resilience controls, raise it as a finding for a Security Engineer follow-up rather than attempting to implement these here. They are easy to do wrong.

## Pre-submission verdict

Produce a one-page summary in this format:

```
App: <name>
Audit date: <YYYY-MM-DD>
MASVS Level targeted: L1 | L2

Controls passing: X / Y
Critical findings: <count>
High findings: <count>
Medium findings: <count>

Recommendation: SAFE TO SUBMIT | FIX BEFORE SUBMIT | ESCALATE

Notes:
- <any L2-relevant gaps, even if app is L1>
- <any finding the user explicitly chose to accept>
```

Attach the per-finding details from the individual scans. The user should be able to forward this verbatim to a security questionnaire reviewer or store reviewer.
