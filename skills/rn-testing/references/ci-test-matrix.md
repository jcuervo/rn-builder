# CI Test Matrix

## Quick Config — GitHub Actions

`.github/workflows/test.yml`:

```yaml
name: Test

on:
  pull_request:
  push:
    branches: [main]

jobs:
  jest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: '.nvmrc'
          cache: 'npm'
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npx expo lint
      - run: npx jest --ci --coverage --maxWorkers=2
      - uses: codecov/codecov-action@v4
        if: success()

  maestro-ios:
    runs-on: macos-14
    needs: jest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: '.nvmrc'
          cache: 'npm'
      - run: npm ci
      - run: curl -Ls "https://get.maestro.mobile.dev" | bash
      - name: Boot simulator
        run: xcrun simctl boot "iPhone 15" || true
      - name: Build for simulator
        run: npx expo run:ios --no-bundler --configuration Release
      - name: Run Maestro
        run: ~/.maestro/bin/maestro test e2e/

  maestro-android:
    runs-on: ubuntu-latest
    needs: jest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: '.nvmrc'
          cache: 'npm'
      - uses: actions/setup-java@v4
        with:
          distribution: 'zulu'
          java-version: '17'
      - run: npm ci
      - run: curl -Ls "https://get.maestro.mobile.dev" | bash
      - uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 34
          arch: x86_64
          script: |
            npx expo run:android --variant release --no-bundler
            ~/.maestro/bin/maestro test e2e/
```

## Default Choice

| Stage | Where | When |
|---|---|---|
| Lint + type-check + Jest | `ubuntu-latest` (cheap) | Every PR, every push to `main` |
| Maestro iOS | `macos-14` (expensive) | Every PR, every push to `main` |
| Maestro Android | `ubuntu-latest` with emulator | Every PR, every push to `main` |
| EAS Build (preview channel) | EAS workers | PR labelled `build:preview` or manual |
| EAS Build (production) | EAS workers | Tagged release or push to `release/*` |

Jest first, then Maestro. Don't waste a 15-min macOS run on a typo a 1-min Jest run would catch.

## When to Deviate

| Condition | Adjustment |
|---|---|
| Solo developer, low PR volume | Drop Maestro from per-PR; run nightly via cron. |
| EAS Build flake / cost | Use Maestro Cloud against an existing EAS artifact instead of rebuilding. |
| Brownfield with existing CI | Match the host's CI tool (CircleCI, Bitrise, GitLab) — don't double up. |

## Deep Dive

### Why Jest before Maestro

Maestro on macOS = ~$0.08/minute on GitHub-hosted runners and 5–15 minutes per run. Jest = pennies. Always run cheap checks first; fail fast.

```yaml
jobs:
  jest: {...}
  maestro-ios:
    needs: jest         # only runs if jest passes
```

### Caching

```yaml
- uses: actions/setup-node@v4
  with:
    cache: 'npm'        # caches ~/.npm
```

For larger speedups, cache `node_modules` directly:

```yaml
- uses: actions/cache@v4
  with:
    path: node_modules
    key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
```

### Maestro Cloud as an alternative

Trade GH macOS minutes for Maestro Cloud minutes:

```yaml
- uses: mobile-dev-inc/action-maestro-cloud@v1
  with:
    api-key: ${{ secrets.MAESTRO_CLOUD_API_KEY }}
    app-file: build/MyApp.apk
```

Faster than spinning up an emulator on GH Actions. Reasonable for projects with paid Maestro Cloud.

### EAS Build integration

Trigger a preview build per PR:

```yaml
eas-preview:
  if: contains(github.event.pull_request.labels.*.name, 'build:preview')
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with: { node-version-file: '.nvmrc' }
    - run: npm ci
    - run: npx eas-cli build --platform all --profile preview --non-interactive --no-wait
      env:
        EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
```

See `../rn-release-eas/SKILL.md` for full build profile setup.

### Secrets

| Secret | Used by |
|---|---|
| `EXPO_TOKEN` | EAS CLI (set via `expo whoami` then store token) |
| `MAESTRO_CLOUD_API_KEY` | Maestro Cloud |
| `SENTRY_AUTH_TOKEN` | Source map upload during EAS Build |
| `CODECOV_TOKEN` | Coverage upload (optional on public repos) |

Never check these into the repo. Use repo/org-level GitHub Secrets.

### Coverage gating

Set a floor, not a ceiling:

```json
{
  "jest": {
    "coverageThreshold": {
      "global": { "lines": 60 },
      "src/utils/": { "lines": 80 },
      "src/features/**/api.ts": { "lines": 80 }
    }
  }
}
```

If coverage drops below the floor, CI fails. New code with no tests pulls the floor down quickly.

## Common Pitfalls

- **Running Maestro before Jest** — pays macOS minutes to catch typos. Always Jest first.
- **No `concurrency:` key** — multiple PR updates pile up runs. Add:

  ```yaml
  concurrency:
    group: ${{ github.workflow }}-${{ github.ref }}
    cancel-in-progress: true
  ```

- **Building debug instead of release for Maestro** — debug builds include dev menus and animation slowdowns; flow timings drift.
- **Hardcoded device names** — `"iPhone 15"` works today, breaks when GH images update. Pin to a version or use `xcrun simctl list devicetypes`.
- **No timeouts** — a hanging emulator burns the full job timeout. Add `timeout-minutes:` to every job.
- **CI passes, local fails** (or vice versa) — almost always a Node version mismatch. Pin via `.nvmrc` and use `node-version-file`.
