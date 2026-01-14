# Standard Library Reference

Complete reference for all built-in JavaScript types and their implementation status.

## Implementation Summary

```mermaid
pie title Implementation Status
    "Fully Implemented" : 450
    "Partially Implemented" : 25
    "Not Implemented" : 20
```

| Category | Methods | Implemented | Status |
|----------|---------|-------------|--------|
| Object | 33 | 33 | 100% |
| Array | 42 | 42 | 100% |
| String | 50 | 50 | 100% |
| Number | 20 | 20 | 100% |
| Math | 44 | 44 | 100% |
| Date | 50 | 50 | 100% |
| Promise | 10 | 10 | 100% |
| Map/Set/WeakMap/WeakSet | 40 | 40 | 100% |
| RegExp | 33 | 33 | 100% |
| TypedArray/ArrayBuffer/DataView | 90 | 90 | 100% |
| SharedArrayBuffer | 8 | 8 | 100% |
| Atomics | 13 | 10 | 77% |
| Function | 8 | 8 | 100% |
| Boolean | 4 | 4 | 100% |
| Symbol | 23 | 23 | 100% |
| Reflect | 13 | 13 | 100% |
| Proxy | 13 | 9 | 69% |
| Error | 12 | 9 | 75% |
| JSON | 2 | 1.5 | 75% |
| Global Functions | 12 | 12 | 100% |
| Console | 18 | 5 | 28% |
| Intl | ~50 | ~40 | 80% |
| Iterator | 15 | 15 | 100% |
| AsyncIterator | 15 | 0 | 0% |
| Generator | 3 | 0 | 0% |
| AsyncGenerator | 3 | 3 | 100% |
| DisposableStack | 8 | 8 | 100% |
| AsyncDisposableStack | 8 | 8 | 100% |
| FinalizationRegistry | 3 | 0 | 0% |
| WeakRef | 2 | 1 | 50% |
| ShadowRealm | 3 | 0 | 0% |

---

## Type Reference Pages

### Core Types

| Type | Page | Status |
|------|------|--------|
| Object | [[StdLib-Object]] | 100% |
| Array | [[StdLib-Array]] | 100% |
| String | [[StdLib-String]] | 100% |
| Number / Math | [[StdLib-Number-Math]] | 100% |
| Boolean | [[StdLib-Function-Error-JSON]] | 100% |

### Date and Time

| Type | Page | Status |
|------|------|--------|
| Date | [[StdLib-Date]] | 100% |
| Temporal | [[Temporal-API]] | 100% |

### Async / Promise

| Type | Page | Status |
|------|------|--------|
| Promise | [[StdLib-Promise]] | 100% |

### Collections

| Type | Page | Status |
|------|------|--------|
| Map, Set | [[StdLib-Map-Set]] | 100% |
| WeakMap, WeakSet | [[StdLib-Map-Set]] | 100% |

### Pattern Matching

| Type | Page | Status |
|------|------|--------|
| RegExp | [[StdLib-RegExp]] | 100% |

### Binary Data

| Type | Page | Status |
|------|------|--------|
| TypedArray | [[StdLib-TypedArray]] | 100% |
| ArrayBuffer | [[StdLib-TypedArray]] | 100% |
| DataView | [[StdLib-TypedArray]] | 100% |
| BigInt | [[BigInt-Implementation]] | 100% |

### Functions and Errors

| Type | Page | Status |
|------|------|--------|
| Function | [[StdLib-Function-Error-JSON]] | 100% |
| Error types | [[StdLib-Function-Error-JSON]] | 75% |
| Symbol | [[StdLib-Function-Error-JSON]] | 100% |

### Metaprogramming

| Type | Page | Status |
|------|------|--------|
| Reflect | [[StdLib-Reflect-Proxy]] | 100% |
| Proxy | [[StdLib-Reflect-Proxy]] | 69% |

### Utilities

| Type | Page | Status |
|------|------|--------|
| JSON | [[StdLib-Function-Error-JSON]] | 75% |
| Global Functions | [[StdLib-Global-Console]] | 100% |
| Console | [[StdLib-Global-Console]] | 28% |

### Concurrency

| Type | Page | Status |
|------|------|--------|
| SharedArrayBuffer | [[StdLib-Atomics-SharedArrayBuffer]] | 100% |
| Atomics | [[StdLib-Atomics-SharedArrayBuffer]] | 77% |

### Internationalization

| Type | Page | Status |
|------|------|--------|
| Intl.Locale | [[StdLib-Intl]] | 100% |
| Intl.Collator | [[StdLib-Intl]] | 100% |
| Intl.DateTimeFormat | [[StdLib-Intl]] | 100% |
| Intl.NumberFormat | [[StdLib-Intl]] | 100% |
| Intl.RelativeTimeFormat | [[StdLib-Intl]] | Basic |
| Intl.DisplayNames | [[StdLib-Intl]] | 100% |
| Intl.PluralRules | [[StdLib-Intl]] | 0% |
| Intl.ListFormat | [[StdLib-Intl]] | 0% |
| Intl.Segmenter | [[StdLib-Intl]] | 0% |

