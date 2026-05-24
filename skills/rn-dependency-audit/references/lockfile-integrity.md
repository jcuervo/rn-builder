# Lockfile Integrity

## Why this matters

A lockfile change is the most common vector for supply-chain incidents on a healthy codebase. Someone runs `npm install` outside the documented flow, picks up a malicious typosquat, or pulls a freshly-compromised version of a transitive dep — and the next CI run ships it.

The defense is: every lockfile change is reviewed, every install is reproducible, and CI rejects mismatches.

## Scan procedure

### 1. Confirm a single package manager is in use

Mixed package managers produce inconsistent lockfiles and break reproducibility.

```bash
ls package-lock.json yarn.lock pnpm-lock.yaml bun.lockb 2>/dev/null
```

Exactly one should exist. If multiple, decide which is canonical (EAS defaults to npm, but yarn classic works) and delete the others. Document the choice in `CONTRIBUTING.md`.

### 2. Verify the lockfile matches `package.json`

```bash
# npm
npm ci --dry-run

# yarn classic
yarn install --frozen-lockfile --dry-run
```

If this fails, someone edited `package.json` without regenerating the lockfile (or vice versa). Either is a finding.

### 3. Audit the lockfile diff in PRs

For every PR that touches `package-lock.json` or `yarn.lock`, the reviewer must:

1. Confirm the PR also updates `package.json` (otherwise: why is the lockfile changing?).
2. For each new top-level dep, confirm it is intentional (named in the PR description).
3. For each *transitive* dep change, sample-check the registry source and version against the package's release notes.

Tools that help:

```bash
# Diff lockfile in a human-readable way
npx @snyk/lockfile-parser package-lock.json | jq > lockfile-pr.json
git show main:package-lock.json | npx @snyk/lockfile-parser | jq > lockfile-main.json
diff lockfile-main.json lockfile-pr.json | less
```

### 4. Check for registry tampering

Every `resolved` URL in `package-lock.json` should point to `https://registry.npmjs.org/` (or your private registry if you have one). Watch for:

- A `resolved` URL pointing to a personal GitHub repo (`https://github.com/random-user/package/...`)
- A `resolved` URL pointing to a non-standard registry that the team did not configure
- An `integrity` hash that does not match the package version's published artifact

```bash
# Find any non-npm-registry resolutions
grep -E '"resolved":' package-lock.json | grep -v 'registry.npmjs.org' | grep -v 'github:'
```

`github:` references for `expo-` packages can be legitimate during pre-release; flag them anyway and confirm with the team.

### 5. Verify integrity hashes

```bash
# Re-run install in dry-run mode — this re-verifies integrity hashes
npm ci --dry-run --prefer-offline
```

If integrity verification fails, treat it as a Critical incident. Do not proceed until confirmed it is not a compromise.

### 6. Check for typosquats

Common patterns:

- A new dep whose name is a near-miss of a popular one (`reacat-native-...`, `expo-securestore` vs `expo-secure-store`)
- A new dep with a very recent first-publish date
- A new dep with no GitHub link or a brand-new GitHub account

```bash
# Surface every newly-added direct dep
git diff main -- package.json | grep "^+" | grep '":' | head
```

For each new dep, check on npm:

```bash
npm view <package-name> time created versions repository
```

A package published in the last 30 days with no historical versions deserves a closer look.

## Common findings

| Finding | Severity | Action |
|---|---|---|
| `package.json` and lockfile out of sync | Medium | Regenerate lockfile, commit |
| Multiple lockfiles present | Medium | Pick one, delete others, enforce in CI |
| `resolved` URL points to personal repo | High | Investigate, replace with official package |
| Integrity hash mismatch | Critical | Stop. Treat as potential compromise. |
| New dep with typosquat-shaped name | High | Confirm intent with author; if in doubt, replace |
| Lockfile change with no `package.json` change | High | Reject PR, ask for explanation |
| Pinned to a forked or non-registry version with no documentation | Medium | Document or revert |

## Reproducible installs

Always use:

- `npm ci` (not `npm install`) in CI and EAS build hooks
- `yarn install --frozen-lockfile` (yarn classic) in CI

`npm install` is allowed locally for adding deps, but never in automation. The difference: `npm install` mutates the lockfile, `npm ci` requires the lockfile to be authoritative and reproducible.

## CI integration

```yaml
- name: Lockfile sanity
  run: |
    # Fails if lockfile drift exists
    npm ci --dry-run

    # Fails if package.json was changed without lockfile update
    if git diff --name-only origin/main HEAD | grep -q "package.json" && \
       ! git diff --name-only origin/main HEAD | grep -q "package-lock.json"; then
      echo "package.json changed but package-lock.json did not"
      exit 1
    fi

    # Fails if non-registry resolutions appear
    if grep -E '"resolved":' package-lock.json | grep -v 'registry.npmjs.org' | grep -v 'github:' | grep .; then
      echo "Non-standard registry resolution detected"
      exit 1
    fi
```

## When this skill recommends `lavamoat` / sandbox tooling

For very high-risk projects (banking, payments at scale, government), consider `@lavamoat/allow-scripts` to disable arbitrary `postinstall` scripts:

```bash
npm install -D @lavamoat/allow-scripts
npx allow-scripts setup
# Then explicitly allowlist trusted scripts in package.json
```

For mainstream RN apps, this is usually overkill — `@lavamoat/allow-scripts` blocks many legitimate native module install hooks. Flag the option, do not enable by default.
