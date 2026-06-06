# COMPOSE-ANALYSIS — Jetpack Compose Static Simulation

## Composable Function Analysis

Composable functions are **side-effect free by contract** (except explicit effect APIs). Analyze them as pure functions with implicit recomposition triggers.

### Parameter State Tracking

```kotlin
@Composable
fun UserCard(user: User?, onClick: () -> Unit) { ... }
```

| Parameter | Type | Initial State | Notes |
|-----------|------|---------------|-------|
| `user` | `User?` | `UNKNOWN` (caller could pass null) | |
| `onClick` | `() -> Unit` | `NON_NULL` (lambda required) | But could be no-op `{}` |

**Simulation Rule**: For each Composable, simulate with all nullable parameters as both `NULL` and `NON_NULL`.

### Remembered State

```kotlin
val count = remember { mutableIntStateOf(0) }
```

**Simulation Rule**: `remember` blocks execute once per composition (or when keys change). Track:
- Initial value state
- Key dependencies — if keys are `UNKNOWN`, state could reset unexpectedly

### Side-Effect APIs

| API | When It Runs | Cleanup Required? | Analysis Rule |
|-----|--------------|-------------------|-------------|
| `LaunchedEffect(key)` | When key changes, cancelled when Composable leaves composition | Auto | Check key stability (primitive vs object identity) |
| `DisposableEffect(key)` | Same as above | **Yes** — `onDispose` | Verify `onDispose` releases resources (listeners, subscriptions) |
| `SideEffect` | Every recomposition | No | Check if it reads external mutable state (race condition risk) |
| `rememberCoroutineScope()` | Once per composition | Cancelled on dispose | Check scope usage vs `LaunchedEffect` preference |
| `produceState` | Once per composition | Auto | Check initial value and producer block exceptions |

**Critical Check**: If `DisposableEffect` registers a listener/callback, verify the `onDispose` removes it. Missing cleanup = 🟡 MEDIUM leak.

### Navigation in Compose

```kotlin
NavHost(navController, startDestination = "home") {
    composable("home") { HomeScreen() }
    composable("detail/{itemId}") { backStackEntry ->
        val itemId = backStackEntry.arguments?.getString("itemId")
        DetailScreen(itemId)
    }
}
```

**Simulation Rules**:
1. **Route String Matching**: Every `navController.navigate("xxx")` must match a registered route exactly (or via deep link)
2. **Argument Extraction**: `backStackEntry.arguments?.getString("key")` always returns `UNKNOWN` (could be missing). Check for null handling before `!!` or direct usage
3. **Required Arguments**: If route defines `/{arg}`, verify callers provide it: `navigate("detail/123")` ✓ vs `navigate("detail")` ✗
4. **Type Safety**: `arguments?.getString()` vs `getInt()` — check type matches route definition

### Resource Access in Compose

```kotlin
Text(stringResource(R.string.app_name))
Image(painterResource(R.drawable.logo), contentDescription = stringResource(R.string.logo_desc))
```

**Simulation Rule**: Same as classic Android — verify `R.string.xxx` and `R.drawable.xxx` exist in `res/`. Compose does not change resource resolution.

### Modifier Chain Analysis

```kotlin
Box(
    modifier = Modifier
        .fillMaxSize()
        .padding(16.dp)
        .clickable { onClick() }
)
```

**Simulation Rule**: Modifier order matters for click handling. `clickable` before `padding` = clickable area excludes padding. Flag if semantic order seems wrong (🟢 LOW).

### State Hoisting Verification

**Pattern**: Child should not hold state that parent needs to control.

```kotlin
// BAD: state trapped in child
@Composable
fun Counter() {
    var count by remember { mutableIntStateOf(0) } // Parent cannot read/control
    Button(onClick = { count++ }) { Text(count.toString()) }
}

// GOOD: hoisted state
@Composable
fun Counter(count: Int, onIncrement: () -> Unit) {
    Button(onClick = onIncrement) { Text(count.toString()) }
}
```

**Simulation Rule**: If a Composable has both `remember` state and emits events that modify that same state externally, flag as potential hoisting violation (🔵 INFO).

### Preview Annotation Check

```kotlin
@Preview
@Composable
fun UserCardPreview() {
    UserCard(user = User("Test"), onClick = {})
}
```

**Simulation Rule**: Check that Preview Composables provide all required parameters. Missing required param = preview fails to render (🟢 LOW, but annoying for dev).
