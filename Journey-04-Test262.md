# Chapter 4: Test262 - The Reality Check

*November 11, 2025 - When theory meets the ECMAScript specification*

## The Moment of Truth

Building a JavaScript engine in isolation is one thing. Running it against the official ECMAScript conformance test suite is another.

**Commit:** `670b19266e`
**Date:** November 11, 2025
**Message:** "Add Test262 test suite project with basic infrastructure"
**Size:** 80,822 insertions

80,000 lines. That's the weight of ECMAScript compliance.

## What is Test262?

Test262 is the official conformance test suite for ECMAScript, maintained by TC39 (the committee that designs JavaScript). It contains tests for:

- Language syntax and semantics
- Built-in objects (Array, Object, String, etc.)
- Annexes B and C (web compatibility)
- Internationalization API (Intl)

Each test is a small JavaScript program that either runs successfully or throws an expected error.

## The Infrastructure

### Test Categories

```
tests/Asynkron.JsEngine.Tests.Test262/
├── annexB/          # Legacy web features
├── built-ins/       # Array, Object, String, Math, etc.
├── intl402/         # Internationalization
└── language/        # Core syntax and semantics
    ├── arguments-object/
    ├── block-scope/
    ├── class/
    ├── computed-property-names/
    ├── destructuring/
    ├── expressions/
    ├── function-code/
    ├── global-code/
    ├── identifiers/
    ├── keywords/
    ├── literals/
    ├── module-code/
    ├── statements/
    ├── white-space/
    └── ...
```

### Test Harness

Each test required a harness providing common utilities:

```javascript
// $262 object with test utilities
var $262 = {
    createRealm: function() { /* ... */ },
    evalScript: function(code) { /* ... */ },
    gc: function() { /* ... */ },
    global: globalThis,
    IsHTMLDDA: { /* exotic object */ },
    agent: { /* for shared memory tests */ }
};

// assert functions
function assert(condition, message) {
    if (!condition) throw new Test262Error(message);
}

assert.sameValue = function(actual, expected, message) {
    if (!Object.is(actual, expected)) {
        throw new Test262Error(message ||
            `Expected ${expected} but got ${actual}`);
    }
};

assert.throws = function(ErrorType, fn, message) {
    try {
        fn();
        throw new Test262Error(message || 'Expected exception');
    } catch (e) {
        if (!(e instanceof ErrorType)) {
            throw new Test262Error(message);
        }
    }
};
```

### Generated Test Runner

Tests were auto-generated from the Test262 repository:

```csharp
[TestClass]
public class Test262Language
{
    [TestMethod]
    public void BlockScope_Let_ShadowingDeclaration()
    {
        RunTest("language/block-scope/let-shadowing-declaration.js");
    }

    [TestMethod]
    public void Class_Constructor_ReturnValue()
    {
        RunTest("language/class/constructor-return-value.js");
    }

    // ... thousands more
}
```

## The Humbling Process

### Early Failures

The first Test262 run was sobering. Common failure categories:

1. **Strict Mode Nuances**
   ```javascript
   // Test expected: SyntaxError
   // Engine behavior: executed normally
   "use strict";
   with (obj) { } // 'with' forbidden in strict mode
   ```

2. **Edge Cases in Coercion**
   ```javascript
   // Test: Object.prototype.toString
   assert.sameValue(
       Object.prototype.toString.call(null),
       "[object Null]"
   );
   // Engine returned: "[object Object]"
   ```

3. **Iterator Protocol Compliance**
   ```javascript
   // Expected: TypeError when iterating non-iterable
   for (const x of undefined) { }
   // Engine: ReferenceError (wrong error type)
   ```

### The Fix Parade

Each Test262 failure spawned fixes. Some examples from the commit history:

**Commit:** `d20edcd2` (Nov 21, 2025)
**Message:** "fix 262"
- Fixed variable statement semantics

**Commit:** `cec42f56` (Dec 9, 2025)
**Message:** "Fix variable statement and object type Test262 failures"
- 15+ tests fixed in one PR

**Commit:** `fba89598` (Dec 9, 2025)
**Message:** "Fix for-in enumeration per ECMAScript spec"
- Enumeration order was non-compliant

**Commit:** `71f699b7` (Dec 31, 2025)
**Message:** "Fix ArrayIteratorPrototype spec compliance"
- Iterator `next()` method wasn't spec-compliant

**Commit:** `79f7b3a0` (Dec 31, 2025)
**Message:** "Fix Array.prototype[@@unscopables] spec match"
- Missing well-known symbol property

**Commit:** `d64c7a7d` (Dec 31, 2025)
**Message:** "Fix Array.prototype.splice/toSpliced argument handling"
- Argument coercion was wrong

## Spec-Reading Skills

Test262 forced deep dives into the ECMAScript specification:

```
# Section 13.15.5 - The for-in, for-of, and for-await-of Statements

Runtime Semantics: ForIn/OfHeadEvaluation

1. Let oldEnv be the running execution context's LexicalEnvironment.
2. If uninitializedBoundNames is not an empty List, then
   a. Assert: uninitializedBoundNames has no duplicate entries.
   b. Let newEnv be NewDeclarativeEnvironment(oldEnv).
   c. For each String name of uninitializedBoundNames, do
      i. Perform ! newEnv.CreateMutableBinding(name, false).
   d. Set the running execution context's LexicalEnvironment to newEnv.
3. Let exprRef be ? Evaluation of expr.
4. ...
```

Understanding the spec's pseudocode became essential for compliance.

## Test262 Categories and Their Challenges

### Language Semantics

- **Block Scoping**: `let`/`const` temporal dead zone
- **Destructuring**: Complex patterns with defaults
- **Classes**: Constructor return values, super binding
- **Modules**: Import/export semantics, circular dependencies

### Built-ins

- **Array Methods**: Argument coercion, callback handling
- **Object**: Property descriptors, prototype chains
- **String**: Unicode handling, normalization
- **RegExp**: Flag combinations, capture groups

### Edge Cases

```javascript
// Test262 finds the weirdest corners
(function f(f) {
    // 'f' parameter shadows function name
    return f;
})(42); // Should return 42, not the function

// Labeled statements in switch
switch (x) {
    label: default: break label;
}

// Computed property that throws
var obj = {
    [(() => { throw "error"; })()]: 1
};
```

## Progress Tracking

The team tracked Test262 progress over time:

| Date | Tests Passing | Notes |
|------|---------------|-------|
| Nov 11, 2025 | ~40% | Initial run |
| Nov 21, 2025 | ~55% | Variable statements fixed |
| Dec 9, 2025 | ~65% | Object type fixes |
| Dec 31, 2025 | ~75% | Iterator compliance |
| Jan 2026 | ~80%+ | Ongoing fixes |

## Lessons Learned

1. **Spec > Intuition**: What seems obvious often isn't spec-compliant
2. **Edge Cases Matter**: The spec covers every corner case
3. **Test-Driven Compliance**: Fix one test, run the suite, repeat
4. **Error Messages**: Wrong error type = test failure
5. **Order Matters**: Evaluation order is precisely specified

## The Ongoing Battle

Test262 isn't a finish line - it's a continuous process. New tests are added as ECMAScript evolves, and each new feature requires compliance work.

The suite became the engine's north star: **if Test262 passes, the feature is correct.**

---

*Previous: [Chapter 3: Generators](Journey-03-Generators)*
*Next: [Chapter 5: TypedAST](Journey-05-TypedAST) - Moving beyond S-expressions*
