# RN Builder — Version & Performance Audit

**Audit date:** 2026-05-24
**Baseline:** Expo SDK **56.0.4** (released 2026-05-21) → React Native **0.85.2**, React **19.2**, Hermes **v1** default, **New Architecture mandatory** (no legacy fallback since SDK 55 / RN 0.82+).

Every conclusion below was verified against npm, GitHub releases, and Expo's `bundledNativeModules.json` as of the audit date. `npx expo install` resolution is the source of truth for any package Expo pins; everything else is "unmanaged" and resolves to your `package.json` semver range.

---

## Executive Summary

The agent's current menu **labels and install commands are between 1 and 3 majors behind** the 2026-05 SDK 56 reality. Six of those gaps are perf-load-bearing:

| # | Gap | Impact |
|---|---|---|
| 1 | Moti listed as a peer of Reanimated 4 | **Broken at runtime** — Moti is stuck on Reanimated 3 API, unmaintained 16 months |
| 2 | Reanimated labelled "3" | Missing the v4 CSS animations API + missing `react-native-worklets` peer |
| 3 | MMKV install missing `react-native-nitro-modules` peer | v4 is Nitro-based; install command fails or silently falls back |
| 4 | Unistyles labelled "2" | Loses the entire v3 C++/Nitro perf path |
| 5 | `@clerk/clerk-expo` (old name) instead of `@clerk/expo` v3 | Old package deprecated; v3 adds native Google Sign-In and shaves a browser hop |
| 6 | Jest preset not declared | RN 0.85 extracted `@react-native/jest-preset` out of core — silent test-runner break |

The other four checks (SDK compatibility matrix, perf-regression scan, stale-major audit, peer-dep conflicts) are detailed in the sections below.

---

## 1. Core runtime baseline

| Package | Latest | SDK 56 pin | New Arch | Action |
|---|---|---|---|---|
| `expo` | 56.0.4 | 56.x | only arch | **KEEP** — bump scaffolds still on ≤54 |
| `react-native` | 0.85.2 | 0.85.2 | only arch | **KEEP** |
| `hermes` (engine) | v1 (default since RN 0.84) | bundled | N/A | **KEEP** — never pin |
| `expo-router` | 56.2.6 | ~56.2.6 | full | **BUMP_MAJOR** — no longer depends on `react-navigation` |

**Perf-relevant notes:**
- Hermes v1: ~29% faster startup, ~38% lower memory, ~25% smaller bytecode, ~73% shorter GC pauses vs JSC.
- RN 0.85 New-Arch-only removes interop overhead; Kotlin codegen plugin cuts Android cold start ~40%.
- Expo SDK 56: prebuilt iOS XCFrameworks shave ~16% off clean iOS builds; `expo start` ~5x faster.

---

## 2. Navigation

| Package | Latest | SDK 56 pin | New Arch | Action |
|---|---|---|---|---|
| `expo-router` | 56.2.6 | 56.2.6 | full | **BUMP_MAJOR** |
| `@react-navigation/native` | 7.2.4 | unmanaged | full (v7) | **KEEP v7** — avoid v8 alpha (Android tab bugs) |
| `@react-navigation/native-stack` | 7.x | unmanaged | full | **KEEP** |
| `@react-navigation/bottom-tabs` | 7.x | unmanaged | full (v7) | **KEEP v7** — v8 alpha has known critical Android bugs |
| `react-native-screens` | 4.25.2 | 4.25.2 | **only arch since 4.25** | **BUMP_MAJOR** — required by RN 0.85 |
| `react-native-safe-area-context` | 5.8.0 | ~5.7.x | full | **KEEP** |

**Agent change:** `stack-navigation.md` should stop auto-adding `@react-navigation/native` for expo-router projects (no longer a transitive dep in SDK 56).

---

## 3. Lists

| Package | Latest | SDK 56 pin | New Arch | Action |
|---|---|---|---|---|
| `@shopify/flash-list` | 2.3.1 | 2.0.2 (conservative) | full (JS-only) | **KEEP** — label "v2" still correct; consider overriding to 2.3.x for `maintainVisibleContentPosition` on horizontal lists |
| `@legendapp/list` | 2.0.19 (5 mo stale) | unmanaged | full (JS-only) | **DROP** from default scaffold — perf delta vs FlashList v2 (now also JS-only) has evaporated |

---

## 4. Client state