### Generators and Iterators

| Type | Page | Status |
|------|------|--------|
| Generator | [[StdLib-Generators-Iterators]] | 0% (stubs) |
| GeneratorFunction | [[StdLib-Generators-Iterators]] | 0% |
| AsyncGenerator | [[StdLib-Generators-Iterators]] | 100% |
| AsyncGeneratorFunction | [[StdLib-Generators-Iterators]] | 0% |
| AsyncFunction | [[StdLib-Generators-Iterators]] | 100% |
| Iterator | [[StdLib-Generators-Iterators]] | 100% |
| AsyncIterator | [[StdLib-Generators-Iterators]] | 0% |

### Resource Management

| Type | Page | Status |
|------|------|--------|
| DisposableStack | [[StdLib-Disposable-WeakRef]] | 100% |
| AsyncDisposableStack | [[StdLib-Disposable-WeakRef]] | 100% |
| FinalizationRegistry | [[StdLib-Disposable-WeakRef]] | 0% |
| WeakRef | [[StdLib-Disposable-WeakRef]] | 50% |

### Platform APIs

| Type | Page | Status |
|------|------|--------|
| setTimeout/setInterval | [[StdLib-Browser-ShadowRealm]] | 100% |
| localStorage | [[StdLib-Browser-ShadowRealm]] | 100% |
| ShadowRealm | [[StdLib-Browser-ShadowRealm]] | 0% |

---

## Known Gaps

### Not Fully Implemented

| Feature | Status | Notes |
|---------|--------|-------|
| `Error.cause` | Not Implemented | ES2022 error cause property |
| `Error.stack` | Not Implemented | Stack trace (non-standard but expected) |
| `AggregateError.errors` | Not Implemented | Array of nested errors |
| `JSON.stringify` replacer | Not Implemented | Replacer function/array |
| `JSON.stringify` space | Not Implemented | Pretty printing |
| Proxy `apply` trap | Not Implemented | Function call interception |
| Proxy `construct` trap | Not Implemented | `new` interception |
| Proxy `isExtensible` trap | Not Implemented | Extensibility check |
| Proxy `preventExtensions` trap | Not Implemented | Extension prevention |
| Console timing | Not Implemented | time/timeEnd/timeLog |
| Console grouping | Not Implemented | group/groupEnd |
| Console utilities | Not Implemented | assert/count/dir/table |
| Atomics.wait blocking | Limited | Returns immediately, no true blocking |
| Atomics.notify | Limited | Always returns 0 (no waiter queue) |
| Generator.prototype methods | Stubs | next/return/throw throw NotImplementedException |
| GeneratorFunction constructor | Not Implemented | Cannot create generators from strings |
| AsyncIterator helpers | Not Implemented | map/filter/take/etc. for async |
| Intl.PluralRules | Not Implemented | Plural category selection |
| Intl.ListFormat | Not Implemented | List formatting |
| Intl.Segmenter | Not Implemented | Text segmentation |
| FinalizationRegistry | Not Implemented | GC cleanup callbacks |
| WeakRef | Simplified | Not true weak reference |
| ShadowRealm | Not Implemented | Isolated execution contexts |

---

## ES Version Coverage

### ES5 (2009)
100% - All methods implemented

### ES6/ES2015
100% - Includes:
- Promise
- Symbol
- Map, Set, WeakMap, WeakSet
- TypedArray
- Proxy, Reflect
- Generators
- Arrow functions
- Classes

### ES2016-ES2023
100% - Includes:
- Array.includes, flat, flatMap
- Object.entries, values, fromEntries
- String.padStart, padEnd, trimStart, trimEnd
- Promise.allSettled, any
- Array.at, findLast, findLastIndex
- Array change-by-copy methods (toSorted, toReversed, toSpliced, with)

### ES2024+
95% - Includes:
- Promise.withResolvers
- ArrayBuffer.prototype.transfer
- Float16 support
- Object.groupBy, Map.groupBy
- Set methods (union, intersection, etc.)
- String.isWellFormed, toWellFormed
- RegExp `/v` flag (unicodeSets)

---

## Architecture

See [[Standard-Library-Architecture]] for details on:
- Attribute-based prototype registration
- Constructor patterns
- Host function integration
- Species pattern support

See [[Source-Generator-Architecture]] for details on:
- How `stdlib-compat.json` defines expected ECMAScript methods
- How `PrototypeSourceGenerator` auto-generates `NotImplementedException` stubs
- How to verify what's truly implemented vs. auto-stubbed

### Verifying Implementation Status

Methods can be in one of three states:

| State | Meaning | How to Identify |
|-------|---------|-----------------|
| **Implemented** | Full working implementation | Has `[JsHostMethod]` attribute in C# source |
| **Stubbed** | Exists but throws `NotImplementedException` | Only in generated `.g.cs` files, not in source |
| **Missing** | Not in JSON, not expected by spec | Neither in source nor generated |

To check the generated stubs:
```bash
# Build and look for NotImplementedException in generated files
dotnet build
grep -r "NotImplementedException" obj/*/generated/
```
