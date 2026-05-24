# CI Integration

The point of dependency audits is to **prevent regression**, not to catch problems once. After remediating findings, wire CI to reject the same class of finding on future PRs.

## Where to wire it

For Expo projects, the relevant pipelines are:

- **GitHub Actions (or whichever CI)** — gates PR merges
- **EAS Build pre-install hook** — gates the actual release artifact
- **Local pre-commit / pre-push hooks** (optional, lighter checks)

Run lightweight checks in CI on every PR; heavier checks (full OSV scan, license diff) on PR + nightly.

## Recommended workflow

A single `.github/workflows/dependency-audit.yml`:

```yaml
name: dependency-audit

on:
  pull_request:
    paths:
      - 'package.json'
      - 'package-lock.json'
      - 'yarn.lock'
  schedule:
    - cron: '0 12 * * *'  # daily nightly run
  workflow_dispatch:

jobs:
  cve:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: actions/setup-node@v4
        with: { node-version: 'lts/*', cache: 'npm' }
      - run: npm ci

      - name: npm audit (production only)
        run: npm audit --omit=dev --audit-level=high

      - name: OSV scanner
        uses: google/osv-scanner-action@v1
        with:
          scan-args: |
            --lockfile=package-lock.json
            --recursive

  licenses:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 'lts/*', cache: 'npm' }
      - run: npm ci
      - name: License scan (block GPL/AGPL/SSPL)
        run: |
          npx license-checker-rseidelsohn --production \
            --failOn "GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0;SSPL-1.0"

  lockfile:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }

      - name: Lockfile in sync with package.json
        run: npm ci --dry-run

      - name: Reject package.json change without lockfile update
        run: |
          if git diff --name-only origin/${{ github.base_ref }} HEAD | grep -q "^package.json$"; then
            if ! git diff --name-only origin/${{ github.base_ref }} HEAD | grep -q "^package-lock.json$"; then
              echo "package.json changed but package-lock.json did not"
              exit 1
            fi
          fi

      - name: Reject non-registry resolutions
        run: |
          if grep -E '"resolved":' package-lock.json \
            | grep -v 'registry.npmjs.org' \
            | grep -v 'github:' \
            | grep .; then
            echo "Non-standard registry resolution detected"
            exit 1
          fi
```

## Bundle secret scan (related, runs in same pipeline)

This belongs to `../../rn-security-audit/references/bundle-secrets.md` but pairs well with the dependency audit pipeline:

```yaml
  secrets:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: actions/setup-node@v4
        with: { node-version: 'lts/*', cache: 'npm' }
      - run: npm ci
      - name: Build production bundle
        run: npx expo export --platform all --output-dir dist
      - name: Scan bundle with TruffleHog
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./dist
          extra_args: --only-verified --fail
```

## EAS Build pre-install hook

EAS runs `eas-build-pre-install` from `package.json` `scripts` before installing deps in the build container. Use this for the last-line check:

```json
{
  "scripts": {
    "eas-build-pre-install": "npm audit --omit=dev --audit-level=critical"
  }
}
```

Keep it lightweight — EAS builds are expensive to fail; only block on **critical** findings here. PR-level CI handles the broader gate.

## Suppression governance

Every suppression added to `osv-scanner.toml`, `audit-ci.jsonc`, or `LICENSE_DECISIONS.md` must:

- Have an `ignoreUntil` date (default 90 days)
- Reference a written reason (incident ID, reachability analysis, legal sign-off)
- Be reviewed when it expires

A CI job that fails when a suppression has expired:

```yaml
  suppression-expiry:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check expired suppressions
        run: node scripts/check-suppression-expiry.js
```

The script reads `osv-scanner.toml`, parses `ignoreUntil`, fails if any have passed.

## Reporting

Wire the daily nightly run to post a summary into a Slack channel (or whichever channel the team monitors). Format:

```
[dep-audit] <repo> nightly: 0 critical, 1 high, 4 medium
- HIGH: <CVE-ID> in <package>@<version> — see PR #123
- ...
Full report: <link to action run>
```

The daily heartbeat keeps the audit alive even when no PRs are touching deps.

## What NOT to wire

Resist the urge to:

- Auto-merge Dependabot PRs without review. RN's transitive graph is too messy for blind auto-merge. Auto-approve patch versions of trusted vendor packages only.
- Block PRs on **all** audit findings. Block only on new critical/high vs main. Existing findings need a remediation plan, not a hard block, or merges grind to a halt.
- Fail builds on devDependency CVEs. Production scope only for blocking; devDeps go to a warning-only job.