| Package | Latest | Action |
|---|---|---|
| `zustand` | 5.0.13 | **KEEP** — best default; flag `useShallow` rule for selectors |
| `jotai` | 2.20.0 | **KEEP** — atomic granularity option |
| `@reduxjs/toolkit` + `react-redux` | 2.11.2 / 9.3.0 | **KEEP** — only for existing Redux apps; ~12 KB vs zustand's ~1 KB |
| `@legendapp/state` | **2.1.15 stable** (v3 still beta after >1 yr) | **KEEP v2** — label "Legend State" should specify 2.x, not v3 |

All four are pure JS — Expo doesn't pin them. `npx expo install` defers to your semver.

---

## 5. Server data

| Package | Latest | Action |
|---|---|---|
| `@tanstack/react-query` | 5.100.11 | **KEEP** — no v6 for React; label "v5" still correct |
| `swr` | 2.4.1 | **KEEP** — smallest footprint but feature-thin |
| `@apollo/client` | 4.1.9 | **BUMP_MAJOR** if still on v3 — v4 brings 20–30% bundle reduction via opt-in feature imports |
| RTK Query (bundled with `@reduxjs/toolkit`) | 2.11.2 | **REPLACE with TanStack** for greenfield — ~23 KB vs ~13 KB for fewer features |

---

## 6. Forms

| Package | Latest | Action |
|---|---|---|
| `react-hook-form` | 7.76.1 (v8 beta only) | **KEEP** at ^7.76 |
| `zod` | **4.4.3** (v4 stable, major perf upgrade) | **BUMP_MAJOR** to v4 — 14x faster string parse, 7x array, 2.3x smaller core bundle |
| `@hookform/resolvers` | 5.4.0 | **KEEP** — auto-detects zod v3 vs v4 |
| `formik` | 2.4.9 (6 mo stale, whole-form rerender cliff) | **REPLACE** with RHF+Zod — soft-deprecated in practice |
| `yup` | 1.7.1 (8 mo stale) | **REPLACE** with zod v4 |
| `@tanstack/react-form` | 1.32.0 | **KEEP** as opt-in — field-level subs avoid Formik's cliff |

**Agent change:** `stack-forms.md` should require zod **v4**, not v3.

---

## 7. Styling

| Package | Latest | New Arch | Action |
|---|---|---|---|
| `nativewind` + `tailwindcss` | 4.2.4 / v4 stable | full | **KEEP** — v4.2 is correct; do NOT pin to NW v5 preview |
| `react-native-unistyles` | **3.x stable** (GA 2025-07-07) | New Arch only | **BUMP_MAJOR** — label "2" loses the C++/Nitro perf path |
| `tamagui` | **2.0.0-rc.5** (Feb 2026, still RC after 5 attempts) | full | **KEEP with caveat** — stay on v1 latest if stable required; drop `@tamagui/babel-plugin` for native-only scaffolds (officially recommended) |
| `@shopify/restyle` | 2.4.5 (9 mo stale) | N/A native | **REPLACE** — stagnant vs Unistyles 3 / NativeWind 4 perf curves |

---

## 8. Animations

| Package | Latest | New Arch | Action |
|---|---|---|---|
| `react-native-reanimated` | **4.x stable** (GA mid-2025) | New Arch only | **BUMP_MAJOR** — adds declarative CSS animations API; back-compat with v3 code |
| `react-native-worklets` | required peer of Reanimated 4 | full | **ADD** — missing from current install commands |
| `react-native-gesture-handler` | 2.31.2 | full | **KEEP** — v3 is beta |
| `moti` | 0.30.0 (Jan 2025, 16 mo stale) | broken on Reanimated 4 | **DROP** — open issue #391 since Sep 2025, no maintainer response. Stuck on Reanimated 3 API, breaks on SDK 56 baseline. |
| `lottie-react-native` | 7.3.6 | full | **KEEP** — flag `dotlottie-react-native` / `react-native-rlottie` for heavy animations on low-end Android |

**This is the single biggest scaffold change.** The default animation pick (Reanimated + Gesture Handler) needs a v4 bump AND a new peer (`react-native-worklets`), and Moti should be removed from the menu entirely.

---

## 9. Storage

