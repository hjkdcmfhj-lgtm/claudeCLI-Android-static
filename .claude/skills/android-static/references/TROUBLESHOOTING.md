# TROUBLESHOOTING — Android Static Simulator

## Common False Positives & How to Handle

### 1. "Resource not found" for dynamically generated IDs

**Problem**: Code uses `resources.getIdentifier("icon_" + index, "drawable", packageName)` — static analysis cannot resolve dynamic names.

**Resolution**: Mark as `INFO` instead of `CRITICAL`. Note in report: "Dynamic resource lookup — manual verification required."

### 2. NullPointer on `ViewBinding` / `DataBinding` generated classes

**Problem**: `binding.btnSubmit` is flagged as potentially null, but ViewBinding guarantees non-null for views in layout.

**Resolution**: If `binding` is initialized via `ActivityMainBinding.inflate()` or `bind(view)`, mark all direct view references as `NON_NULL`. Only flag synthetic properties (`binding.root.findViewById(...)`) as `UNKNOWN`.

### 3. `findViewById` in `Fragment.onCreateView` before `inflater.inflate()`

**Problem**: Code calls `view.findViewById(R.id.xxx)` immediately after `inflate()` — static analysis might flag if not tracking the return value of `inflate()`.

**Resolution**: Track `inflate()` return value as `NON_NULL` View hierarchy. All `findViewById` on this view are valid if ID exists in the inflated layout XML.

### 4. Dagger/Hilt injected fields flagged as uninitialized

**Problem**: `@Inject lateinit var apiService: ApiService` is flagged as `UNINITIALIZED` because constructor injection is not visible in Activity code.

**Resolution**: If class has `@AndroidEntryPoint` or `@HiltAndroidApp`, mark all `@Inject` fields as `NON_NULL` after `onCreate` (Hilt injects before `super.onCreate()` returns). Flag only if `@Inject` is used in non-Hilt class.

### 5. Coroutine cancellation false positives

**Problem**: `viewModelScope.launch` flagged as potential leak because analysis doesn't see cancellation.

**Resolution**: `viewModelScope` is auto-cancelled when ViewModel is cleared — this is **safe by design**. Only flag manual `CoroutineScope` or `GlobalScope` as leaks.

## Ambiguous Patterns

### Reflection-based navigation
```kotlin
val className = intent.getStringExtra("target_class")
startActivity(Intent(this, Class.forName(className)))
```

**Analysis**: Cannot resolve `className` statically.
**Action**: Report as `MEDIUM` — "Dynamic class loading prevents static verification. Ensure target class is declared in Manifest and handles all entry points."

### Multi-module project resource references

**Problem**: `R.id.xxx` defined in feature module's `layout/xxx.xml`, but referenced from app module. Static analysis might not cross module boundaries.

**Action**: Build merged resource index across all `**/build/intermediates/merged_res/` or scan all `res/` directories in all modules. If still missing, report as `HIGH` with note: "Cross-module reference — verify module dependency graph."

## Edge Cases

| Scenario | Handling |
|----------|----------|
| Custom Views with `@JvmOverloads` constructor | Simulate all 3 constructors (context), (context, attrs), (context, attrs, defStyle) |
| `Fragment` in `ViewPager2` / `BottomNavigationView` | Check `FragmentManager` transaction — ensure tag/resId matches navigation setup |
| `WorkManager` enqueuing | Verify worker class extends `Worker`/`CoroutineWorker` and is in Manifest (if pre-12) |
| `ContentProvider` auto-init | Check `android:authorities` uniqueness across merged Manifest |
| `BroadcastReceiver` dynamic registration | Verify `context.registerReceiver()` has matching `context.unregisterReceiver()` in same lifecycle |
