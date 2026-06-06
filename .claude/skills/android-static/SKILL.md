---
name: android-static
description: Headless Android source code analyzer. Simulates Activity/Fragment/Compose lifecycles, traces nullability through Kotlin operators, validates resource references, checks Manifest permission-API consistency, and generates executable ADB test scripts. Runs entirely without Android Runtime, emulator, or device. Use when analyzing Android projects on headless servers, CI environments, or Claude Code CLI without Android SDK.
version: 1.0.0
user-invocable: true
---

# Android Static Simulator

## Purpose

Perform deep static symbolic execution on Android source code without any runtime. Detects logic errors, nullability violations, resource inconsistencies, navigation failures, and generates actionable reports + executable ADB scripts.

## Constraints (Never Violate)

- ❌ **Do NOT attempt to compile, build, or run any code** — no Gradle, no JDK, no Android SDK assumed
- ❌ **Do NOT execute shell commands that require Android tools** (`adb`, `aapt`, `apkanalyzer` unavailable)
- ❌ **Do NOT assume emulator or device connectivity**
- ✅ **Only read, grep, and reason about source files**
- ✅ **All verification is symbolic / logical — never empirical**

## Claude Tools to Use

| Tool | When to Use |
|------|-------------|
| `Read` | Read `AndroidManifest.xml`, `build.gradle(.kts)`, Activity/Fragment/ViewModel files, layout XML |
| `Grep` | Search for `class.*Activity`, `findViewById`, `startActivity`, `R.id.`, `R.string.`, permission strings |
| `Search` | Find all layout files, all Kotlin/Java source files, all navigation XML files |
| `Task` | Delegate parallel sub-analyses (e.g., "index all layouts" + "index all Manifest components" simultaneously) |

## Core Capabilities

### 1. Kotlin Null-Safety Symbolic Execution

Accurately track nullability through Kotlin's full operator set. See `references/KOTLIN-NULL-SAFETY.md` for complete truth tables.

Quick reference:

| Operator | Input State | Output State | Rule |
|----------|-------------|--------------|------|
| `?.` | `UNKNOWN` | `UNKNOWN` (short-circuit if NULL) | If receiver NULL, whole expression NULL |
| `?:` | `UNKNOWN` + fallback `NON_NULL` | `NON_NULL` | Elvis guarantees non-null output |
| `!!` | `UNKNOWN` | `NON_NULL` (but CRITICAL if actually NULL) | Force unwrap — flag if input could be NULL |
| `let { it }` | `UNKNOWN` | `NON_NULL` inside block | Smart cast to non-null inside lambda |
| `also/apply` | any | same state | Side-effect only, state unchanged |
| `run/with` | any | depends on lambda return | Track return expression state |
| `takeIf` | `NON_NULL` | `UNKNOWN` (could return null) | Output always nullable |
| `takeUnless` | `NON_NULL` | `UNKNOWN` | Output always nullable |

### 2. Activity Lifecycle Simulation

Simulate in exact order. At each stage, track all field and variable states.

```
onCreate(savedInstanceState: Bundle?)  ← state: NULL (first launch) or NON_NULL (recreated)
  → setContentView(R.layout.xxx)     ← verify layout exists
  → findViewById(R.id.xxx)           ← verify ID in layout, mark NON_NULL if found
  → ViewModel init                    ← by viewModels() = NON_NULL
  → observe LiveData/StateFlow        ← check lifecycleOwner validity
  → onStart()
    → register listeners?             ← check unregister in onStop/onDestroy
  → onResume()
    → start camera/location?          ← check permission in Manifest
  → [user triggers event]
  → onPause()
    → release resources?              ← verify symmetric with onResume
  → onStop()
    → cancel jobs?                    ← verify symmetric with onStart
  → onDestroy()
    → clear references?               ← check memory leak patterns
```

### 3. Jetpack Compose Analysis

Compose has no Activity lifecycle — analyze via **Recomposition Graph**:

1. **Composable Tree**: Parse `@Composable` functions, identify parameters and remembered states
2. **Side-Effect Tracking**: Analyze `LaunchedEffect`, `DisposableEffect`, `SideEffect` keys — verify cleanup symmetry
3. **State Hoisting**: Check if state is hoisted properly or trapped in child Composable
4. **Navigation**: `NavHost` + `composable("route")` — verify route strings match `NavController.navigate()` calls
5. **Resource Access**: `stringResource(R.string.xxx)`, `painterResource(R.drawable.xxx)` — verify resources exist

See `references/COMPOSE-ANALYSIS.md` for full rules.

### 4. Resource & Manifest Verification

**Cross-reference matrix** (build via Grep + Read):