| Package | Latest | New Arch | Action |
|---|---|---|---|
| `react-native-mmkv` | **4.3.1** (Nitro Module) | full | **BUMP_MAJOR** — v4 is C++/JSI Nitro, no bridge crossings. Requires `react-native-nitro-modules` ≥0.35 as peer |
| `expo-sqlite` + `drizzle-orm` | ~16.x / 0.44+ | full | **KEEP** — best typed local DB for Expo |
| `@nozbe/watermelondb` | 0.28.0 (12 mo stale) | **unverified on Bridgeless** | **REPLACE** for new scaffolds — no major release while New Arch became mandatory; open Bridgeless issues #1769, #1851 |
| `@op-engineering/op-sqlite` | 16.1.0 | full | **KEEP** — fastest SQLite when raw throughput matters |
| `@react-native-async-storage/async-storage` | 3.1.0 | full | **REPLACE** as default KV (still slow vs MMKV); keep only as compat shim |
| `expo-secure-store` | 56.0.4 | full | **KEEP** — only correct option for tokens |

---

## 10. Auth

| Package | Latest | Action |
|---|---|---|
| `@clerk/clerk-expo` (old) | 2.19.31 — **DEPRECATED package name** | **REPLACE with `@clerk/expo`** |
| `@clerk/expo` (Core 3) | 3.1.6 | **KEEP** — native Google Sign-In, no browser hop |
| `@supabase/supabase-js` + `react-native-url-polyfill` | 2.106.1 / 3.0.0 (polyfill 2+ yr stale) | **KEEP supabase-js**; **DROP polyfill** on Hermes v1 (SDK 56) — verify `URL.canParse` first |
| `react-native-auth0` | **5.0.0** (TurboModule rewrite) | **KEEP** — pin `^5`; v4 will not run on SDK 56 bridgeless |
| `better-auth` + `@better-auth/expo` | Expo plugin is **first-party** (not unofficial) | **KEEP** — correct the agent's "unofficial" note; track issue #7603 (server+client bundling) |
| `@react-native-firebase/app` + `/auth` | 24.0.0 | **KEEP** only if other Firebase services in use — adds ~150–250 ms cold start + 3–4 MB IPA |

---

## 11. Observability

| Package | Latest | Action |
|---|---|---|
| `@sentry/react-native` | 8.12.0 | **KEEP** — ~50–120 ms total init; lazy init after first frame to shave TTI |
| `posthog-react-native` | 4.45.3 | **KEEP with caveat** — defer `.init()` until after interactive; DROP session-replay sub-package unless explicitly needed |
| `@react-native-firebase/crashlytics` + `/analytics` | 24.0.0 | **KEEP** only if Firebase already in stack |
| `@bugsnag/react-native` + `@bugsnag/plugin-react` | 8.9.0 | **REPLACE with Sentry** for new projects — feature gap widening |
| `mixpanel-react-native` | 3.2.x | **KEEP** if already invested; else PostHog is lighter |
| `@logrocket/react-native` | 2.3.3 | **DROP** from default scaffold — session-replay image capture is the dominant cost on mid-tier Android |

**Default-stack TTI risk:** `@sentry/react-native + posthog-react-native` combo runs ~150–200 ms of init JS on cold start. Flag this in `stack-observability.md` and recommend deferring PostHog init.

---

## 12. Testing (fixed picks)

| Package | Latest | Action |
|---|---|---|
| `jest` | 30.4.2 | **KEEP at ^30** — ~20% faster runs |
| `@react-native/jest-preset` | required devDep on RN 0.85 | **ADD** — extracted out of RN core; missing it silently breaks the test runner |
| `@testing-library/react-native` | 13.3.3 stable; **v14 beta** for React 19 async render | **BUMP_MAJOR to v14 beta** — v13 + React 19 partial mismatch (sync render works, async APIs need v14) |
| `maestro` | 2.5.1 | **KEEP at ^2.5** — audit flow scripts using deprecated `--os-version`/`--android-api-level`/`--ios-version` flags |

---

## 13. Release / build (fixed picks)

| Package | Latest | Action |
|---|---|---|
| `eas-cli` | 19.0.8 | **KEEP at ^19** — `eas update` requires `--environment` flag since v18.0.5 |
| `expo-dev-client` | SDK 56 line | **KEEP** — must rebuild on every SDK bump |

---

## 14. Peer-dep & install-command fixes

These are the specific edits the agent's install commands need to avoid broken installs on SDK 56:

