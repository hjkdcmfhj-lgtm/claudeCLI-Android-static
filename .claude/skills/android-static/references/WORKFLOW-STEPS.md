# WORKFLOW-STEPS — Android Static Simulator v2

## Phase 1: Project Indexing (Parallel Tasks)

Use `Task` tool to delegate parallel indexing:

```
Task 1: Index Manifest & Components
- Read AndroidManifest.xml
- Extract: <activity>, <service>, <receiver>, <provider>, <uses-permission>, <permission>
- Build map: component_name → exported(boolean) → intent-filters[] → required_permissions[]

Task 2: Index Layout Resources
- Search all res/layout/*.xml, res/layout-*/*.xml
- Extract: android:id="@+id/xxx", android:visibility, android:clickable
- Build map: layout_file → [id_list]

Task 3: Index Value Resources
- Search all res/values/*.xml
- Extract: <string name="xxx">, <color name="xxx">, <dimen name="xxx">
- Build map: resource_type → name → value

Task 4: Index Source Files
- Grep all *.kt, *.java for class declarations
- Identify: Activity, Fragment, ViewModel, Service, BroadcastReceiver, Composable
- Build map: class_name → file_path → superclass
```

## Phase 2: Cross-Reference Validation

After indexing, validate references **without reading every file**:

```
For each R.id.xxx found in source code (via Grep):
  1. Lookup in layout_index → if not found in ANY layout
     → 🔴 CRITICAL: "R.id.xxx referenced but not defined in any layout"
  2. If found, check if the layout is actually used by the referencing Activity
     → Grep Activity file for setContentView(R.layout.yyy) or inflate(R.layout.yyy)
     → If R.id.xxx is in layout_aaa but Activity uses layout_bbb → 🟠 HIGH

For each R.string.xxx found in source code:
  1. Lookup in values_index → if not found
     → 🔴 CRITICAL (if used in user-facing UI) or 🟠 HIGH (if error message)

For each startActivity(Intent) found:
  1. Resolve target class name:
     - Explicit: Intent(this, TargetActivity::class.java) → direct
     - Implicit: Intent(action) → search Manifest for matching intent-filter
     - String: Intent("com.example.TARGET") → search Manifest
  2. Check manifest_index → if target not declared → 🔴 CRITICAL
  3. Check source_index → if target class file not found → 🔴 CRITICAL
  4. Check exported flag:
     - Internal navigation to exported="true" activity → 🟡 MEDIUM (security)
     - External intent to exported="false" activity → 🔴 CRITICAL (will crash)
```

## Phase 3: Symbolic Execution Engine

### Entry Point Simulation

```
Function simulateActivity(activityClass):
  1. Read activityClass file
  2. Identify lifecycle overrides: onCreate, onStart, onResume, onPause, onStop, onDestroy
  3. Initialize state_map: { savedInstanceState: NULL, intent: UNKNOWN, this: NON_NULL }
  4. If onCreate exists:
     - simulateMethod(onCreate, state_map)
  5. If onStart exists:
     - simulateMethod(onStart, state_map)
  6. If onResume exists:
     - simulateMethod(onResume, state_map)
  7. Return final state_map + findings[]
```

### Method Simulation Rules

