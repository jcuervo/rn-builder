# Stack: Navigation

## Overview

Navigation defines how screens connect, how URLs map to UI, and how providers compose at the app root. The pick is hard to migrate later — both options below produce the same end-user experience, but the internal API and file layout differ substantially.

## Menu

| Option | One-line trade-off | Subpath |
|---|---|---|
| **Expo Router** (Recommended) | File-based routing, automatic deep links, typed routes, web support, conventions over config | `expo-router` |
| React Navigation | Imperative API, more flexible nesting, larger ecosystem of patterns, manual URL config | `@react-navigation/native` + stack/tab/drawer packages |

## Decision Flow

```
Need URL-addressable routes (deep links work without manual config)?
   ├─ Yes → Expo Router
   └─ No → consider both

Want to share routes with a web build of the same app?
   ├─ Yes → Expo Router (it generates web routes)
   └─ No → either works

Migrating from a React Navigation app already in production?
   ├─ Yes → React Navigation (don't rebuild navigation just to switch)
   └─ No → Expo Router

Need deeply imperative navigation (push 3, then replace, then go back 2, conditionally)?
   ├─ Yes → React Navigation has the more mature imperative API
   └─ No → Expo Router

When in doubt → Expo Router.
```

---

## Option A — Expo Router (Recommended)

### Install

`create-expo-app --template default` already includes it. To add to an existing project:

```bash
npx expo install expo-router react-native-screens react-native-safe-area-context
```

`package.json`:

```json
{
  "main": "expo-router/entry"
}
```

`app.json`:

```json
{
  "expo": {
    "scheme": "myapp",
    "experiments": { "typedRoutes": true }
  }
}
```

### Quick Pattern

`app/_layout.tsx` — root layout (providers go here):

```tsx
import 'react-native-gesture-handler';
import '../global.css';
import { Stack } from 'expo-router';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { GestureHandlerRootView } from 'react-native-gesture-handler';
import * as Sentry from '@sentry/react-native';

Sentry.init({ dsn: process.env.EXPO_PUBLIC_SENTRY_DSN, enabled: !__DEV__ });

const queryClient = new QueryClient();

function RootLayout() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <QueryClientProvider client={queryClient}>
        <Stack screenOptions={{ headerShown: false }}>
          <Stack.Screen name="(tabs)" />
          <Stack.Screen name="(auth)" />
          <Stack.Screen name="+not-found" />
        </Stack>
      </QueryClientProvider>
    </GestureHandlerRootView>
  );
}

export default Sentry.wrap(RootLayout);
```

`app/(tabs)/_layout.tsx`:

```tsx
import { Tabs } from 'expo-router';

export default function TabsLayout() {
  return (
    <Tabs screenOptions={{ headerShown: false }}>
      <Tabs.Screen name="index" options={{ title: 'Home' }} />
      <Tabs.Screen name="settings" options={{ title: 'Settings' }} />
    </Tabs>
  );
}
```

### When to pick Expo Router

- New project
- App will have a companion web build (Expo Router emits web routes)
- Deep links are important
- Team is web-fluent (file-based feels familiar)

### When NOT to pick Expo Router

