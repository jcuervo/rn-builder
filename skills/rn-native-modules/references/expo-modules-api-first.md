# Expo Modules API — First Choice

For 95% of native bridging, use Expo Modules. Turbo Modules directly only as fallback.

## Quick Command

Scaffold a module inside an Expo project:

```bash
npx create-expo-module@latest --local my-module
```

This generates:

```
modules/my-module/
├── src/
│   ├── MyModule.ts                # JS API + TS types
│   ├── MyModule.types.ts
│   └── index.ts
├── ios/
│   └── MyModule.swift              # Swift implementation
├── android/
│   └── src/main/java/expo/modules/mymodule/MyModule.kt
└── expo-module.config.json
```

Use it from app code:

```ts
import MyModule from '@/modules/my-module';

const result = await MyModule.doSomething('input');
```

## Default Choice

- **`create-expo-module --local`** for project-internal modules.
- **`create-expo-module`** (no `--local`) when publishing to npm for other projects to consume.
- Module name follows `kebab-case`; class names `PascalCase`.

## When to Deviate

| Condition | Use this instead |
|---|---|
| Need synchronous JSI return values | Turbo Module directly — see [turbo-module-ios.md](turbo-module-ios.md) |
| Need to ship outside Expo's ecosystem | Turbo Module — works for bare RN too |
| Only modifying native config (no JS API) | Config plugin only — see [prebuild-config-plugins.md](prebuild-config-plugins.md) |
| Existing community module already does this | Use it. Stop. |

## Deep Dive

### The DSL

Expo Modules uses a declarative Swift / Kotlin DSL.

**Swift (`ios/MyModule.swift`):**

```swift
import ExpoModulesCore

public class MyModule: Module {
  public func definition() -> ModuleDefinition {
    Name("MyModule")

    Constants([
      "PI": Double.pi,
    ])

    Function("hello") {
      return "Hello from native!"
    }

    AsyncFunction("fetchData") { (url: URL) -> [String: Any] in
      let (data, _) = try await URLSession.shared.data(from: url)
      let json = try JSONSerialization.jsonObject(with: data) as? [String: Any]
      return json ?? [:]
    }

    Events("onLocationUpdate")

    OnCreate {
      // module init
    }

    OnDestroy {
      // cleanup
    }
  }
}
```

**Kotlin (`android/src/main/java/expo/modules/mymodule/MyModule.kt`):**

```kotlin
package expo.modules.mymodule

import expo.modules.kotlin.modules.Module
import expo.modules.kotlin.modules.ModuleDefinition
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.net.URL

class MyModule : Module() {
  override fun definition() = ModuleDefinition {
    Name("MyModule")

    Constants("PI" to Math.PI)

    Function("hello") {
      "Hello from native!"
    }

    AsyncFunction("fetchData") { url: String ->
      withContext(Dispatchers.IO) {
        URL(url).readText()
      }
    }

    Events("onLocationUpdate")

    OnCreate { /* init */ }
    OnDestroy { /* cleanup */ }
  }
}
```

### JS-side typing

```ts
// modules/my-module/src/MyModule.types.ts
export type FetchedData = {
  id: string;
  title: string;
};

// modules/my-module/src/index.ts
import { requireNativeModule } from 'expo';
import type { FetchedData } from './MyModule.types';

interface MyModuleNative {
  PI: number;
  hello(): string;
  fetchData(url: string): Promise<FetchedData>;
  addListener(event: 'onLocationUpdate', cb: (e: { lat: number; lng: number }) => void): void;
  removeAllListeners(event: 'onLocationUpdate'): void;
}

export default requireNativeModule<MyModuleNative>('MyModule');
```

`requireNativeModule` throws clearly if the native side isn't registered — much better than the silent `undefined` you get from older RN module APIs.

### Sync vs async

- `Function { ... }` — synchronous, runs on the calling thread. Use only for pure, fast functions (constants, cached lookups). Blocking the JS thread = jank.
- `AsyncFunction { ... }` — runs on a native thread, returns a Promise. **Default for anything that might take more than ~1ms.**

For most vendor SDK wrappers, every method is `AsyncFunction`.

### Events

```swift
Events("onLocationUpdate")

// Later, fire from native:
sendEvent("onLocationUpdate", ["lat": 37.0, "lng": -122.0])
```

```ts
import { EventEmitter } from 'expo';
import MyModule from '@/modules/my-module';

const emitter = new EventEmitter(MyModule);
const sub = emitter.addListener('onLocationUpdate', ({ lat, lng }) => {
  console.log(lat, lng);
});
// later:
sub.remove();
```

### Views (native UI components)

If exposing a native view (e.g., a custom map):

```swift
public class MyModule: Module {
  public func definition() -> ModuleDefinition {
    Name("MyModule")

    View(MyMapView.self) {
      Prop("zoom") { (view: MyMapView, zoom: Double) in
        view.zoomLevel = zoom
      }
      Events("onRegionChange")
    }
  }
}
```

```ts
import { requireNativeViewManager } from 'expo-modules-core';
const NativeView = requireNativeViewManager('MyModule');

<NativeView zoom={12} onRegionChange={(e) => ...} />
```

### Adding to the app

`--local` modules are autodetected from `modules/`. Rebuild the dev client after generation:

```bash
npx expo prebuild --clean
npx expo run:ios
npx expo run:android
```

## Common Pitfalls

- **`Function` for slow work** — blocks JS thread. Default to `AsyncFunction`.
- **Forgetting `requireNativeModule` argument** matching the `Name(...)` in Swift/Kotlin — silent module-not-registered errors.
- **No `OnDestroy` cleanup** — listeners leak across reloads in dev, leading to phantom events.
- **Adding the module then forgetting `prebuild --clean`** — JS imports the new module but native side isn't compiled in. `requireNativeModule` throws.
- **Type drift between Swift / Kotlin / TS** — Swift accepts `Double`, Kotlin reads `Float`, TS expects `number`. Pick `number` ↔ `Double` ↔ `Double` to avoid silent precision loss.
- **Sync `Function` returning `Promise`** — not supported. Use `AsyncFunction`.