```
Function simulateMethod(method, state_map):
  For each statement in method body (top to bottom):

    Case: val/var x = expression
      state_map[x] = evaluateExpression(expression, state_map)

    Case: x = expression
      state_map[x] = evaluateExpression(expression, state_map)

    Case: if (condition) { blockA } else { blockB }
      state_map_A = copy(state_map)
      state_map_B = copy(state_map)

      # Update states based on condition
      if condition is "x != null": state_map_A[x] = NON_NULL, state_map_B[x] = NULL
      if condition is "x == null": state_map_A[x] = NULL, state_map_B[x] = NON_NULL
      if condition is "x.isEmpty()": state_map_A[x] = EMPTY, state_map_B[x] = NON_EMPTY

      simulateBlock(blockA, state_map_A)
      simulateBlock(blockB, state_map_B)

      # Merge states
      state_map = mergeStates(state_map_A, state_map_B)

    Case: x?.let { block }
      Branch A: x is NULL → skip block, result = NULL
      Branch B: x is NON_NULL → state_map[it] = NON_NULL, simulateBlock(block), result = block_result
      state_map[whole_expression] = merge(NULL, block_result)

    Case: x!!.y
      if state_map[x] is UNKNOWN or NULL:
        findings.append(CRITICAL: "Force unwrap on potentially null value")
      state_map[whole_expression] = NON_NULL  # if survives

    Case: x ?: default
      if state_map[x] is NULL: result = evaluateExpression(default)
      if state_map[x] is NON_NULL: result = state_map[x]
      if state_map[x] is UNKNOWN: result = evaluateExpression(default)  # safest assumption

    Case: findViewById(R.id.xxx)
      if R.id.xxx not in layout_index: findings.append(CRITICAL)
      else: result = NON_NULL  # Android guarantees non-null if ID exists (runtime exception otherwise)

    Case: intent.getStringExtra("key")
      if caller_analysis shows "key" always provided: result = NON_NULL
      else if Activity exported: result = UNKNOWN  # external apps may omit
      else: result = UNKNOWN

    Case: startActivity(intent)
      target = resolveIntentTarget(intent)
      if target not in manifest_index: findings.append(CRITICAL)
      else if target not in source_index: findings.append(CRITICAL)
      else: validateNavigation(source_activity, target)

    Case: apiCall() that requires permission
      if required_permission not in manifest_permissions: findings.append(MEDIUM)

    Case: viewModelScope.launch { block }
      Check block for try/catch around suspend calls
      If repository/network call without catch: findings.append(HIGH)
      Check if parent ViewModel could be cleared before completion

    Case: registerReceiver(receiver, filter)
      Check corresponding unregisterReceiver in onPause/onStop/onDestroy
      If missing: findings.append(MEDIUM: "Receiver leak")
```

### Expression Evaluation

```
Function evaluateExpression(expr, state_map):
  if expr is literal "string" or number: return NON_NULL
  if expr is variable x: return state_map[x] or UNKNOWN
  if expr is x + y (string concat): 
    if x is NULL or y is NULL: return NON_NULL (Kotlin "null" string conversion)
    else: return NON_NULL
  if expr is x.method():
    if state_map[x] is NULL: return NULL (or CRITICAL if NPE)
    if state_map[x] is NON_NULL: return method_return_type_state(method)
    if state_map[x] is UNKNOWN: return UNKNOWN (or NULL if method is unsafe)
```

## Phase 4: Composable Simulation (if Compose detected)

```
Function simulateComposable(composableClass):
  1. Read @Composable function
  2. Track parameters as state_map entries
  3. For each parameter of nullable type:
     - Simulate branch with NULL → check early returns or placeholder UI
     - Simulate branch with NON_NULL → execute full body
  4. For remember { mutableStateOf() }:
     - Track initial value state
     - Track all mutation sites (onClick, LaunchedEffect completion)
  5. For LaunchedEffect(key):
     - Check key stability (primitive = stable, object = identity check)
     - If key is unstable (new object each recomposition): flag infinite loop risk (🟡 MEDIUM)
  6. For DisposableEffect:
     - Verify onDispose exists and releases all acquired resources
     - Cross-check with effect block: every register/listen/subscribe must have matching remove in onDispose
  7. For NavHost routes:
     - Index all route strings
     - Grep all navigate() calls → verify route exists in NavHost
     - Verify argument extraction handles null (backStackEntry.arguments?.getString())
```

## Phase 5: Report Assembly

Merge all findings, deduplicate by (location + issue_type), sort by severity.

For each finding, include:
- Exact file path and line number
- Surrounding code snippet (3 lines before/after)
- Symbolic state at point of failure
- Suggested fix with code example
- Link to relevant ADB script (if generate-adb enabled)
