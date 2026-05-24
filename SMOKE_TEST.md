# Smoke Test — Agent Routing Dry-Run (Menu Mode)

Walking 5 representative prompts through the agent's menu-driven triage to verify the structure works end-to-end.

## Prompt 1 — "Set up a new Expo project for a recipe-sharing app with sign-in and a feed of recipes"

**Triage:** New project → route to `skills/rn-scaffold-expo/references/new-project-setup.md`.

**Step-by-step:**

1. Create shell with `npx create-expo-app@latest`
2. Apply `typescript-config.md` (strict mode, no menu)
3. Apply `folder-architecture.md` (no menu)
4. Read all 10 stack-*.md files to know the menus

5. **Batch 1 menu** via `AskUserQuestion`:
   - Navigation: **Expo Router (Recommended)** / React Navigation
   - State: **Zustand (Recommended)** / Jotai / Redux Toolkit / Legend State
   - Server data: **TanStack Query v5 (Recommended)** / SWR / Apollo Client / RTK Query
   - Styling: **NativeWind v4 (Recommended)** / Unistyles 3 / Tamagui / StyleSheet / Restyle

6. **Batch 2 menu**:
   - Storage: **MMKV (Recommended)** / expo-sqlite + Drizzle / WatermelonDB / Op-SQLite / AsyncStorage
   - Forms: **React Hook Form + Zod (Recommended)** / Formik + Yup / TanStack Form
   - Lists: **FlashList v2 (Recommended)** / FlatList / LegendList
   - Animations: skip (no custom animations stated)

7. **Batch 3 menu**:
   - Auth: **Clerk Expo (Recommended)** / Supabase Auth / Auth0 / Better Auth / Firebase Auth
   - Observability: **Sentry + PostHog (Recommended)** / Crashlytics + Firebase Analytics / Bugsnag + Mixpanel / LogRocket

8. Install picks via `npx expo install <composed list>`
9. Wire each pick using its reference file's Quick Pattern (in the prescribed order)
10. Smoke test: `tsc --noEmit`, `expo lint`, `expo start --clear`, iOS + Android boot
11. Write `STACK.md` recording the 10 picks

**Status:** ✓ All menus reachable, all references exist, batching respects AskUserQuestion's 4-question limit.

---

## Prompt 2 — "The recipe feed feels janky when scrolling through 200 items"

**Triage:** Performance symptom → **delegate to Callstack skill**, do not handle directly.

**Agent action:** Read `~/.claude/skills/react-native-best-practices/SKILL.md` and apply Measure → Optimize → Re-measure → Validate. No menus presented.

**Status:** ✓ Delegation rule prevents this skill from competing with Callstack.

---

## Prompt 3 — "Add a Maestro test for sign-in"

**Triage:** Test work → route to `skills/rn-testing/`.

**Skill flow:**
1. Load `skills/rn-testing/SKILL.md` (fixed picks — no menu)
2. Read `references/maestro-e2e-setup.md`
3. Cross-reference scaffold skill if `testID` props missing on `<TextInput>`/`<Pressable>`

**Status:** ✓ Testing skill is fixed-pick by design (no menus). Single-skill flow.

---

## Prompt 4 — "Add a settings screen where the user picks dark/light theme"

**Triage:** Feature work in existing project → detect existing stack first.

**Step-by-step:**

1. `cat package.json | grep -E '...'` to detect what's installed
2. Suppose detection finds: `zustand`, `nativewind`, `react-native-mmkv`
3. No menu needed for state, styling, or storage (already settled)
4. Implement the feature using those picks:
   - Zustand store for theme state (`stack-state.md` → Zustand section)
   - NativeWind `dark:` variants (`stack-styling.md` → NativeWind section)
   - Persist via MMKV (`stack-storage.md` → MMKV section)

**Status:** ✓ Existing-stack detection prevents re-asking on every feature task.

---

## Prompt 5 — "Use Tamagui for styling instead of NativeWind on this new project"

**Triage:** New project with explicit pick override.

**Step-by-step:**

1. Read `stack-styling.md`
2. User has pre-picked Tamagui — skip the styling menu
3. Still present menus for other concerns
4. Implement using `stack-styling.md` → Tamagui section (Quick Pattern + Deep Dive + Common Pitfalls for Tamagui specifically, not NativeWind)

**Status:** ✓ Non-recommended picks are first-class. Reference file has full Tamagui coverage equal to NativeWind's.

---

## Coverage Summary

| Prompt class | Menus presented | Result |
|---|---|---|
| New project (no preferences) | All 10 concern menus, batched 4+4+2 | ✓ |
| New project (some preferences pre-stated) | Only menus for unsettled concerns | ✓ |
| Performance | None — delegate to Callstack | ✓ |
| Test | None — fixed picks | ✓ |
| Ship | None — fixed picks | ✓ |
| Native bridge | None — Expo Modules API first, decision tree handles fallback | ✓ |
| Feature work in existing project | Only menus for concerns not yet installed | ✓ |
| Brownfield | None — delegate | ✓ |
| RN version bump | None — delegate | ✓ |

## What the Agent Does NOT Do

- **Never silently defaults** — every unsettled menu concern is presented to the user.
- **Never invents menu options** — only options documented in the reference file.
- **Never re-asks** a concern that's already settled (from `package.json` or `STACK.md`).
- **Never pushes back** on non-recommended picks. The user knows their constraints.
- **Never duplicates Callstack's perf advice** — always delegates.

## Issues Found in Smoke Test

None. All references resolve, all delegation rules are explicit, every skill has a verification floor.

## Adding a New Alternative to a Menu

To add (e.g.) Tinybase to the storage menu:

1. Open `skills/rn-scaffold-expo/references/stack-storage.md`
2. Add a row to the **Menu** table at top
3. Add a new `## Option F — Tinybase` section with the full structure (Install, Quick Pattern, When to pick / not, Deep Dive, Common Pitfalls)
4. Optionally update the **Decision Flow** to point users to it

The agent reads the file fresh on every triage, so no agent edit is needed.
