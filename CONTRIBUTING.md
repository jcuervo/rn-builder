# Contributing to RN Builder

Thanks for your interest. This repo is a Claude Code agent + skills package for shipping production React Native (Expo) apps. Contributions are welcome — please read this guide before opening a PR so it lands smoothly.

## Project shape (read this first)

```
rn-builder/
├── agent/rn-builder.md          # The agent definition (one file)
└── skills/
    ├── rn-scaffold-expo/        # Menu-driven stack picker (10 menus)
    ├── rn-testing/              # Jest + RNTL + Maestro (fixed picks)
    ├── rn-release-eas/          # EAS Build / Submit / Update
    ├── rn-native-modules/       # Expo Modules + Turbo Modules
    ├── rn-security-audit/       # Opt-in mobile security audit
    └── rn-dependency-audit/     # Opt-in dep / CVE / supply-chain audit
```

Every skill has the same layout: `SKILL.md` (entrypoint with YAML frontmatter and a problem→reference table) plus a `references/` folder containing the actual procedural content. The entrypoint stays short — references hold the depth.

If you have not yet, read [README.md](README.md) and `agent/rn-builder.md` end-to-end. They establish the conventions the rest of the repo follows.

## What kinds of contributions fit

### Welcome

- **New option in an existing menu** (e.g., adding a new auth provider to `stack-auth.md`)
- **New reference file** inside an existing skill (e.g., a new audit check in `rn-security-audit/references/`)
- **Fixes** to outdated install commands, API patterns, or vendor doc links
- **New skill** that owns a workflow the existing skills don't cover, with no overlap (open an issue first to align)
- **Clarifications and corrections** in any reference file
- **Bug fixes** in the agent definition or skill triggers

### Not a fit here

- **Performance guidance** — owned by Callstack's `react-native-best-practices`. We delegate; we do not duplicate.
- **Brownfield embedding** — owned by `react-native-best-practices/agents/brownfield-migration`.
- **RN version upgrades** — owned by `upgrading-react-native`.
- **Web React / Next.js / Flutter / Swift / Kotlin native-only work** — out of scope.
- **Adding a stack option that has not shipped a stable release** — vetted alternatives only.
- **Opinions without trade-offs** — every menu option must document when to pick and when not to pick.

If you're unsure whether a contribution fits, open an issue before writing code.

## Style conventions (non-negotiable)

These are load-bearing. PRs that don't follow them will be sent back to revise.

- **Terse and direct.** No marketing language ("blazingly fast", "revolutionary"). No emojis. No trailing recaps.
- **Code-first.** Show the install command and the minimum-viable wiring before any prose.
- **Concrete trade-offs.** Every option has a "When to pick" and "When not to pick" section with specific scenarios, not vibes.
- **Lead with the change.** The first line of a section states what the section is for. No throat-clearing.
- **Cite files with `path:line`** when referencing source.
- **Never invent versions.** If you don't know the current stable version, look it up before writing.
- **Never claim verification you didn't perform.** If the procedure was not run against a real Expo project, say so.

When in doubt, read an existing reference file in `skills/rn-scaffold-expo/references/` and match its voice.

## Adding a new menu option

To add an option to one of the existing menus (e.g., a new state library to `stack-state.md`):

1. **Confirm it meets the bar:**
   - Stable release (no betas, no RCs).
   - Active maintenance — release within the last 12 months.
   - Genuinely differentiated from existing options (a different trade-off, not just a different name).
   - Compatible with the current Expo SDK on iOS and Android.
2. **Add the option to the menu table** at the top of the reference file.
3. **Add a per-option section** with the same structure as the existing options:
   - Quick Pattern (install command + minimum-viable wiring)
   - When to pick
   - When not to pick
   - Deep Dive
   - Common Pitfalls
4. **Do not change which option is marked "Recommended"** in the same PR. Recommendation changes are a separate discussion and require an issue.
5. **Verify** the install command and Quick Pattern against a fresh `create-expo-app` project. Note what you tested in the PR description.

## Adding a new reference file to an existing skill

1. Add the file under `skills/<skill>/references/`.
2. Add the row to the Problem → Reference table in the skill's `SKILL.md`.
3. Match the structure of sibling reference files in the same skill.
4. Keep it scoped — one reference file owns one concern. Split if it grows past ~250 lines.

## Adding a new skill

Higher bar. Open an issue first describing:

- The workflow it owns
- Why none of the existing skills can be extended to cover it
- How its triggers will avoid overlap with existing skills

Once aligned, the skill must include:

- `SKILL.md` with YAML frontmatter (`name`, `description`, `metadata.owner`, `metadata.status`)
- A tight description with explicit triggers ("Apply ONLY when…") and a "Do NOT apply when…" section. This is what keeps the skill from auto-firing on unrelated work.
- A `references/` folder with at least one procedural reference
- An entry in the agent's Companion Skills table (`agent/rn-builder.md`)
- An entry in `README.md`'s tree and installation steps

## Verification before opening a PR

The minimum bar:

1. **The change does what it claims.** If you added a Quick Pattern, you ran it against a real Expo project.
2. **Markdown renders.** Preview the file in GitHub or VS Code — broken tables and bad code-fence languages are a common miss.
3. **Internal links resolve.** If you reference `[other-file.md](other-file.md)`, the path is right.
4. **No new dependencies on third-party services** without justification in the PR.

For changes to the agent definition or a `SKILL.md`, also:

5. **Triggers are still tight.** Adding a description that fires more broadly is a regression even if the content is good.

## PR conventions

- One concern per PR. A new menu option + a tracking change to the README is fine; a new menu option + a rewrite of three other files is not.
- Title format: `<scope>: <change>` — e.g., `stack-auth: add Better Auth option`, `rn-security-audit: fix MASVS WebView reference`.
- Description should answer:
  - What changed?
  - Why? (a real reason — "to add more options" is not one)
  - How was it verified?
- Link any related issue.
- Small PRs land faster. If a change is going to be large, open an issue first.

## Issue conventions

- **Bugs**: include the file/line, the wrong behavior, the expected behavior, and the Expo SDK / RN version where you saw it.
- **Proposals for new content**: state the workflow gap first, then your proposed change.
- **Vendor / library updates**: if a library you contributed an option for changes its install or wiring story, please open an issue (or PR the fix) — outdated install commands erode trust in the whole repo.

## Maintainer review

A maintainer will review within ~7 days. Typical responses:

- **Approved + merged** — usually for small, well-scoped fixes that match conventions.
- **Approved with edits** — maintainer applies small touch-ups before merging.
- **Changes requested** — specific items to revise, usually against the style conventions above.
- **Discussion needed** — for larger proposals; we'll move to an issue thread.

We do not require a CLA. By contributing, you agree your contribution is licensed under the project's [MIT license](LICENSE). Please only contribute work you have the right to contribute.

## Code of Conduct

By participating in this project, you agree to abide by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Thank you

The point of this project is to make production RN work boring and repeatable. Every contribution that adds a clear, vetted option or removes a footgun helps that. Appreciate the effort.
