# SECURITY.md Template

## Purpose of this reference

`SECURITY.md` is a standard repo-root file that GitHub renders under the **Security** tab and surfaces in the "Report a vulnerability" flow. For an RN/Expo project it does two things:

1. **External** — tells security researchers how to report issues, what's in scope, and what your response SLA is.
2. **Internal** — becomes the persistent memory between audits. The two audit skills (`rn-security-audit`, `rn-dependency-audit`) reference this file so each audit doesn't re-debate already-accepted risks or re-flag already-suppressed CVEs.

Without this file, every audit re-discovers the same standing decisions. With it, the next audit is faster because the prior conclusions are written down.

## When to write or update it

- **First audit on a project**: write the file from this template before reporting findings. The Accepted Risks and Suppressed CVEs sections start empty.
- **After every audit**: append any newly accepted risks or new CVE suppressions.
- **Before store submission**: confirm Supported Versions and Reporting contact are current.
- **When the team changes**: update on-call rotation in Incident Response section.

## Placement

Write to `SECURITY.md` at the repository root. GitHub auto-detects it. Do not nest it under `docs/` — the integration with the Security tab requires the canonical location.

## Template

Copy the block below into `SECURITY.md`. Replace every `{{placeholder}}`. Sections with example entries are illustrative — replace with real entries from the project's audit history.

```markdown
# Security Policy

Last reviewed: {{YYYY-MM-DD}}
Maintained by: {{security owner role, e.g., "Platform team"}}

## Supported Versions

Security patches are issued for the following App Store / Play Store versions:

| Version | Supported |
|---|---|
| {{current production}} | Yes |
| {{previous minor}} | Yes (security fixes only) |
| Older | No — users prompted to update on launch |

Mobile users cannot always be force-upgraded. The app does a version check on launch and surfaces an in-app prompt when the user is on a version older than the supported window. Critical security fixes also use EAS Update OTA where the change fits within EAS Update's runtime-version constraints.

## Reporting a Vulnerability

Email: {{security@yourcompany.com}}
PGP key (fingerprint): {{0000 0000 0000 0000 0000  0000 0000 0000 0000 0000}}
Key download: {{https://yourcompany.com/.well-known/security-pgp.asc}}

Please include:
- A description of the issue and its impact
- Steps to reproduce (include app version, OS, device)
- Any proof-of-concept code or screenshots

Do **not** open public GitHub issues for security reports.

### Response SLA

| Severity | Acknowledge | Initial assessment | Fix or mitigation |
|---|---|---|---|
| Critical | 24h | 72h | 7 days |
| High | 72h | 7 days | 30 days |
| Medium | 7 days | 30 days | 90 days |
| Low | 14 days | 60 days | Next release |

Coordinated disclosure window: 90 days from report. We will request an extension if a fix requires App Store / Play Store review time that pushes past 90 days; we will publicly credit the reporter unless they request anonymity.

## Scope

### In scope

- The production iOS and Android app binaries distributed via the App Store and Play Store
- EAS Update OTA payloads served to production users
- Deep link and universal link handlers
- Backend endpoints called by the app (forwarded to the API team if outside this repo)
- Native modules and config plugins included in the production build

### Out of scope

- Jailbroken / rooted device exploits without an additional vulnerability
- Social engineering of support, sales, or other staff
- Attacks requiring physical access to an unlocked device
- Staging or development build variants
- Third-party SDKs (report directly to the vendor; we will assist coordination)
- Denial-of-service of public marketing pages

## Known Non-Issues

Items frequently reported that we have evaluated and accepted:

| Reported as | Why it's not an issue |
|---|---|
| "API key visible in JS bundle" | Only `EXPO_PUBLIC_*` keys ship in the bundle, and every one is intentionally public (e.g., Stripe `pk_live_*`, Supabase anon key, Sentry DSN). Secret keys live server-side. See bundle-secrets audit report dated {{YYYY-MM-DD}}. |
| "Hermes bytecode can be decompiled" | Hermes is a performance optimization, not obfuscation. We do not claim or rely on it for confidentiality. |
| "App can be installed on jailbroken devices" | Our threat model assumes the device is potentially compromised. Sensitive operations require server-side validation; client-side jailbreak detection is not a security control we rely on. |

(Add new entries here as they come up in reports — saves time on every future reviewer.)

## Accepted Risks Registry

Findings the team has explicitly chosen to ship with. Each entry must have a re-review date no more than 12 months out.

| Finding | Severity | Accepted on | Reviewer | Re-review by | Rationale |
|---|---|---|---|---|---|
| Example: No certificate pinning for {{api.yourapp.com}} | Medium | 2026-05-24 | {{Name}} | 2027-05-24 | Non-financial data, TLS 1.2+ enforced, pinning increases ops risk during cert rotation. Re-evaluate if payment data is added. |

(Empty rows are fine — add as audits produce decisions.)

## Suppressed CVEs

Cross-reference with `osv-scanner.toml` `[[IgnoredVulns]]` entries. Every suppression must have an `ignoreUntil` date no more than 90 days out and a reachability rationale.

| Advisory ID | Package | Suppressed on | Suppressed until | Reason |
|---|---|---|---|---|
| Example: GHSA-xxxx-xxxx-xxxx | some-transitive@1.2.3 | 2026-05-24 | 2026-08-24 | Vulnerable function is not invoked from `src/`. Reachability analysis in PR #{{number}}. Awaiting upstream patch tracked in {{repo}}#{{issue}}. |

When the `ignoreUntil` date passes, the CI suppression-expiry job (see `rn-dependency-audit/references/ci-integration.md`) will fail until the entry is renewed or removed.

## Incident Response

### Leaked secret in a shipped bundle

1. **Rotate the credential** in the vendor dashboard immediately — do not wait for the next release.
2. Identify the scope of access the leaked credential had (read-only, write, admin).
3. Pull vendor audit logs for the credential's usage window — anything anomalous is a confirmed incident, not just an exposure.
4. Remove the credential from source.
5. If the credential was committed to git, force-pushing a rewrite is **not** a fix (the value remains in the repo's clone history and any forks). The only fix is rotation.
6. Ship a release with the rotated credential. Use EAS Update if the change fits.
7. Write a brief post-incident note in this file under the date.

### Compromised dependency (CVE disclosure, malicious publish)

1. Confirm the project is affected (`npm ls <package-name>`).
2. Apply `overrides` (`package.json`) to force a patched version, or replace the dep.
3. If a production release is currently shipping the vulnerable version, evaluate EAS Update vs full store resubmission.
4. Run `rn-dependency-audit` to confirm no related deps are also affected.
5. Update the Suppressed CVEs section if a temporary suppression is required.

### Compromised EAS account or signing credential

1. Revoke the EAS access token via the Expo dashboard.
2. Rotate Apple Developer team passwords and any shared App Store Connect API keys.
3. Rotate Android keystore credentials in EAS secrets.
4. Audit recent EAS builds and submissions for unauthorized activity.
5. If a submission was made by an unauthorized actor, contact Apple / Google immediately — they have a process for removing compromised builds.

### On-call contacts

| Role | Contact | Hours |
|---|---|---|
| Security on-call | {{pager / phone}} | 24/7 |
| Platform engineering | {{contact}} | Business hours |
| Apple Developer admin | {{contact}} | Business hours |
| Google Play admin | {{contact}} | Business hours |

## Build Reproducibility

To reproduce a production build for verification:

```bash
# Use the exact Node version
nvm use $(cat .nvmrc)

