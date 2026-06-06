# claudeCLI-Android-static

> **Headless Android Static Analyzer for Claude Code CLI**
>
> Simulate Android app execution purely from source code — no device, no emulator, no Android SDK required.

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/hjkdcmfhj-lgtm/claudeCLI-Android-static)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## What is this?

A **Claude Code custom skill** that enables deep static symbolic execution on Android projects. It runs entirely in a headless server environment (no Android Runtime, no emulator, no physical device) and detects:

- 🔴 **Critical crashes** — missing resources, null pointer paths, missing Manifest declarations
- 🟠 **High-risk logic** — unhandled exceptions, unsafe force-unwrapping, permission-API mismatches
- 🟡 **Medium issues** — resource leaks, lifecycle violations, missing permissions
- 🟢 **Low warnings** — code smells, best practice violations
- 🔵 **Info** — architecture suggestions

## Why?

As an Android developer working primarily on mobile (Termux + AndroidIDE), you often need to analyze code on a headless server where:
- ❌ No Android SDK installed
- ❌ No emulator available
- ❌ No physical device connected
- ✅ Only source code + Claude Code CLI

This skill bridges that gap by making Claude Code act as a **symbolic execution engine** for Android source code.

## Features

| Feature | Description |
|---------|-------------|
| **Activity Lifecycle Simulation** | Step through `onCreate` → `onStart` → `onResume` with full state tracking |
| **Kotlin Null-Safety Analysis** | Complete truth tables for `?.`, `?:`, `!!`, `let`, `run`, `apply`, `takeIf` |
| **Jetpack Compose Support** | Recomposition graph, side-effect tracking (`LaunchedEffect`, `DisposableEffect`), Navigation Compose validation |
| **Resource Cross-Reference** | Verify every `R.id.xxx`, `R.string.xxx` exists in `res/` |
| **Manifest-API Consistency** | Check dangerous API calls against declared permissions |
| **Gradle Build Analysis** | Dependency conflicts, minSdk/API mismatches, missing module declarations |
| **ADB Script Generation** | Auto-generate executable test scripts for later device validation |
| **JSON/Markdown Reports** | Machine-parsable or human-readable output |

## Installation

### Method 1: Project-level (recommended for team projects)

```bash
cd your-android-project/
mkdir -p .claude/skills/
git clone https://github.com/hjkdcmfhj-lgtm/claudeCLI-Android-static.git .claude/skills/android-static
```

### Method 2: User-level (global for all projects)

```bash
mkdir -p ~/.claude/skills/
git clone https://github.com/hjkdcmfhj-lgtm/claudeCLI-Android-static.git ~/.claude/skills/android-static
```

### Method 3: Manual download

Download the latest release and extract to `.claude/skills/android-static/`.

## Usage

Open Claude Code in your Android project directory and invoke:

```
/android-static
```

Or with arguments:

```
# Simulate a specific Activity
/simulate-activity LoginActivity

# Simulate a user click flow
/simulate-click LoginActivity:btn_login

# Simulate a Composable (Jetpack Compose)
/simulate-compose LoginScreen

# Check resource consistency
/check-resources

# Full project analysis with JSON output
/full-project --json

# Full analysis + generate ADB scripts
/full-project --generate-adb
```

## Output Example

### Markdown Report

```markdown
# Android Static Simulation Report
**Project**: com.example.app
**Scope**: Full Project

## Executive Summary
- 🔴 Critical: 1
- 🟠 High: 2
- 🟡 Medium: 1

## Simulated Path: Login → Main
[1] LoginActivity.onCreate(Bundle=null)
    ├─ setContentView(R.layout.activity_login) → ✅ layout exists
    ├─ binding.etUsername = NON_NULL
    └─ viewModel = by viewModels() → NON_NULL

[2] User clicks btnLogin
    ├─ Branch A: username.isEmpty() → toast shown ✅
    ├─ Branch B: password.isEmpty() → 🔴 R.string.error_password_empty NOT FOUND
    └─ Branch C: valid → startActivity(MainActivity) ✅

### 🔴 CRT-001: Missing String Resource
**Location**: LoginActivity.kt:67
**Issue**: R.string.error_password_empty referenced but not defined
**Fix**: Add <string name="error_password_empty">Password cannot be empty</string>
```

### JSON Report

```json
{
  "meta": { "version": "1.0.0", "mode": "symbolic_execution" },
  "summary": { "critical": 1, "high": 2, "medium": 1, "low": 0, "info": 0 },
  "findings": [
    {
      "id": "CRT-001",
      "severity": "critical",
      "location": "LoginActivity.kt:67",
      "issue": "Missing string resource",
      "fix": "Add string resource to res/values/strings.xml"
    }
  ]
}
```

## Project Structure

```
.claude/skills/android-static/
├── SKILL.md                          # Main skill definition
└── references/
    ├── WORKFLOW-STEPS.md             # Symbolic execution engine rules
    ├── KOTLIN-NULL-SAFETY.md         # Null-safety operator truth tables
    ├── COMPOSE-ANALYSIS.md           # Jetpack Compose simulation
    ├── GRADLE-ANALYSIS.md            # Build script verification
    ├── ADB-SCRIPT-GENERATOR.md       # Device test script generation
    ├── TROUBLESHOOTING.md            # False positives & edge cases
    └── TEMPLATE-EXAMPLES.md          # Report templates & examples
```

## Requirements

- [Claude Code CLI](https://claude.ai/code) installed
- Android source code (Kotlin/Java + XML)
- **No Android SDK, emulator, or device required**

## Limitations

- Cannot verify pixel-level UI rendering
- Cannot measure performance (FPS, memory, startup time)
- Cannot analyze native/JNI code
- Cannot predict external API responses (network, database)
- Complex async timing issues may produce false positives

See `references/TROUBLESHOOTING.md` for detailed handling of ambiguous patterns.

## Contributing

Contributions welcome! This is especially useful for:
- Adding new Android API permission mappings
- Improving Compose-specific analysis rules
- Adding support for other build systems (Bazel, Buck)
- Translating to other languages

## License

MIT License — see [LICENSE](LICENSE) for details.

## Author

[@hjkdcmfhj-lgtm](https://github.com/hjkdcmfhj-lgtm) — Android indie developer, building tools for mobile-first development workflows.
