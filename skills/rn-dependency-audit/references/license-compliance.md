# License Compliance

## Why this matters for RN apps

Closed-source apps distributed via the App Store / Play Store can be required by license terms to:

- Open-source parts of the app (GPL, AGPL).
- Distribute source on request (LGPL — gray area for statically-linked native modules).
- Stop distributing entirely (SSPL is often incompatible with proprietary mobile distribution depending on use).
- Display attribution screens (MIT, BSD, Apache-2.0, ISC — usually mandatory text in an "Open Source Licenses" screen).

Apple and Google do not block these at submission, but they create real legal exposure. Catch them before release.

## Run the scan

```bash
# Install once
npm install -g license-checker-rseidelsohn

# Production deps only — devDependencies don't ship
license-checker-rseidelsohn --production --json > licenses.json

# Summary table for review
license-checker-rseidelsohn --production --summary
```

For Expo projects, `--production` is usually the right scope. Build tooling (Babel, Metro plugins) is dev-only and does not ship inside the IPA/AAB.

## Classify findings

| License | Distribution OK for closed-source mobile app? | Required action |
|---|---|---|
| MIT, BSD-2-Clause, BSD-3-Clause, ISC, Apache-2.0, Unlicense, 0BSD, CC0-1.0 | Yes | Include attribution in an in-app Licenses screen |
| MPL-2.0 | Yes, file-level copyleft | OK if you don't modify the MPL-licensed file. If you do, that file must be open-source. |
| LGPL-2.1, LGPL-3.0 | Gray for statically-linked native modules | Flag for legal. RN's native module model is closer to static linking than dynamic. |
| GPL-2.0, GPL-3.0 | **No** for closed-source distribution | Replace the dep or open-source the entire app. |
| AGPL-3.0 | **No** for closed-source distribution (even more aggressive than GPL) | Replace immediately. |
| SSPL-1.0 | Depends — often incompatible with mobile app distribution | Flag for legal. |
| BUSL-1.1 | Depends on the change date and use case | Flag for legal. |
| "UNKNOWN" / no SPDX | Treat as **No** until resolved | Open an issue on the package, find a fork with a clear license, or replace. |

## RN-specific gotchas

### Indirect copyleft via transitives

A direct dep with an MIT license may pull in a GPL transitive. The scanner flags both — read carefully.

```bash
# Show dep tree filtered to a problem package
npm ls <gpl-package>
```

Often the fix is to bump or replace the *direct* dep that pulled in the GPL transitive.

### React Native itself

RN is MIT-licensed. Expo SDK is MIT. Hermes is MIT. The core stack is clear; problems come from feature additions.

### Common RN deps to watch

| Package | License | Notes |
|---|---|---|
| `react-native-vector-icons` | MIT, but font files have their own licenses (e.g., FontAwesome Free is CC-BY 4.0) | Include font attribution separately |
| `react-native-maps` | MIT (the wrapper), but underlying Google Maps SDK has its own terms | Confirm Google Maps Platform Terms compliance |
| Anything with `gpl` in its name on npm | GPL or AGPL — almost always blocking | Avoid |

### Vendor SDK terms beyond OSS licenses

Vendor SDKs (Sentry, Stripe, Firebase) are MIT/Apache the package, but the **service terms** of the vendor may impose obligations (data residency, sub-processor disclosure, user consent). These do not appear in any license scan — note them separately if the audit is part of a broader compliance review.

## Generate the attribution screen

For every MIT/BSD/Apache/ISC dep that ships, the license requires attribution. Generate the screen content automatically:

```bash
license-checker-rseidelsohn --production \
  --customPath license-template.json \
  --json > attribution.json
```

`license-template.json`:
```json
{
  "name": "",
  "version": "",
  "licenses": "",
  "publisher": "",
  "licenseText": ""
}
```

Render `attribution.json` inside an in-app "Open Source Licenses" screen, reachable from Settings. Apple's `NSAcknowledgments` and a Settings entry on Android are both acceptable surfaces.

## Suppression / acceptance

If legal explicitly accepts a borderline case (e.g., LGPL native dep), record:

```
# LICENSE_DECISIONS.md
- 2026-05-24: <package>@<version> — LGPL-3.0
  Decision: Accept. Linked dynamically via Expo Modules API; legal review ticket SEC-1234.
  Reviewer: <name>
  Re-review: 2027-05-24
```

Never accept GPL or AGPL on a closed-source app without explicit, dated legal sign-off attached.

## Verification

After remediation:

1. `license-checker-rseidelsohn --production --summary` shows only acceptable licenses.
2. The in-app Licenses screen renders all attributions.
3. `LICENSE_DECISIONS.md` documents any acceptances.
4. CI rejects new GPL/AGPL/SSPL deps on merge.

## CI integration

```yaml
- name: License scan
  run: |
    npx license-checker-rseidelsohn --production \
      --failOn "GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0;SSPL-1.0" \
      --excludePackages "$(cat .license-allowlist.txt | tr '\n' ';')"
```

The allowlist file pins versions of explicitly accepted exceptions.
