# Chapter 2: CPS for Async

*November 2025 - Teaching JavaScript to wait*

## The Challenge

JavaScript's `async/await` is syntactic sugar over Promises. But in a tree-walking interpreter, how do you pause execution mid-function and resume later?

The answer: **Continuation-Passing Style (CPS) transformation**.

## The Commits

**Commit:** `5c7eb02517`
**Message:** "Add CPS transformer infrastructure with symbols and tests"

**Commit:** `797aa68c`
**Message:** "Add async/await parsing and CPS transformation"

## What is CPS?

In CPS, instead of returning values, functions pass results to a continuation (callback):

```javascript
// Direct style
function add(a, b) {
    return a + b;
}
const result = add(1, 2);

// CPS style
function addCPS(a, b, cont) {
    cont(a + b);
}
addCPS(1, 2, (result) => { /* use result */ });
```

## The Transformation

An async function like:

```javascript
async function fetchData() {
    const a = await fetch('/api/a');
    const b = await fetch('/api/b');
    return a + b;
}
```

Gets transformed into something like:

```javascript
function fetchData() {
    return new Promise((resolve, reject) => {
        fetch('/api/a').then((a) => {
            fetch('/api/b').then((b) => {
                resolve(a + b);
            }).catch(reject);
        }).catch(reject);
    });
}
```

The CPS transformer rewrote the AST at the S-expression level, threading continuations through await points.

## Infrastructure Components

### CPS Symbols

New symbols for the transformed code:

```csharp
public static class CpsSymbols
{
    public static readonly Symbol Await = Symbol.Get("await");
    public static readonly Symbol AsyncFunction = Symbol.Get("async-function");
    public static readonly Symbol Continuation = Symbol.Get("continuation");
}
```

### The Transformer

The CPS transformer walked the S-expression AST and rewrote async functions:

1. Identify `await` expressions
2. Split the function body at each await point
3. Wrap each segment in a continuation
4. Chain them via Promise `.then()`

## Supporting Infrastructure

### PR #8: Event Queue

**Commit:** `cb6c04fe`
**Message:** "Implement event queue system using Channel<T> for promise support"

Promises need an event loop. The engine used .NET's `Channel<T>` for microtask scheduling:

```csharp
public class EventQueue
{
    private readonly Channel<Action> _channel = Channel.CreateUnbounded<Action>();

    public void Enqueue(Action task) => _channel.Writer.TryWrite(task);

    public async Task DrainAsync()
    {
        while (_channel.Reader.TryRead(out var task))
        {
            task();
        }
    }
}
```

### PR #9-10: setTimeout/setInterval

**Commit:** `3f601699`
**Message:** "Add setTimeout, setInterval, Promise support"

Timer functions required integrating with the event queue:

```javascript
// Now supported:
setTimeout(() => console.log('delayed'), 1000);
setInterval(() => console.log('repeated'), 500);
```

## The First Async Tests

```javascript
// Test: async function returns promise
async function test() {
    return 42;
}
const p = test();
assert(p instanceof Promise);

// Test: await unwraps promise
async function test2() {
    const x = await Promise.resolve(1);
    const y = await Promise.resolve(2);
    return x + y;
}
test2().then(r => assert(r === 3));
```

## Limitations of CPS

The CPS approach worked but had downsides:

1. **AST Explosion**: Transformed code was larger and deeper
2. **Stack Depth**: Deep continuations could overflow
3. **Debugging**: Transformed code was hard to trace back

These limitations would eventually drive the move to IR-based execution.

## Timeline

| Date | Milestone |
|------|-----------|
| Nov 2025 | CPS transformer infrastructure |
| Nov 2025 | Async/await parsing |
| Nov 2025 | Event queue with Channel<T> |
| Nov 2025 | setTimeout/setInterval |
| PR #11-15 | Async/await tests and fixes |

## What Worked

- Full async/await support
- Promise integration with .NET Task system
- Proper microtask scheduling

## What Would Change

The CPS transformer would eventually be replaced by:
1. TypedAST evaluation with explicit continuation state
2. IR-based execution with suspend/resume semantics

But CPS proved the concept and shipped a working async implementation.

---

*Previous: [Chapter 1: Genesis](Journey-01-Genesis)*
*Next: [Chapter 3: Generators](Journey-03-Generators) - State machines and yield*
