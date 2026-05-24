# EAS Submit (App Store & Google Play)

## Quick Command

```bash
# Submit the latest build for a profile
npx eas-cli submit --profile production --platform ios --latest
npx eas-cli submit --profile production --platform android --latest

# Or chain build + submit
npx eas-cli build --profile production --platform all --auto-submit
```

`eas.json` (submit section):

```json
{
  "submit": {
    "production": {
      "ios": {
        "appleId": "ci@example.com",
        "ascAppId": "0000000000",
        "appleTeamId": "ABCDE12345",
        "ascApiKeyId": "ABC123XYZ",
        "ascApiKeyIssuerId": "00000000-0000-0000-0000-000000000000",
        "ascApiKeyPath": "./secrets/asc-api-key.p8"
      },
      "android": {
        "serviceAccountKeyPath": "./secrets/play-service-account.json",
        "track": "internal",
        "releaseStatus": "draft",
        "changesNotSentForReview": false
      }
    }
  }
}
```

## Default Choice

### iOS

- **App Store Connect API key**, not Apple ID password. App-specific passwords work but are being phased out.
- `ascAppId` = the numeric App ID from App Store Connect → App Information.
- Submit goes to **TestFlight** by default. Promote to App Store from App Store Connect or via the CLI later.

### Android

- **Service account JSON** with **Service Account User** + **Release Manager** roles on Play Console.
- Default track `internal` → moves to `closed` or `production` from Play Console once you've validated.
- `releaseStatus: "draft"` is safest for first runs — sends to Play but doesn't make it live until you click "Send to review."

## When to Deviate

| Condition | Adjustment |
|---|---|
| Manual store upload preferred | Skip `submit` config; download artifact from `eas build:list` and upload via Transporter / Play Console |
| Multi-environment submission | Add per-env submit profiles (`staging`, `production`) with different tracks/teams |
| Enterprise iOS | Submit doesn't apply; distribute the IPA directly |

## Deep Dive

### Getting an App Store Connect API key

1. App Store Connect → Users and Access → Keys → App Store Connect API.
2. Generate a key with **Developer** role (App Manager works too but is over-privileged for CI).
3. Download the `.p8` file once — Apple does not show it again.
4. Note the **Key ID** and **Issuer ID**.

Store the `.p8` outside the repo. In CI, base64-encode it as a secret:

```bash
base64 -i asc-api-key.p8 | pbcopy
# Add to GitHub Secret: ASC_API_KEY_P8
```

In CI workflow:

```yaml
- run: echo "$ASC_API_KEY_P8" | base64 -d > secrets/asc-api-key.p8
  env:
    ASC_API_KEY_P8: ${{ secrets.ASC_API_KEY_P8 }}
- run: npx eas-cli submit --profile production --platform ios --latest --non-interactive
  env:
    EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
```

### Getting a Google Play service account

1. Play Console → Setup → API access.
2. Link a new GCP project (or existing).
3. Create service account in GCP IAM → grant Play Console access.
4. In Play Console, grant the service account **Release Manager** + **App permissions: View app information, Manage testing tracks, Release to production**.
5. Download the JSON key from GCP.

Same drill — keep the JSON out of git, base64 it into CI secrets.

### Tracks

| Track | Use |
|---|---|
| `internal` | Your team. Up to 100 testers. Fast review. |
| `alpha` | Closed alpha — invite-only via Google Groups |
| `beta` | Closed or open beta |
| `production` | Live to all users |

Always start at `internal`, promote up. Direct-to-production submits are reckless.

### `changesNotSentForReview`

```json
"android": {
  "changesNotSentForReview": false
}
```

`false` (default): Play submits the release for review immediately after upload.
`true`: Upload only; you'll click "Send to review" manually in the Console.

Set `true` for the first few releases on a new app to verify the build before triggering review.

### Release notes

Pull from `whatsnew/` files:

```
project-root/
└── whatsnew/
    ├── whatsnew-en-US     # Plain text, < 500 chars
    ├── whatsnew-es-ES
    └── whatsnew-fr-FR
```

EAS Submit picks them up automatically if present. Otherwise the previous release notes are reused (which is usually wrong).

iOS release notes go through App Store Connect — EAS Submit doesn't push them directly. Use the App Store Connect API in a follow-up step if you want full automation.

### Versioning rules to never break

| Rule | Why |
|---|---|
| `version` (SemVer) must be strictly greater than previous store version | Stores reject duplicates |
| iOS `buildNumber` strictly greater within the same version | TestFlight rejects duplicates |
| Android `versionCode` strictly greater | Play Console rejects duplicates |
| Marketing version can stay same across builds (only `buildNumber` / `versionCode` bumps) | Allows hotfix builds |

`autoIncrement: true` + `appVersionSource: "remote"` handles `buildNumber`/`versionCode` automatically — you only manage `version`.

## Common Pitfalls

- **Submitting before Apple has finished processing TestFlight build** — wait 5–15 min after build, then submit.
- **Service account missing Play Console permissions** — submit fails with cryptic API error. Always grant in both GCP *and* Play Console.
- **Auto-submit to production on every build** — disaster waiting. Default to internal/testflight; promote manually.
- **Forgetting Sentry source map upload** — production crashes are unreadable. Verify in EAS build logs.
- **Reusing `version` after a store upload** — the next build will fail to submit. Bump it.
- **Stale `eas.json` `ascAppId`** — when the app is created in App Store Connect after the first build, the ID changes. Update.
