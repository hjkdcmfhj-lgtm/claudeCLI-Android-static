# KOTLIN-NULL-SAFETY — Symbolic Execution Truth Tables

## Variable State Definitions

| State | Symbol | Meaning |
|-------|--------|---------|
| `NULL` | ∅ | Definitely null. Any method call crashes. |
| `NON_NULL` | !∅ | Definitely non-null. Safe for all operations. |
| `UNKNOWN` | ? | Could be null or non-null. Must check before unsafe operations. |
| `UNINITIALIZED` | ⊥ | `lateinit` or local var not assigned yet. |
| `EMPTY` | "[]" | String/collection has length 0. |
| `NON_EMPTY` | "[x]" | String/collection has length >= 1. |

## Operator Truth Tables

### Safe Call `?.`

| Receiver | Expression | Result State | Notes |
|----------|-----------|--------------|-------|
| `NULL` | `null?.foo()` | `NULL` | Short-circuit, whole expression null |
| `NON_NULL` | `obj?.foo()` | `NON_NULL` | Delegates to `foo()` return type |
| `UNKNOWN` | `x?.foo()` | `UNKNOWN` | If x null → null; if x non-null → depends on foo() |

**Simulation Rule**: When encountering `?.`, create two branches:
- Branch A: receiver is `NULL` → expression result is `NULL`
- Branch B: receiver is `NON_NULL` → evaluate right side normally

### Elvis `?:`

| Left | Right | Result | Notes |
|------|-------|--------|-------|
| `NULL` | `NON_NULL` | `NON_NULL` | Returns right side |
| `NON_NULL` | any | `NON_NULL` | Returns left side, right never evaluated |
| `UNKNOWN` | `NON_NULL` | `NON_NULL` | **Guaranteed non-null** — mark as safe |
| `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | Still ambiguous |

**Simulation Rule**: If right side is concrete non-null value (e.g., `?: "default"`), output is `NON_NULL`.

### Not-Null Assertion `!!`

| Input | Output | Severity |
|-------|--------|----------|
| `NON_NULL` | `NON_NULL` | ✅ Safe |
| `UNKNOWN` | `NON_NULL` | 🟠 HIGH — crash if actually null |
| `NULL` | Crash | 🔴 CRITICAL — guaranteed crash |

**Simulation Rule**: Flag `!!` on `UNKNOWN` or `NULL` immediately. Only allow on `NON_NULL`.

### `let` Block

```kotlin
x?.let { it.foo() }
```

| x State | it inside let | Result | Notes |
|---------|---------------|--------|-------|
| `NULL` | (not executed) | `NULL` | Whole expression null |
| `NON_NULL` | `NON_NULL` | `NON_NULL` | Smart cast inside block |
| `UNKNOWN` | `NON_NULL` | `UNKNOWN` | it is smart-cast, but x? makes overall nullable |

### `run` / `with` / `apply` / `also`

| Operator | Receiver State | Inside Block | Return State | Notes |
|----------|---------------|--------------|--------------|-------|
| `run` | any | `this` = receiver state | Last expression state | New scope |
| `with` | any | `this` = receiver state | Last expression state | Not extension |
| `apply` | any | `this` = receiver state | **Same as receiver** | Returns receiver |
| `also` | any | `it` = receiver state | **Same as receiver** | Returns receiver |

**Simulation Rule**: `apply`/`also` never change the receiver's nullability state. `run`/`with` return whatever the last expression evaluates to.

### `takeIf` / `takeUnless`

| Input | Predicate | Output | Notes |
|-------|-----------|--------|-------|
| `NON_NULL` | true | `NON_NULL` | Still nullable type (Kotlin compiler) |
| `NON_NULL` | false | `NULL` | Returns null |
| `UNKNOWN` | any | `UNKNOWN` | Could be null or original |

**Simulation Rule**: Output type is always nullable (`T?`) even if input was non-null. Mark as `UNKNOWN` unless predicate is compile-time constant.

### Smart Casts

```kotlin
if (x != null) {
    // x is NON_NULL here (compiler smart cast)
}
```

**Simulation Rule**: Respect Kotlin compiler smart casts. After `!= null` check, mark as `NON_NULL` in that branch. After `== null`, mark as `NULL`.

**Exception**: Smart cast invalidated if variable is captured in closure and modified externally. Mark as `UNKNOWN` after closure definition.

### Platform Types (Java Interop)

```kotlin
val x: String = javaObj.getName() // Platform type String!
```

**Simulation Rule**: Java methods without `@Nullable`/`@NonNull` annotations return `UNKNOWN`. With `@Nullable` → `NULL` possible. With `@NonNull` → `NON_NULL`.

### `lateinit var`

| Access Point | State | Rule |
|--------------|-------|------|
| Before any assignment | `UNINITIALIZED` | Access = `UninitializedPropertyAccessException` |
| After `::lateinit.isInitialized` check | `NON_NULL` | Only valid in same scope |
| In `onCreate` after assignment | `NON_NULL` | Track assignment path |
| In Hilt `@Inject` field after `onCreate` | `NON_NULL` | Hilt injects before super.onCreate returns |
| In constructor | `UNINITIALIZED` | `lateinit` cannot be set in constructor |

## State Merge Rules (After Branching)

```kotlin
if (condition) {
    x = someNullable() // x = UNKNOWN
} else {
    x = "fixed"        // x = NON_NULL
}
// After merge: x = UNKNOWN (least upper bound)
```

| Branch A | Branch B | Merged State |
|----------|----------|--------------|
| `NULL` | `NULL` | `NULL` |
| `NON_NULL` | `NON_NULL` | `NON_NULL` |
| `NON_NULL` | `NULL` | `UNKNOWN` |
| `EMPTY` | `NON_EMPTY` | `NON_NULL` (but content unknown) |
| `UNINITIALIZED` | any | `UNKNOWN` (could be initialized or not) |

## Collection & String Specific States

| Operation | Input | Output | Notes |
|-----------|-------|--------|-------|
| `isEmpty()` | `EMPTY` | `true` (Boolean NON_NULL) | |
| `isEmpty()` | `NON_EMPTY` | `false` | |
| `isEmpty()` | `UNKNOWN` | `UNKNOWN` | |
| `first()` / `single()` | `EMPTY` | Crash | 🔴 CRITICAL — NoSuchElementException |
| `firstOrNull()` | `EMPTY` | `NULL` | |
| `get(index)` | list size known | depends | Check index < size |
| `get(index)` | list size unknown | `UNKNOWN` | 🟠 HIGH if no bounds check |
