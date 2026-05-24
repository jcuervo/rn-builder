# Stack: Styling

## Overview

Styling defines how visual properties are authored, tokenized, and applied to components. Every option below renders to the same `StyleSheet`-level primitives at runtime — the difference is authoring ergonomics, type safety, and theme system.

## Menu

| Option | One-line trade-off | Subpath |
|---|---|---|
| **NativeWind v4** (Recommended) | Tailwind className API, web-familiar, dark-mode + variants free | `nativewind` + `tailwindcss` |
| Unistyles 3 | Type-safe themes; style + theme/breakpoint updates run in C++ (Nitro) without React re-renders | `react-native-unistyles` + `react-native-nitro-modules` |
| Tamagui | Styling + component library + animations + compiler; full design system | `tamagui` + `@tamagui/config` |
| StyleSheet | Built into RN, zero deps, most familiar to RN veterans | (built-in) |
| Restyle | Shopify's typed style props, strict theme tokens, props-based | `@shopify/restyle` |

## Decision Flow

```
Team comfortable with Tailwind classes (web-fluent)?
   ├─ Yes → NativeWind
   └─ No → continue

Want strict typed themes with compile-time errors on bad tokens?
   ├─ Yes → Unistyles 3 or Restyle
   └─ No → continue

Building a polished design system from scratch and want components included?
   ├─ Yes → Tamagui
   └─ No → continue

Tiny app, allergic to dependencies?
   ├─ Yes → StyleSheet
   └─ No → continue

When in doubt → NativeWind.
```

---

## Option A — NativeWind v4 (Recommended)

### Install

```bash
npx expo install nativewind tailwindcss react-native-reanimated react-native-safe-area-context
```

### Quick Pattern

`tailwind.config.js`:

```js
module.exports = {
  content: ['./app/**/*.{ts,tsx}', './src/**/*.{ts,tsx}'],
  presets: [require('nativewind/preset')],
  theme: {
    extend: {
      colors: {
        brand: { 50: '#f0f7ff', 500: '#0070f3', 900: '#001a3a' },
      },
    },
  },
};
```

`global.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

`babel.config.js`:

```js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: [
      ['babel-preset-expo', { jsxImportSource: 'nativewind' }],
      'nativewind/babel',
    ],
    plugins: ['react-native-reanimated/plugin'], // last
  };
};
```

`metro.config.js`:

```js
const { getDefaultConfig } = require('expo/metro-config');
const { withNativeWind } = require('nativewind/metro');

const config = getDefaultConfig(__dirname);
module.exports = withNativeWind(config, { input: './global.css' });
```

`nativewind-env.d.ts`:

```ts
/// <reference types="nativewind/types" />
```

Import once in root layout:

```tsx
import '../global.css';
```

Usage:

```tsx
<View className="rounded-2xl bg-white p-4 shadow-sm dark:bg-zinc-900">
  <Text className="text-base font-semibold text-zinc-900 dark:text-zinc-50">Hello</Text>