- Existing production app on React Navigation (don't migrate without reason)
- Heavily imperative navigation (modal-on-modal-on-bottom-sheet-on-stack)
- Team has strong React Navigation experience and a working pattern library

### Deep Dive

#### Route groups vs nested stacks

- `(tabs)` and `(auth)` are **route groups** — parentheses hide the segment from the URL but still nest layouts.
- Use route groups for **layout switching** (auth shell vs main shell).
- Use nested stacks for **screen hierarchy** within a single shell.

```
app/
├── _layout.tsx              # Root stack
├── (auth)/
│   ├── _layout.tsx          # Auth stack (no tabs, no header)
│   ├── sign-in.tsx          # URL: /sign-in
│   └── sign-up.tsx
└── (tabs)/
    ├── _layout.tsx          # Tab bar
    ├── index.tsx            # URL: /
    └── settings/
        ├── _layout.tsx      # Nested stack inside settings tab
        ├── index.tsx        # URL: /settings
        └── profile.tsx      # URL: /settings/profile
```

#### Auth-gated routing

```tsx
import { Redirect, Stack, useSegments } from 'expo-router';
import { useAuthStore } from '@/features/auth/store';

function RootLayout() {
  const isSignedIn = useAuthStore((s) => s.isSignedIn);
  const segments = useSegments();
  const inAuthGroup = segments[0] === '(auth)';

  if (!isSignedIn && !inAuthGroup) return <Redirect href="/(auth)/sign-in" />;
  if (isSignedIn && inAuthGroup) return <Redirect href="/(tabs)" />;

  return <Stack screenOptions={{ headerShown: false }} />;
}
```

For Clerk or Supabase, use their official Expo guards instead of rolling your own.

#### Typed routes

With `experiments.typedRoutes: true`, `<Link href="/(tabs)/settings/profile" />` is type-checked at compile time. Restart Metro after enabling.

#### Modal presentation

```tsx
<Stack.Screen
  name="cart"
  options={{ presentation: 'modal', animation: 'slide_from_bottom' }}
/>
```

#### Deep links

```json
{ "expo": { "scheme": "myapp" } }
```

`myapp://settings/profile` → `app/(tabs)/settings/profile.tsx`. For universal links (https://), configure Associated Domains + Digital Asset Links — see Expo's linking docs.

### Common Pitfalls (Expo Router)

- **Providers below `Stack`** — they get unmounted on route change. Put `QueryClientProvider`, `GestureHandlerRootView`, theme providers in `_layout.tsx` *above* `Stack`.
- **Forgetting `import 'react-native-gesture-handler';`** at the top of `_layout.tsx` — gestures silently fail.
- **Forgetting `import '../global.css';`** — NativeWind classes don't apply.
- **Using `useRouter().push()` for back navigation** — use `router.back()`.
- **Forgetting `Sentry.wrap()` on the root export** — screen transitions don't get traced.

---

## Option B — React Navigation

### Install

```bash
npx expo install @react-navigation/native react-native-screens react-native-safe-area-context
npx expo install @react-navigation/native-stack @react-navigation/bottom-tabs
```

### Quick Pattern

`App.tsx`:

```tsx
import 'react-native-gesture-handler';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const RootStack = createNativeStackNavigator<RootStackParamList>();
const Tabs = createBottomTabNavigator<TabParamList>();

type RootStackParamList = {
  Tabs: undefined;
  Auth: undefined;
  ProductDetail: { productId: string };
};

type TabParamList = {
  Home: undefined;
  Settings: undefined;
};

const queryClient = new QueryClient();

function TabsNavigator() {
  return (
    <Tabs.Navigator screenOptions={{ headerShown: false }}>
      <Tabs.Screen name="Home" component={HomeScreen} />
      <Tabs.Screen name="Settings" component={SettingsScreen} />
    </Tabs.Navigator>
  );
}

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <NavigationContainer>
        <RootStack.Navigator screenOptions={{ headerShown: false }}>
          <RootStack.Screen name="Tabs" component={TabsNavigator} />
          <RootStack.Screen name="ProductDetail" component={ProductDetailScreen} />
        </RootStack.Navigator>
      </NavigationContainer>
    </QueryClientProvider>
  );
}
```

### When to pick React Navigation

- Existing app already uses it
- Deep imperative navigation needs (custom transitions, complex modal stacks)
- Team has invested in React Navigation patterns

### When NOT to pick React Navigation

- New greenfield project with no constraint
- Need a web build of the same app
- Team is small and file-based routing reduces decision overhead

### Deep Dive

#### Typed param lists

Each navigator's screens get a `ParamList` type. Use `NativeStackScreenProps`:

```tsx
import type { NativeStackScreenProps } from '@react-navigation/native-stack';

type Props = NativeStackScreenProps<RootStackParamList, 'ProductDetail'>;

function ProductDetailScreen({ route, navigation }: Props) {
  const { productId } = route.params; // typed
  // ...
}
```

#### Deep linking config

Manual — define a `linking` config and pass to `NavigationContainer`:

```tsx
const linking = {
  prefixes: ['myapp://', 'https://myapp.com'],
  config: {
    screens: {
      Tabs: {
        screens: {
          Home: '',
          Settings: 'settings',
        },
      },
      ProductDetail: 'product/:productId',
    },
  },
};

<NavigationContainer linking={linking}>...</NavigationContainer>
```

Expo Router does this automatically from the file tree; React Navigation requires this config block.

#### Auth flow

Conditional navigators:

```tsx
function RootNavigator() {
  const isSignedIn = useAuthStore((s) => s.isSignedIn);
  return isSignedIn
    ? <RootStack.Navigator>...</RootStack.Navigator>
    : <AuthStack.Navigator>...</AuthStack.Navigator>;
}
```

#### Modals

```tsx
<RootStack.Screen
  name="Cart"
  component={CartScreen}
  options={{ presentation: 'modal', animation: 'slide_from_bottom' }}
/>
```

Same options as Expo Router under the hood — both wrap `react-native-screens`.

### Common Pitfalls (React Navigation)

- **Forgetting `react-native-gesture-handler` import at the top of the entry file** — gestures silently fail.
- **`NavigationContainer` mounted multiple times** — causes "Another navigator is already registered" warnings.
- **Param list types out of sync with actual screens** — runtime crashes at navigation time.
- **`linking` config drifts from screen names** — deep links 404 silently.
- **Heavy logic in screen components** — same anti-pattern as Expo Router routes; lift to feature components.

---

## Cross-Option Notes

- Both require `react-native-screens` and `react-native-safe-area-context`.
- Both work with `Sentry.wrap()` for navigation tracing.
- Both honor `react-native-gesture-handler` if imported correctly.
- Switching between them is a non-trivial migration — pick deliberately.
