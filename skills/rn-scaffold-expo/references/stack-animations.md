# Stack: Animations

## Overview

Animations on RN have two performance regimes: **on the JS thread** (laggy under load) or **on the UI thread** (smooth at 60+ FPS). Modern picks all run on the UI thread.

## Menu

| Option | One-line trade-off | Subpath |
|---|---|---|
| **Reanimated 4 + Gesture Handler** (Recommended) | UI-thread worklets + declarative CSS animations API, imperative + declarative, max flexibility | `react-native-reanimated` + `react-native-worklets` + `react-native-gesture-handler` |
| LayoutAnimation | Built-in, zero deps, layout-only (no transforms) | (built-in) |
| Lottie | Plays After Effects JSON animations | `lottie-react-native` |

## Decision Flow

```
Imperative gestures (pan, pinch, swipe, drag-to-dismiss)?
   └─ Reanimated + Gesture Handler

Simple declarative transitions (fade, scale, slide on mount)?
   └─ Reanimated 4 entering/exiting presets, or Reanimated 4 CSS animations API

Just animating layout changes (list expand/collapse, modal slide)?
   └─ LayoutAnimation (built-in, no deps)

Pre-built animation from a designer (loading spinner, illustration)?
   └─ Lottie

Animating with a 2D physics or particle system?
   └─ Reanimated (with custom worklets) or Skia (out of scope here)

Most projects use Reanimated + Gesture Handler as the foundation; Lottie alongside for branded illustrations.
```

---

## Option A — Reanimated 4 + Gesture Handler (Recommended)

### Install

```bash
npx expo install react-native-reanimated react-native-worklets react-native-gesture-handler
```

Reanimated 4 split worklets into a dedicated `react-native-worklets` peer package. Installing Reanimated without it will error on first worklet evaluation. Reanimated 4 also requires the New Architecture, which SDK 56 enables by default.

`babel.config.js`:

```js
plugins: [
  // ...other plugins
  'react-native-reanimated/plugin', // MUST be last
],
```

`app/_layout.tsx`:

```tsx
import 'react-native-gesture-handler'; // MUST be first import
import { GestureHandlerRootView } from 'react-native-gesture-handler';

<GestureHandlerRootView style={{ flex: 1 }}>
  <Stack />
</GestureHandlerRootView>
```

### Quick Pattern

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
} from 'react-native-reanimated';
import { Pressable } from 'react-native';

export function PressableScale({ children }: { children: React.ReactNode }) {
  const scale = useSharedValue(1);
  const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }));

  return (
    <Pressable
      onPressIn={() => { scale.value = withSpring(0.95); }}
      onPressOut={() => { scale.value = withSpring(1); }}
    >
      <Animated.View style={style}>{children}</Animated.View>
    </Pressable>
  );
}
```

Gesture:

```tsx
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated';

const translateX = useSharedValue(0);

const pan = Gesture.Pan()
  .onUpdate((e) => { translateX.value = e.translationX; })
  .onEnd(() => { translateX.value = withSpring(0); });

const style = useAnimatedStyle(() => ({
  transform: [{ translateX: translateX.value }],
}));

<GestureDetector gesture={pan}>
  <Animated.View style={style} />
</GestureDetector>
```

### When to pick Reanimated + Gesture Handler

- Foundation for every project — almost always installed even if you also use Lottie on top
- Custom gestures
- Performance-critical animations
- Complex orchestration (sequences, parallel, conditional)

### When NOT to pick Reanimated + Gesture Handler

- Truly only need simple layout transitions → LayoutAnimation
- Only need designer-exported animations → Lottie

### Deep Dive

**Shared values vs state**:

```ts
const scale = useSharedValue(1);    // UI thread, no re-render
const [count, setCount] = useState(0); // JS thread, triggers re-render
```

Drive animations from shared values. Drive UI structure from state.

**Worklets** run on the UI thread:

```ts
const style = useAnimatedStyle(() => {
  'worklet';
  return { opacity: scale.value };
});
```

Call back to JS with `runOnJS`:

```ts
import { runOnJS } from 'react-native-reanimated';

const onComplete = () => console.log('done');

const style = useAnimatedStyle(() => {
  'worklet';
  if (scale.value === 0) runOnJS(onComplete)();
  return { transform: [{ scale: scale.value }] };
});
```

**Entering / exiting presets**:

```tsx
import { FadeIn, FadeOut } from 'react-native-reanimated';

