# GRADLE-ANALYSIS — Build Script Static Verification

## Module Dependency Graph

1. Read all `build.gradle(.kts)` files
2. Extract `implementation`, `api`, `compileOnly`, `kapt`, `annotationProcessor` dependencies
3. Build module graph: `:app` depends on `:feature:login` → `:core:network`
4. Check for circular dependencies (A → B → C → A) — 🔴 CRITICAL build failure

## API Level Compatibility

### minSdk vs API Usage

```kotlin
// build.gradle
android.defaultConfig.minSdk = 21

// Code
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) { ... }
```

**Simulation Rule**: Code guarded by `SDK_INT >= X` is safe. Unguarded usage of API level > `minSdk` = 🟠 HIGH (crash on old devices).

**Common API level traps**:

| API | Introduced | Common minSdk Violation |
|-----|------------|------------------------|
| `NotificationChannel` | 26 (O) | Used without `SDK_INT >= 26` check |
| `BiometricPrompt` | 28 (P) | Used without version guard |
| `BluetoothLeScanner` | 21 (L) | Generally safe if minSdk >= 21 |
| `StorageManager.getUuidForPath()` | 26 (O) | Often missing guard |
| `WindowInsetsController` | 30 (R) | Must use compat library or guard |

### targetSdk vs Behavior Changes

If `targetSdk` >= 31:
- `BLUETOOTH` / `BLUETOOTH_ADMIN` no longer sufficient — need `BLUETOOTH_CONNECT` / `BLUETOOTH_SCAN`
- `PendingIntent` must specify `FLAG_IMMUTABLE` or `FLAG_MUTABLE`
- `exported` attribute required for all activities with intent-filter

**Simulation Rule**: Check `targetSdk` and flag missing `exported` attributes in Manifest (🔴 CRITICAL for API 31+).

## Dependency Conflict Detection

### Transitive Version Mismatch

```
:app depends on androidx.navigation:navigation-compose:2.7.0
:feature:home depends on androidx.navigation:navigation-compose:2.5.3
```

**Simulation Rule**: Flag version mismatches on the same library group. Gradle resolves to newest, but binary incompatible changes between 2.5.3 and 2.7.0 could cause `NoSuchMethodError` at runtime (🟡 MEDIUM).

### Missing Dependency Declaration

```kotlin
// In :feature:login
import com.example.core.network.ApiService

// But :feature:login/build.gradle does NOT declare :core:network
```

**Simulation Rule**: If module A imports classes from module B but A's `build.gradle` does not list B as dependency, flag as 🔴 CRITICAL (compile failure in isolated builds, though Gradle may transitively resolve).

## Plugin Compatibility Matrix

| AGP Version | Required Gradle Version | Required Kotlin Version |
|-------------|------------------------|------------------------|
| 8.0.x | 8.0+ | 1.8.0+ |
| 8.1.x | 8.1+ | 1.9.0+ |
| 8.2.x | 8.2+ | 1.9.0+ |
| 8.3.x | 8.4+ | 1.9.20+ |

**Simulation Rule**: Read `gradle/libs.versions.toml` or `build.gradle` plugin versions. Flag incompatible combinations (🟡 MEDIUM).

## ProGuard / R8 Rules Check

```proguard
-keep class com.example.model.** { *; }
```

**Simulation Rule**: If code uses reflection (`Class.forName()`, ` Gson.fromJson()`) on model classes, verify those classes are covered by `-keep` rules. Missing keep = `ClassNotFoundException` / empty JSON parsing at runtime (🟠 HIGH).
