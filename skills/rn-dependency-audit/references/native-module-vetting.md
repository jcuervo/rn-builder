# Native Module Vetting

## Why native modules need extra scrutiny

A pure-JS npm package runs inside the Hermes sandbox. A native module ships Swift/Kotlin/Obj-C/Java/C++ code that runs in the app process with full app permissions — file system, keychain, network, every native capability the app declares. A compromised native module is effectively RCE in the app.

Apply this skill ONLY when a new native module is being added, or during a periodic review of existing native modules. Pure-JS deps are handled by [cve-triage.md](cve-triage.md).

## How to identify a native module

Indicators in `package.json` or the installed package:

- An `ios/` or `android/` folder in the package source
- A `.podspec` file
- A `react-native.config.js` declaring native files
- A `plugin/` folder with a config plugin that adds native code
- Anything that requires `npx expo prebuild --clean` after installing

Common native modules in RN:

```bash
# Grep for native deps in the current project
grep -E '"(react-native-mmkv|react-native-reanimated|@shopify/flash-list|react-native-webview|@sentry/react-native|react-native-svg|expo-camera|expo-location|expo-image-picker|@clerk/expo|react-native-nitro-modules)":' package.json
```

## Vetting checklist for a new native module

Before approving a native module addition, work through every item:

### 1. Maintainer signals

```bash
npm view <package-name> repository.url
npm view <package-name> maintainers
npm view <package-name> time
```

Check the repo:

- Is the org well-known (Expo, Shopify, Software Mansion, Margelo, Callstack, Microsoft, Sentry)?
- If a personal account, what is their public reputation in the RN ecosystem?
- Is the repo actively maintained — issues responded to within weeks, releases in the last 12 months?
- Are there open security issues older than 90 days?

A native module from an unknown maintainer is a red flag. Look for a Software Mansion / Margelo / Callstack / Expo alternative first.

### 2. Stars, downloads, and ecosystem usage

```bash
npm view <package-name> dist-tags
# Then on the GitHub page, note stars / forks / open issues
```

Heuristic floor for a new native module in a production app:
- 10k+ weekly downloads, OR
- Officially maintained by Expo / RN ecosystem org, OR
- Already used by the company in another app with a clean track record

These are not absolute — small but well-maintained packages exist — but anything below this floor needs an explicit decision.

### 3. Source review

Clone and read the native code. Even a quick scan catches problems:

```bash
git clone <repo-url>
cd <repo>

# Read every native file
find ios android -type f \( -name "*.swift" -o -name "*.m" -o -name "*.mm" -o -name "*.kt" -o -name "*.java" -o -name "*.cpp" \) -exec wc -l {} +
```

Things to flag:

- Network calls from native code to non-obvious endpoints (the module phoning home)
- File system reads outside the app sandbox
- Reflection that loads classes by name from a remote source
- Use of `WebView` or `JavaScriptCore` to execute downloaded scripts
- `dlopen` / `LoadLibrary` of arbitrary libraries
- Obfuscated or minified native code in source (almost never legitimate)

### 4. Permissions added

```bash
# After installing, check what permissions the prebuild adds
npx expo prebuild --clean
# Inspect generated Info.plist and AndroidManifest.xml for new entries
diff -u <previous-Info.plist> ios/<app>/Info.plist
diff -u <previous-AndroidManifest.xml> android/app/src/main/AndroidManifest.xml
```

If the module adds permissions you do not expect for its stated purpose, that is a finding. Example: a payment SDK that adds `READ_CONTACTS` is a red flag.

See [../../rn-security-audit/references/native-permissions.md](../../rn-security-audit/references/native-permissions.md) for permission auditing.

### 5. Post-install scripts

```bash
# Inspect the package's scripts
npm view <package-name> scripts

# Or after install
cat node_modules/<package-name>/package.json | jq '.scripts'
```

`postinstall`, `preinstall`, `install` scripts run during `npm install` with the user's permissions. Legitimate native modules sometimes have them (e.g., to download platform-specific binaries). Inspect the script — it should be a short, readable shell command, not a `curl | bash`.

### 6. Bundled binaries

Some native modules ship pre-compiled `.so` / `.dylib` / `.framework` files. These cannot be source-reviewed casually. Decision rules:

- Pre-built native binaries from a major vendor (Sentry, Stripe, Adyen): acceptable.
- Pre-built native binaries from an unknown maintainer: do not use unless the vendor publishes deterministic build instructions and the binary is reproducible.

### 7. License

Run [license-compliance.md](license-compliance.md) against the new dep before approval. Some native modules are LGPL — flag separately.

### 8. Alternatives

Before adding any native module, check whether:

- Expo SDK has a first-party equivalent (`expo-camera` vs `react-native-vision-camera` — both valid, different trade-offs)
- An existing dep already covers the use case (avoid duplicate functionality, which doubles attack surface)
- A pure-JS solution exists (slower but no native attack surface)

## Approval template

For every native module added, record in the project's `STACK.md` or a `NATIVE_MODULES.md`:

```
## <package-name>@<version>

Added: <YYYY-MM-DD>
Added by: <name>
Purpose: <what feature uses it>

Vetting:
- Maintainer: <org / person>
- Weekly downloads: <number>
- GitHub stars: <number>
- License: <SPDX>
- Permissions added: <list, or "none">
- Post-install scripts: <reviewed yes/no>
- Bundled binaries: <list, or "none">
- Alternatives considered: <list>

Decision: APPROVED | CONDITIONAL | REJECTED
Conditions / notes:
- <any caveats — e.g., re-evaluate at next major version>
```

This record is what makes the next audit fast — the work is already done.

## Vetting existing native modules (periodic review)

Run quarterly or before major releases:

1. Diff installed native modules against the last `NATIVE_MODULES.md` snapshot.
2. For each, check the maintainer signals — has anything changed (maintainer transfer, abandonment, ownership change)?
3. Re-run permissions diff — any new permissions added in a recent version?
4. Re-check `npm view <package-name> time` — anomalous publish cadence (e.g., a long-dormant package suddenly publishing weekly) is a takeover signal.

## When to escalate

Escalate to the Security Engineer agent (not this skill) when:

- A native module is known to have a CVE that the vendor has not patched.
- A native module's binary cannot be sourced or verified.
- The app's threat model requires reproducible native builds across the entire dep tree.
- A maintainer of a critical native dep has been compromised (account takeover, malicious publish).