<Animated.View entering={FadeIn.duration(200)} exiting={FadeOut} />
```

Built-in: `FadeIn/Out`, `SlideIn*`, `ZoomIn*`, `BounceIn*`, plus `Layout` for position transitions.

**Layout animation**:

```tsx
import Animated, { LinearTransition } from 'react-native-reanimated';
<Animated.View layout={LinearTransition.duration(300)} />
```

**CSS animations API (Reanimated 4)**:

For simple state-driven transitions, you can skip shared values entirely and animate via style props — Reanimated reads the prop deltas and runs them on the UI thread:

```tsx
import Animated from 'react-native-reanimated';

<Animated.View
  style={{
    opacity: isOpen ? 1 : 0,
    transform: [{ scale: isOpen ? 1 : 0.95 }],
    transitionProperty: ['opacity', 'transform'],
    transitionDuration: 200,
  }}
/>
```

This is the declarative path that previously required Moti. Use it for fades/scales tied to a single state flip; drop to `useSharedValue` + `useAnimatedStyle` when you need gesture-driven or orchestrated animations.

### Common Pitfalls (Reanimated)

- **Plugin not last in `babel.config.js`** — silent worklet failures: "Reanimated failed to create a worklet."
- **Missing `react-native-worklets` peer (Reanimated 4)** — install both packages or worklets won't initialize.
- **Forgetting `import 'react-native-gesture-handler';`** as the first import — gestures silently no-op.
- **Calling JS from a worklet without `runOnJS`** — crash or undefined behavior.
- **Using `Animated.View` from `react-native`** instead of from `react-native-reanimated` — runs on JS thread.
- **Reading `.value` outside a worklet during render** — works but warns. Use `useAnimatedStyle`.
- **Animating layout-affecting properties (`width`, `height`)** — janky. Prefer `transform` + `opacity`, or `LayoutAnimation`.

---

## Option B — LayoutAnimation (Built-in)

### Install

None.

### Quick Pattern

```tsx
import { LayoutAnimation, View } from 'react-native';
import { useState } from 'react';

const [expanded, setExpanded] = useState(false);

const toggle = () => {
  LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut);
  setExpanded((e) => !e);
};

<View style={{ height: expanded ? 200 : 50 }}>
  {/* content */}
</View>;
```

On Android, enable explicitly in app init:

```ts
import { Platform, UIManager } from 'react-native';

if (Platform.OS === 'android' && UIManager.setLayoutAnimationEnabledExperimental) {
  UIManager.setLayoutAnimationEnabledExperimental(true);
}
```

### When to pick LayoutAnimation

- Single-prop layout changes (height, width, position)
- Need zero dependencies
- Library code that shouldn't impose Reanimated

### When NOT to pick LayoutAnimation

- Anything with transforms or opacity
- Gesture-driven animation
- Cross-component orchestration

### Common Pitfalls (LayoutAnimation)

- **Forgetting Android enable** — works on iOS, no-op on Android.
- **Animating transforms** — not supported; use Reanimated.
- **Multiple `configureNext` calls per frame** — only the last one wins.

---

## Option C — Lottie

### Install

```bash
npx expo install lottie-react-native
```

### Quick Pattern

```tsx
import LottieView from 'lottie-react-native';

<LottieView
  source={require('@/assets/loading.json')}
  autoPlay
  loop
  style={{ width: 200, height: 200 }}
/>
```

Imperative control:

```tsx
import { useRef } from 'react';
import LottieView from 'lottie-react-native';

const animation = useRef<LottieView>(null);

<LottieView ref={animation} source={...} loop={false} />

// later:
animation.current?.play();
animation.current?.reset();
```

### When to pick Lottie

- Designer ships After Effects animations
- Splash screen, loading state, success/error animations
- Illustrations with motion

### When NOT to pick Lottie

- Animation tied to gesture or shared state (Reanimated is right)
- Need to control animation procedurally with computed values

### Deep Dive

Lottie JSON files can be large (100KB+ per animation). Optimize via:

- Use a single layered JSON instead of multiple separate files
- Run through [lottie-optimizer](https://github.com/wearehathway/lottie-optimizer)
- Lazy-load animations not visible on first screen

### Common Pitfalls (Lottie)

- **Massive JSON files** — bundle bloat. Optimize before shipping.
- **Auto-play in offscreen views** — wastes CPU. Pause when not visible.

---

## Cross-Option Notes

- **Reanimated + Gesture Handler is the default foundation.** Even projects that use Lottie still install it.
- **`Animated` from `react-native` is forbidden** for new code per the agent's critical rules.
- **Layout vs transform** — transforms (`scale`, `translateX`, `rotate`) run on the GPU; layout (`width`, `height`) re-flows. Prefer transforms.
- **Profile before optimizing animations** — read `~/.claude/skills/react-native-best-practices/references/js-animations-reanimated.md` for diagnostics.
