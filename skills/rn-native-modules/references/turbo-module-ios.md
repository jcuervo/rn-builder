# Turbo Module — iOS (Fallback)

Direct Turbo Module path for cases where Expo Modules can't express the API. **Try [expo-modules-api-first.md](expo-modules-api-first.md) first.**

## When to Reach for This

- Module ships to bare RN consumers (not just Expo apps).
- Need JSI synchronous return values from the JS thread.
- Migrating an existing legacy native module to the new architecture.
- Need bindings to a C++ library that Expo Modules can't wrap cleanly.

If none of the above apply, stop and use Expo Modules.

## Quick Pattern

Use Codegen (RN ships it). Declare the spec in TypeScript:

```ts
// src/specs/NativeMyModule.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  // Sync method (rare — only when needed)
  multiply(a: number, b: number): number;
  // Async method (default)
  fetchData(url: string): Promise<{ id: string; title: string }>;
  // Event method
  addListener(eventName: string): void;
  removeListeners(count: number): void;
}

export default TurboModuleRegistry.getEnforcing<Spec>('MyModule');
```

`package.json`:

```json
{
  "codegenConfig": {
    "name": "MyModuleSpec",
    "type": "modules",
    "jsSrcsDir": "src/specs"
  }
}
```

Run codegen:

```bash
cd ios
bundle exec pod install
# Codegen runs automatically during pod install
```

Swift implementation (`ios/MyModule.swift`):

```swift
import Foundation
import React

@objc(MyModule)
class MyModule: NSObject, RCTBridgeModule {
  static func moduleName() -> String! { "MyModule" }
  static func requiresMainQueueSetup() -> Bool { false }

  @objc func multiply(_ a: NSNumber, b: NSNumber) -> NSNumber {
    return NSNumber(value: a.doubleValue * b.doubleValue)
  }

  @objc func fetchData(_ url: NSString,
                       resolve: @escaping RCTPromiseResolveBlock,
                       reject: @escaping RCTPromiseRejectBlock) {
    Task {
      do {
        let (data, _) = try await URLSession.shared.data(from: URL(string: url as String)!)
        let json = try JSONSerialization.jsonObject(with: data)
        resolve(json)
      } catch {
        reject("E_FETCH", error.localizedDescription, error)
      }
    }
  }
}
```

Bridging header (`ios/MyModule.h`):

```objc
#import <React/RCTBridgeModule.h>

@interface RCT_EXTERN_MODULE(MyModule, NSObject)

RCT_EXTERN_METHOD(multiply:(NSNumber *)a b:(NSNumber *)b)
RCT_EXTERN_METHOD(fetchData:(NSString *)url
                  resolve:(RCTPromiseResolveBlock)resolve
                  reject:(RCTPromiseRejectBlock)reject)

@end
```

`MyModule.podspec`:

```ruby
Pod::Spec.new do |s|
  s.name         = "MyModule"
  s.version      = "1.0.0"
  s.summary      = "My module"
  s.homepage     = "https://example.com"
  s.license      = "MIT"
  s.authors      = { "You" => "you@example.com" }
  s.platforms    = { :ios => "13.0" }
  s.source       = { :git => "https://example.com/repo.git", :tag => "#{s.version}" }
  s.source_files = "ios/**/*.{h,m,swift}"

  install_modules_dependencies(s)
end
```

## Threading

| Pattern | Thread | Use when |
|---|---|---|
| `requiresMainQueueSetup() → false` + plain `@objc` method | Native worker thread | Default — never block the JS or main thread |
| `requiresMainQueueSetup() → true` | Setup on main, calls on worker | Module that touches UIKit during init |
| Async + `Task { ... }` | Background, returns via Promise | Default for I/O |

Read `~/.claude/skills/react-native-best-practices/references/native-threading-model.md` before optimizing.

## When You Actually Need Sync

Sync (non-Promise) Turbo Module methods block the JS thread. Justified only for:

- Reading a fast cache (single-digit microseconds)
- Constant lookup
- Pure CPU math returning a primitive

If the call can take >1ms, make it async. No exceptions.

## Errors

```swift
reject("E_FETCH", "Failed to fetch URL", NSError(domain: "MyModule", code: 1))
```

Use stable error codes — JS code matches on them:

```ts
try {
  await MyModule.fetchData(url);
} catch (e: any) {
  if (e.code === 'E_FETCH') { /* handle */ }
}
```

Don't put PII in error messages — they end up in Sentry.

## Events

```swift
import React

@objc(MyModule)
class MyModule: RCTEventEmitter {
  override func supportedEvents() -> [String]! {
    return ["onLocationUpdate"]
  }

  func fire(lat: Double, lng: Double) {
    sendEvent(withName: "onLocationUpdate", body: ["lat": lat, "lng": lng])
  }
}
```

```ts
import { NativeEventEmitter, NativeModules } from 'react-native';
const emitter = new NativeEventEmitter(NativeModules.MyModule);
const sub = emitter.addListener('onLocationUpdate', ({ lat, lng }) => {});
```

## Adding to an Expo App

If you're inside an Expo project that needs a Turbo Module (and not the Expo Modules API):

1. Create a local package: `modules/my-module/`
2. Add a config plugin to ensure pod install picks it up — see [prebuild-config-plugins.md](prebuild-config-plugins.md)
3. `npx expo prebuild --clean && npx expo run:ios`

In most cases, Expo Modules will fit. Turbo Module direct path adds maintenance cost.

## Common Pitfalls

- **`requiresMainQueueSetup` defaulting to `true`** — every method runs on main, JS thread queues up. Default `false`.
- **Sync methods for slow work** — see "When You Actually Need Sync" above.
- **No Codegen spec** — module works in dev, fails in new arch release builds with `TypeError: cannot read property of undefined`.
- **Forgetting `RCT_EXTERN_METHOD` for new methods** — silent "method not found" at runtime.
- **PII in reject messages** — Sentry leaks. Strip first.
- **No deployment target on the podspec** — installs fail on devices with older iOS.