</View>
```

### When to pick NativeWind

- Team is web-fluent or has Tailwind muscle memory
- Want dark mode "for free" via `dark:` variant
- Need responsive variants on RN
- Comfortable with utility-first authoring

### When NOT to pick NativeWind

- Team rejects Tailwind on principle
- Need strict typed theme tokens (NativeWind types are looser than Unistyles/Restyle)
- Bundle size critical and you can't afford the Babel/Metro plugin overhead

### Deep Dive

**Dark mode** reads `useColorScheme` automatically:

```ts
import { useColorScheme } from 'nativewind';
const { setColorScheme } = useColorScheme();
setColorScheme('dark'); // 'light' | 'dark' | 'system'
```

**Platform variants**:

```tsx
<View className="bg-white ios:shadow-sm android:elevation-2" />
```

**Reanimated + NativeWind**:

```tsx
import Animated from 'react-native-reanimated';
<Animated.View className="bg-brand-500" style={animatedStyle} />
```

### Common Pitfalls (NativeWind)

- **Forgetting `import '../global.css';`** in root layout — classes silently no-op.
- **`content:` glob too narrow** — Tailwind doesn't see your files, classes get purged. Include both `app/**` and `src/**`.
- **Babel preset misconfigured** — `jsxImportSource: 'nativewind'` is required; missing it silently drops `className`.
- **Hot reload not picking up Tailwind config** — restart Metro with `--clear`.

---

## Option B — Unistyles 3

### Install

```bash
npx expo install react-native-unistyles react-native-nitro-modules
```

`react-native-nitro-modules` is a required peer — Unistyles 3 moved its runtime into a Nitro Module (C++/JSI). Without it the install fails at native build time.

`babel.config.js`:

```js
plugins: [
  'react-native-unistyles/plugin',
  'react-native-reanimated/plugin', // last
],
```

Unistyles 3 requires the New Architecture, which SDK 56 enables by default. Old-arch projects cannot run v3.

### Quick Pattern

`src/theme/index.ts`:

```ts
import { StyleSheet } from 'react-native-unistyles';

const lightTheme = {
  colors: { background: '#fff', text: '#000', brand: '#0070f3' },
  spacing: { sm: 8, md: 16, lg: 24 },
};

const darkTheme = {
  colors: { background: '#000', text: '#fff', brand: '#3392ff' },
  spacing: { sm: 8, md: 16, lg: 24 },
};

type AppThemes = { light: typeof lightTheme; dark: typeof darkTheme };

declare module 'react-native-unistyles' {
  export interface UnistylesThemes extends AppThemes {}
}

StyleSheet.configure({
  themes: { light: lightTheme, dark: darkTheme },
  settings: { adaptiveThemes: true },
});
```

Import once in root layout:

```tsx
import '@/theme';
```

Usage:

```tsx
import { StyleSheet } from 'react-native-unistyles';
import { View, Text } from 'react-native';

function Card({ title }: { title: string }) {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>{title}</Text>
    </View>
  );
}

const styles = StyleSheet.create((theme) => ({
  card: {
    backgroundColor: theme.colors.background,
    padding: theme.spacing.md,
    borderRadius: 16,
  },
  title: {
    color: theme.colors.text,
    fontSize: 16,
    fontWeight: '600',
  },
}));
```

### When to pick Unistyles

- Want fully typed theme tokens with autocomplete
- Don't want runtime className strings
- Need precise dark-mode + breakpoint support
- Already comfortable with `StyleSheet.create` shape

### When NOT to pick Unistyles

- Team is web-fluent and Tailwind-familiar (NativeWind feels more natural)
- Need a component library bundled (Unistyles is styling only)
- Don't want a Babel plugin in the toolchain

### Deep Dive

**Breakpoints and variants** are first-class:

```ts
const styles = StyleSheet.create((theme, rt) => ({
  card: {
    padding: { xs: theme.spacing.sm, md: theme.spacing.md, lg: theme.spacing.lg },
    backgroundColor: rt.colorScheme === 'dark' ? '#111' : '#fff',
  },
}));
```

**Compile-time theme errors**: `theme.colors.brnad` (typo) fails type-check. Tailwind config typos pass and fail silently.

**Why v3 is faster than v2** — v2 resolved styles in JS; theme/breakpoint changes re-rendered every component using `useStyles`. v3 holds runtime state in a Nitro Module and mutates the Fabric shadow tree directly from C++. A theme flip or orientation change does **zero React renders** — only screens with dynamic surface (theme switchers, responsive tablet UI, design-system variants) see this win; static-styled apps see less.

### Common Pitfalls (Unistyles)

- **Forgetting `@/theme` import in root layout** — themes don't register.
- **Missing `react-native-nitro-modules` peer** — native build fails; v3 cannot fall back to v2 runtime.
- **Running on old arch** — v3 requires Fabric/TurboModules; verify `app.json` doesn't disable New Arch (SDK 56 default is on).
- **Babel plugin order** — Reanimated must still be last.
- **Module augmentation typo** — themes don't autocomplete; check `declare module` block.

---

## Option C — Tamagui

### Install

```bash
npx expo install tamagui @tamagui/config @tamagui/babel-plugin
```

`babel.config.js`:

```js
plugins: [
  ['@tamagui/babel-plugin', { components: ['tamagui'], config: './tamagui.config.ts' }],
  'react-native-reanimated/plugin', // last
],
```

### Quick Pattern

`tamagui.config.ts`:

```ts
import { config } from '@tamagui/config/v3';
import { createTamagui } from 'tamagui';

const tamaguiConfig = createTamagui(config);
export default tamaguiConfig;
export type AppConfig = typeof tamaguiConfig;

declare module 'tamagui' {
  interface TamaguiCustomConfig extends AppConfig {}
}
```

Root layout:

```tsx
import { TamaguiProvider } from 'tamagui';
import tamaguiConfig from '../tamagui.config';

<TamaguiProvider config={tamaguiConfig}>
  <Stack />
</TamaguiProvider>
```

Usage:

```tsx
import { YStack, XStack, Text, Button } from 'tamagui';

<YStack padding="$4" gap="$2" backgroundColor="$background">
  <Text fontSize="$6" fontWeight="700">Welcome</Text>
  <XStack gap="$2">
    <Button theme="active">Sign in</Button>
    <Button variant="outlined">Sign up</Button>
  </XStack>
</YStack>
```

### When to pick Tamagui

- Want styling + components + animations from a single library
- Building a polished design system from scratch
- Team comfortable with prop-based styling (no className, no StyleSheet)
- Want a web build (Tamagui ships universal components)

### When NOT to pick Tamagui

- Already have a component library
- Bundle size critical (Tamagui adds substantial weight)
- Team allergic to prop-based styling

### Deep Dive

**Optimizing compiler** is the killer feature — Tamagui's Babel plugin flattens components and extracts styles at build time, reducing runtime work substantially. Without it, perf is mediocre.

**Themes and tokens** are highly configurable. `$2`, `$4` are spacing tokens; `$background`, `$color` are theme tokens.

### Common Pitfalls (Tamagui)

- **Skipping the Babel plugin** — runtime perf suffers.
- **Mixing Tamagui components with raw RN** — fine, but loses some of the optimizer's benefit.
- **Theme config mistakes** — types are deep; debug with `tamagui-doctor`.

---

## Option D — StyleSheet (Built-in)

### Install

None. Built into React Native.

### Quick Pattern

```tsx
import { View, Text, StyleSheet, useColorScheme } from 'react-native';

function Card({ title }: { title: string }) {
  const scheme = useColorScheme();
  const styles = scheme === 'dark' ? darkStyles : lightStyles;
  return (
    <View style={styles.card}>
      <Text style={styles.title}>{title}</Text>
    </View>
  );
}

const lightStyles = StyleSheet.create({
  card: { backgroundColor: '#fff', padding: 16, borderRadius: 16 },
  title: { color: '#000', fontSize: 16, fontWeight: '600' },
});

const darkStyles = StyleSheet.create({
  card: { backgroundColor: '#111', padding: 16, borderRadius: 16 },
  title: { color: '#fff', fontSize: 16, fontWeight: '600' },
});
```

### When to pick StyleSheet

- Tiny app where any dep is too much
- Brownfield where bundle size is critical
- Team has deep RN experience and existing patterns
- Building a library that should not impose a styling system on consumers

### When NOT to pick StyleSheet

- Team wants typed themes (StyleSheet has none)
- Need design tokens shared across components without manual extraction
- Building anything beyond a few screens (boilerplate compounds)

### Deep Dive

For a poor-man's theme system without dependencies:

```ts
// src/theme/tokens.ts
export const tokens = {
  colors: { background: '#fff', text: '#000', brand: '#0070f3' },
  spacing: { sm: 8, md: 16, lg: 24 },
};
```

Then `StyleSheet.create({ card: { padding: tokens.spacing.md } })`. Manual, but typed.

### Common Pitfalls (StyleSheet)

- **Duplicating dark/light style objects** — without a theme system, you're writing each twice.
- **Inline `style={{}}` objects** — new reference every render; breaks FlashList memo and triggers wasted re-renders.
- **Numbers vs strings for sizes** — `marginTop: '16'` is a no-op; must be `16` (number).

---

## Option E — Restyle

### Install

```bash
npx expo install @shopify/restyle
```

### Quick Pattern

`src/theme/index.ts`:

```ts
import { createTheme } from '@shopify/restyle';

const palette = { white: '#fff', black: '#000', brand: '#0070f3' };

const theme = createTheme({
  colors: {
    background: palette.white,
    text: palette.black,
    brand: palette.brand,
  },
  spacing: { s: 8, m: 16, l: 24 },
  textVariants: {
    body: { fontSize: 16, color: 'text' },
    header: { fontSize: 24, fontWeight: '700', color: 'text' },
  },
});

export type Theme = typeof theme;
export default theme;
```

Components:

```tsx
import { createBox, createText } from '@shopify/restyle';
import { Theme } from '@/theme';

const Box = createBox<Theme>();
const Text = createText<Theme>();

<Box backgroundColor="background" padding="m" borderRadius={16}>
  <Text variant="header">Hello</Text>
</Box>
```

Provider:

```tsx
import { ThemeProvider } from '@shopify/restyle';
import theme from '@/theme';

<ThemeProvider theme={theme}>
  <Stack />
</ThemeProvider>
```

### When to pick Restyle

- Want strict typed theme tokens as props
- Comfortable with prop-based styling but want lighter than Tamagui
- Team values explicit, narrow APIs

### When NOT to pick Restyle

- Need utility-first ergonomics → NativeWind
- Need component library → Tamagui
- Team wants className-based styling

### Deep Dive

Restyle wraps RN primitives with typed prop interfaces. Every prop is a theme token, not a raw value — `backgroundColor="brand"` (token) instead of `backgroundColor="#0070f3"` (raw). Makes refactoring themes safe.

### Common Pitfalls (Restyle)

- **Passing raw values** — defeats the typing. Use tokens.
- **Forgetting `<ThemeProvider>`** — components crash with "no theme found."
- **No dark mode helper** — need to swap the theme manually based on `useColorScheme`.

---

## Cross-Option Notes

- **All options coexist with Reanimated** — animated styles still work.
- **Migration cost is per-component**, so partial migration is feasible (NativeWind classes alongside a Restyle Box, for example).
- **Bundle impact**: StyleSheet < NativeWind ≈ Restyle < Unistyles < Tamagui (rough ordering).
- **Type safety**: Tamagui ≈ Unistyles ≈ Restyle > NativeWind > StyleSheet.