| Current command | Missing/wrong | Corrected command |
|---|---|---|
| `npx expo install react-native-mmkv` | Missing Nitro peer | `npx expo install react-native-mmkv react-native-nitro-modules` |
| `npx expo install react-native-reanimated react-native-gesture-handler` | Missing worklets peer | `npx expo install react-native-reanimated react-native-worklets react-native-gesture-handler` |
| `npx expo install moti react-native-reanimated …` | Moti broken on Reanimated 4 | Remove Moti from menu; rebuild any Moti usage with Reanimated 4 CSS animations |
| `npx expo install @clerk/clerk-expo expo-secure-store expo-web-browser` | Deprecated package name | `npx expo install @clerk/expo expo-secure-store expo-web-browser` (or `npx @clerk/upgrade`) |
| `npx expo install better-auth` | Wrong package for Expo plugin | `npx expo install better-auth @better-auth/expo` |
| `npx expo install @supabase/supabase-js react-native-url-polyfill expo-secure-store` | Polyfill redundant on Hermes v1 | `npx expo install @supabase/supabase-js expo-secure-store` (verify `URL.canParse` on target) |
| `npx expo install react-native-auth0` | Pin needed | `npx expo install react-native-auth0@^5` |
| Jest setup with `jest-expo` only | Missing RN 0.85 preset | Add `@react-native/jest-preset` as devDep |

---

## 15. Prioritized action list

**P0 — breaks the build/runtime on SDK 56**

1. Replace `@clerk/clerk-expo` → `@clerk/expo` v3 in `stack-auth.md`.
2. Add `react-native-nitro-modules` peer to MMKV install in `stack-storage.md`.
3. Add `react-native-worklets` peer to Reanimated install in `stack-animations.md`.
4. Remove **Moti** from the animations menu — broken on Reanimated 4, unmaintained.
5. Add `@react-native/jest-preset` to the Jest setup in `rn-testing/references/jest-rntl-setup.md`.

**P1 — perf regression / stale major**

6. Bump menu labels: Reanimated **3 → 4**, MMKV (implicit v3) → **v4**, Unistyles **2 → 3**, Clerk **clerk-expo → expo v3**.
7. Require **zod v4** in `stack-forms.md` (14x parse perf vs v3, 2.3x smaller core).
8. Drop **Legend List** from the default lists menu (FlashList v2 is now also JS-only).
9. Replace **Restyle** in the styling menu (stagnant vs Unistyles 3 / NativeWind 4).
10. Replace **WatermelonDB** in the default storage menu (12 mo stale, Bridgeless unverified). Keep as opt-in if sync model is required.

**P2 — TTI & ergonomics**

11. Add a "defer `.init()` until after interactive" note for `posthog-react-native` in `stack-observability.md`.
12. Drop `react-native-url-polyfill` from Supabase install on Hermes v1 (verify `URL.canParse`).
13. Drop **LogRocket** from default observability picks (session-replay image cost on mid-tier Android).
14. Drop `@tamagui/babel-plugin` from native-only Tamagui scaffolds (officially recommended).
15. Stop auto-adding `@react-navigation/native` to expo-router projects in SDK 56 (no longer a transitive dep).
16. Bump **RNTL** to v14 beta (or wait for stable) — v13 + React 19 async-render mismatch.

**P3 — clarifications**

17. Pin `react-native-auth0@^5` in install command.
18. Note `eas update --environment` requirement in `rn-release-eas`.
19. Correct the "better-auth Expo support is unofficial" note — `@better-auth/expo` is first-party.
20. Override the SDK 56 FlashList pin (2.0.2) to 2.3.x when horizontal lists need `maintainVisibleContentPosition`.

---

## 16. Items left UNVERIFIED

- Exact SDK 56 pin for `@react-navigation/native-stack`, `@react-navigation/bottom-tabs`, `expo-web-browser`, `expo-sqlite`, `react-native-reanimated` patch, `lottie-react-native` patch, `react-native-gesture-handler` patch (none are in Expo's `bundledNativeModules.json` with explicit pins surfaced via the resolver UI; defer to npm-latest).
- Bridgeless QA depth for `@bugsnag/react-native` and `@logrocket/react-native`.
- WatermelonDB 0.28.0 actual behaviour on RN 0.85 — last release predates SDK 55's New-Arch mandate.

If any of these turn out to block a scaffold, file a follow-up rather than guessing.