# Install deps from lockfile (no mutations)
npm ci

# Set the env vars marked "needed for repro" below
export EXPO_PUBLIC_API_URL={{value}}
# Note: secret env vars are NOT needed for a binary-equivalent repro

# Build with the production profile
npx eas build --platform ios --profile production --local
npx eas build --platform android --profile production --local
```

The local build should produce an IPA / AAB whose JS bundle (`dist/_expo/static/js/`) is byte-identical to the store build. Hash mismatches in the native binary are expected (signing identity differs) but the JS bundle should match.

## Disclosure History

A running log of resolved security reports. Adds a CVE reference if one was assigned.

| Date | Severity | Summary | Fix shipped in | Credit |
|---|---|---|---|---|
| (empty) | | | | |
```

## How the audit skills use this file

When running `rn-security-audit` or `rn-dependency-audit`:

1. **Before scanning**, read `SECURITY.md` if it exists. Use the Known Non-Issues, Accepted Risks Registry, and Suppressed CVEs sections to avoid re-flagging already-decided findings.
2. **During reporting**, classify findings as one of:
   - New finding → report normally
   - Matches an entry in Known Non-Issues → omit from report
   - Matches an Accepted Risks entry that hasn't hit its re-review date → omit from report
   - Matches an Accepted Risks entry past its re-review date → report as "re-review due" with the original rationale quoted
   - Matches a Suppressed CVE entry → omit unless `ignoreUntil` has passed
3. **After remediation**, propose updates to `SECURITY.md` for any new accepted risks or suppressions. Do not silently add entries — the user must approve each one.

## Verification

After writing or updating `SECURITY.md`:

1. GitHub renders it under the repo's **Security** tab (push to verify).
2. The "Report a vulnerability" button on GitHub uses the email from the Reporting section.
3. Every date in the file is in `YYYY-MM-DD` format and is interpretable.
4. Every entry in Accepted Risks has a `Re-review by` date no more than 12 months from today.
5. Every entry in Suppressed CVEs has an `ignoreUntil` date no more than 90 days from today.
6. The `osv-scanner.toml` suppression list and the Suppressed CVEs table are in sync.
