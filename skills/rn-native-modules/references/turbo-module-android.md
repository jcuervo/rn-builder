# Turbo Module — Android (Fallback)

Direct Turbo Module path for cases where Expo Modules can't express the API. **Try [expo-modules-api-first.md](expo-modules-api-first.md) first.**

## Quick Pattern

Spec (shared TS — same as [iOS](turbo-module-ios.md)):

```ts
// src/specs/NativeMyModule.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  multiply(a: number, b: number): number;
  fetchData(url: string): Promise<{ id: string; title: string }>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('MyModule');
```

Kotlin implementation (`android/src/main/java/com/example/MyModule.kt`):

```kotlin
package com.example

import com.facebook.react.bridge.Promise
import com.facebook.react.bridge.ReactApplicationContext
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import java.net.URL
import org.json.JSONObject

class MyModule(reactContext: ReactApplicationContext) :
  NativeMyModuleSpec(reactContext) {

  override fun getName(): String = NAME

  override fun multiply(a: Double, b: Double): Double = a * b

  override fun fetchData(url: String, promise: Promise) {
    CoroutineScope(Dispatchers.IO).launch {
      try {
        val text = URL(url).readText()
        val json = JSONObject(text)
        val result = com.facebook.react.bridge.Arguments.createMap().apply {
          putString("id", json.getString("id"))
          putString("title", json.getString("title"))
        }
        promise.resolve(result)
      } catch (e: Exception) {
        promise.reject("E_FETCH", e.message, e)
      }
    }
  }

  companion object {
    const val NAME = "MyModule"
  }
}
```

Package (`android/src/main/java/com/example/MyModulePackage.kt`):

```kotlin
package com.example

import com.facebook.react.TurboReactPackage
import com.facebook.react.bridge.NativeModule
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.module.model.ReactModuleInfo
import com.facebook.react.module.model.ReactModuleInfoProvider

class MyModulePackage : TurboReactPackage() {
  override fun getModule(name: String, ctx: ReactApplicationContext): NativeModule? =
    if (name == MyModule.NAME) MyModule(ctx) else null

  override fun getReactModuleInfoProvider() = ReactModuleInfoProvider {
    mapOf(
      MyModule.NAME to ReactModuleInfo(
        MyModule.NAME, MyModule::class.java.name,
        false, false, false, true /* isTurboModule */
      )
    )
  }
}
```

Register in `android/app/src/main/java/.../MainApplication.kt`:

```kotlin
override fun getPackages(): List<ReactPackage> =
  PackageList(this).packages.apply {
    add(MyModulePackage())
  }
```

`android/build.gradle` (module):

```gradle
apply plugin: 'com.android.library'
apply plugin: 'kotlin-android'

android {
  namespace 'com.example.mymodule'
  compileSdk 34
  defaultConfig {
    minSdk 24
  }
  buildFeatures { buildConfig true }
}

dependencies {
  implementation 'com.facebook.react:react-android'
  implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3"
}
```

Codegen runs as part of the Gradle build when `react-native` Gradle plugin is applied (it is, in a standard RN app).

## Threading

| Pattern | Thread | Use when |
|---|---|---|
| `CoroutineScope(Dispatchers.IO).launch` | Background I/O pool | Default for network, file I/O, DB |
| `CoroutineScope(Dispatchers.Default).launch` | Background CPU pool | CPU-bound work (parsing, crypto) |
| `withContext(Dispatchers.Main)` | UI thread | Only when touching Android Views |
| Sync (return value) | JS thread | Only sub-millisecond work |

Read `~/.claude/skills/react-native-best-practices/references/native-threading-model.md` before tuning.

## Promises vs Sync

```kotlin
// Sync — blocks JS thread. Use only for fast, pure work.
override fun multiply(a: Double, b: Double): Double = a * b

// Async — Promise resolved from a coroutine. Default for anything non-trivial.
override fun fetchData(url: String, promise: Promise) {
  CoroutineScope(Dispatchers.IO).launch {
    try {
      promise.resolve(/* result */)
    } catch (e: Exception) {
      promise.reject("E_CODE", e.message, e)
    }
  }
}
```

## Events

```kotlin
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.modules.core.DeviceEventManagerModule

class MyModule(private val reactContext: ReactApplicationContext)
  : NativeMyModuleSpec(reactContext) {

  private fun emit(eventName: String, params: WritableMap) {
    reactContext
      .getJSModule(DeviceEventManagerModule.RCTDeviceEventEmitter::class.java)
      .emit(eventName, params)
  }
}
```

JS subscribes via `NativeEventEmitter` — same as iOS.

## Permissions

Adding a Turbo Module that needs a permission requires:

1. Declaring in `AndroidManifest.xml` (via the package's manifest or a config plugin — see [prebuild-config-plugins.md](prebuild-config-plugins.md))
2. Runtime request via the host app using `expo-permissions`-style flow

Don't declare permissions the module doesn't use — Play Console flags excessive permissions during review.

## 16 KB Page-Size Alignment

Native libraries (`.so`) must be aligned to 16 KB pages for newer Android devices. The RN build system handles app-level alignment automatically; if your module ships C++ via NDK, configure the linker:

```gradle
android {
  defaultConfig {
    externalNativeBuild {
      cmake {
        arguments "-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON"
      }
    }
  }
}
```

Read `~/.claude/skills/react-native-best-practices/references/native-android-16kb-alignment.md` for diagnostics.

## Common Pitfalls

- **Forgetting `isTurboModule = true`** in `ReactModuleInfo` — module loads as legacy, codegen spec mismatch at runtime.
- **`Dispatchers.Main` for I/O** — freezes UI. Always `IO` for network/file.
- **Manual JNI without need** — extreme maintenance cost, error-prone. Use Kotlin + coroutines unless C++ is truly required.
- **Adding the package then forgetting `MainApplication.kt`** — module not registered, JS throws "TurboModule not found."
- **`minSdk` higher than the app's** — install fails on older devices.
- **PII in `promise.reject(message)`** — leaks to Sentry. Strip first.
- **No `companion object` for `NAME`** — string drift between Kotlin and JS spec.
