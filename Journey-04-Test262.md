# Chapter 4: Test262

*November 2025 - 93,000 ways to learn you're wrong*

## The Reality Check

So I had a JavaScript engine. It ran code. Tests passed. Life was good.

Then I discovered Test262.

Test262 is the official ECMAScript conformance test suite. Maintained by TC39, the committee that designs JavaScript. It has tests for... everything.

```
93,000+ test files
```

Ninety-three. Thousand. Tests.

Each one a tiny JavaScript program that either passes or fails. Each one a statement about what JavaScript *should* do.

## Integration

**November 11, 2025** - The commit that humbled me:

> "Add Test262 test suite project with basic infrastructure"

I generated test runner code from the Test262 repository:

```csharp
[TestClass]
public class Test262Language
{
    [TestMethod]
    public void BlockScope_Let_TemporalDeadZone() { ... }

    [TestMethod]
    public void Class_Constructor_ReturnOverride() { ... }

    // ... thousands more
}
```

Then I ran the tests.

## The First Run

I don't remember the exact number. What I remember is the feeling.

The Language Tests alone are 43,000 tests. My "working" JavaScript engine? It was wrong about *most* of JavaScript.

A lot of red. A lot of humility.

## Categories of Wrong

### Wrong Error Types

```javascript
// Test expects: TypeError
// My engine threw: ReferenceError
for (const x of undefined) { }
```

Close! But the spec says TypeError. The test says TypeError. I was wrong.

### Wrong Coercion

```javascript
Object.prototype.toString.call(null)
// Expected: "[object Null]"
// My engine: "[object Object]"
```

There's a special case for `null`. I missed it.

### Wrong Enumeration Order

```javascript
const obj = { b: 1, a: 2 };
for (const key in obj) console.log(key);
// Expected: "b", "a" (insertion order)
// My engine: "a", "b" (alphabetical, oops)
```

Property enumeration order is specified. I was sorting. Don't sort.

### Wrong Everything

```javascript
// This is valid JavaScript
(function f(f) { return f; })(42)  // Should return 42

// The parameter 'f' shadows the function name 'f'
// My engine: returned the function
```

The spec has *opinions* about shadowing.

## The Fix Parade

Each failure spawned a fix. Some examples:

| Date | Commit | Tests Fixed |
|------|--------|-------------|
| Nov 21 | "fix 262" | Variable statements |
| Dec 9 | "Fix variable statement and object type failures" | 15+ |
| Dec 9 | "Fix for-in enumeration per spec" | Enumeration order |
| Dec 31 | "Fix ArrayIteratorPrototype spec compliance" | Iterator protocol |
| Dec 31 | "Fix Array.prototype[@@unscopables]" | Missing symbol property |

## Reading The Spec

Test262 forced me to actually read the ECMAScript specification. It's... detailed.

```
13.15.5 Runtime Semantics: ForIn/OfHeadEvaluation

1. Let oldEnv be the running execution context's LexicalEnvironment.
2. If uninitializedBoundNames is not an empty List, then
   a. Assert: uninitializedBoundNames has no duplicate entries.
   b. Let newEnv be NewDeclarativeEnvironment(oldEnv).
   c. For each String name of uninitializedBoundNames, do
      i. Perform ! newEnv.CreateMutableBinding(name, false).
   d. Set the running execution context's LexicalEnvironment to newEnv.
3. Let exprRef be ? Evaluation of expr.
...
```

Every detail matters. Every step has meaning. The spec is the truth, and my intuition was often lying.

## The Edge Cases

Test262 finds corners you didn't know existed:

```javascript
// Labels in weird places
switch (x) {
    label: default: break label;
}

// Computed property that throws
var obj = {
    [(() => { throw "error"; })()]: 1
};

// This is legal syntax
`template
with
newlines`
```

For each "why would anyone write this?" there's a Test262 test asserting the correct behavior.

## Progress Over Time

Every fix moved the needle. Some fixes were worth one test. Some were worth hundreds.

The commit messages tell the story: "fix 262", "Fix variable statement", "Fix for-in enumeration per spec", "Fix ArrayIteratorPrototype spec compliance"...

Each one a small victory. Each one earned through spec reading and careful implementation.

## What I Learned

1. **Intuition lies** - What "should" happen often isn't what the spec says
2. **Edge cases matter** - The spec covers every corner
3. **Error types matter** - TypeError vs ReferenceError vs SyntaxError
4. **Enumeration order matters** - Yes, it's specified
5. **The spec is the source of truth** - When in doubt, read the spec

## The Infrastructure Problem

Here's what nobody tells you about 93,000 tests: some of them are broken. Not wrong - *broken*.

- Tests that hang forever (infinite loops in unimplemented features)
- Tests that recurse into StackOverflow
- Tests that allocate until OOM kills your process
- Tests that just... never return

Run `dotnet test` on 93,000 tests? The process dies. Which test killed it? Good luck finding out.

Standard test runners assume tests behave. These don't.

## Building the TestRunner

So I built one: [Asynkron.TestRunner](https://github.com/asynkron/Asynkron.TestRunner)

The design:
1. **Isolated workers** - Each test batch runs in a separate process
2. **Completion tracking** - Know exactly which tests finished
3. **Suspect detection** - When a worker dies, flag which tests were running
4. **Isolation reruns** - Run suspects one-by-one until you find the killer

```
Batch 1: 500 tests → 498 completed, 2 suspects
Running suspects in isolation...
  async-generator-finally.js    → TIMEOUT (30s)
  recursive-proxy-trap.js       → STACKOVERFLOW
```

Now when a test kills my process, I know *which* test. That's the difference between "the tests are broken" and "test #47,823 has an infinite loop."

This is what agentic development looks like: you hit a wall, you build a tool, you keep moving.

## The North Star

Test262 became my north star. Not "does it feel right?" but "does Test262 pass?"

If the test passes, the feature is correct. If the test fails, I'm wrong. No debate, no intuition, just compliance.

It's humbling. It's also incredibly valuable.

---

*Previous: [Chapter 3: Generators](Journey-03-Generators)*
*Next: [Chapter 5: TypedAST](Journey-05-TypedAST) - Time to grow up and use types*