```
Code references:          grep -r "R\.(id|string|drawable|color|dimen)\.\w+" src/
Layout IDs:               grep -r 'android:id="@+id/\w+' res/layout/
Manifest components:      Read AndroidManifest.xml → extract <activity>, <service>, <receiver>, <provider>
Manifest permissions:     Read AndroidManifest.xml → extract <uses-permission>
```

**Permission-API Matrix** (critical dangerous APIs):

| API | Required Permission |
|-----|--------------------|
| `Camera.open()` / `CameraManager.openCamera()` | `CAMERA` |
| `FusedLocationProviderClient.*Location*` | `ACCESS_FINE_LOCATION` or `ACCESS_COARSE_LOCATION` |
| `TelephonyManager.*` | `READ_PHONE_STATE` |
| `MediaRecorder.start()` | `RECORD_AUDIO` + `CAMERA` (for video) |
| `BluetoothAdapter.*` | `BLUETOOTH` / `BLUETOOTH_ADMIN` / `BLUETOOTH_CONNECT` (API 31+) |
| `WifiManager.startScan()` | `ACCESS_WIFI_STATE` + `CHANGE_WIFI_STATE` |
| `SmsManager.sendTextMessage()` | `SEND_SMS` |
| `ContactsContract.*` | `READ_CONTACTS` / `WRITE_CONTACTS` |
| `CalendarContract.*` | `READ_CALENDAR` / `WRITE_CALENDAR` |
| `Storage Access Framework` | `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` (API < 33) |

### 5. Multi-Module & Gradle Analysis

See `references/GRADLE-ANALYSIS.md` for:
- Dependency version conflict detection (transitive BOM violations)
- `minSdk` vs API usage level mismatch
- Missing `implementation` / `api` dependency declarations (class referenced but not imported in build.gradle)
- Plugin version compatibility (AGP vs Gradle vs Kotlin)

### 6. ADB Script Generation

After static analysis, generate executable test scripts for later device execution. See `references/ADB-SCRIPT-GENERATOR.md`.

## Output Modes

### Mode A: Markdown Report (Human Readable)
Default. Use `references/TEMPLATE-EXAMPLES.md` format.

### Mode B: JSON Report (Machine Parsable)
Use when user requests structured output or CI integration.

```json
{
  "project": "string",
  "analyzed_at": "ISO8601",
  "summary": { "critical": 0, "high": 0, "medium": 0, "low": 0, "info": 0 },
  "paths": [
    {
      "id": "path-1",
      "trigger": "LoginActivity.btn_login.click",
      "states": [{ "variable": "etUsername.text", "state": "EMPTY", "source": "user_input" }],
      "branches": [
        { "condition": "username.isEmpty()", "outcome": "toast_shown", "findings": [] },
        { "condition": "password.isEmpty()", "outcome": "toast_shown", "findings": ["finding-id"] }
      ],
      "navigation": { "from": "LoginActivity", "to": "MainActivity", "valid": true }
    }
  ],
  "findings": [
    {
      "id": "CRT-001",
      "severity": "critical",
      "category": "missing_resource",
      "location": "LoginActivity.kt:42",
      "code": "setContentView(R.layout.activity_login)",
      "issue": "Layout file res/layout/activity_login.xml does not exist",
      "impact": "App crashes immediately on launch",
      "fix": "Create layout file or correct reference"
    }
  ],
  "component_index": {
    "activities": [{ "name": "LoginActivity", "manifest": true, "layout": "activity_login.xml", "exported": false }],
    "fragments": [],
    "permissions_vs_apis": [{ "api": "Camera.open()", "permission": "CAMERA", "declared": true }]
  },
  "adb_scripts": ["adb shell am start -n com.example/.LoginActivity", "adb shell input text testuser"]
}
```

## Quick Commands

```
/simulate-activity <ActivityName> [--full-lifecycle] [--json]
/simulate-click <ActivityName>:<viewId> [--json]
/simulate-compose <ComposableName> [--json]
/check-resources [--json]
/check-manifest [--json]
/analyze-gradle [--json]
/full-project [--json] [--generate-adb]
/diff-analysis <commit-sha> [--json]
```

## Reference Documents

| File | Read When |
|------|-----------|
| `references/WORKFLOW-STEPS.md` | Performing deep path analysis, need exact simulation rules |
| `references/KOTLIN-NULL-SAFETY.md` | Analyzing Kotlin null-safety operators, smart casts, platform types |
| `references/COMPOSE-ANALYSIS.md` | Project uses Jetpack Compose |
| `references/GRADLE-ANALYSIS.md` | Multi-module project, dependency conflicts, or build issues |
| `references/TROUBLESHOOTING.md` | Ambiguous results, false positives, edge cases |
| `references/TEMPLATE-EXAMPLES.md` | Generating final report, need exact output format |
| `references/ADB-SCRIPT-GENERATOR.md` | Need to generate executable test scripts for device execution |
