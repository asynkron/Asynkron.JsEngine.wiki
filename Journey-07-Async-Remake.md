# Chapter 7: Async Remake - The Complete Overhaul

*December 12-13, 2025 - When "good enough" wasn't good enough*

## The Problem

The original CPS-based async implementation worked, but it had accumulated technical debt:

- Complex continuation threading
- Hard-to-debug transformed code
- Performance overhead from transformation
- Edge cases with nested async operations
- Integration issues with the evolving IR system

It was time for a complete rewrite.

## The Big PR

**Commit:** `4bcec092`
**Date:** December 12, 2025
**Message:** "async remake"

**PR #225:** `222fb447`
**Date:** December 13, 2025
**Size:** 8,664+ insertions

This wasn't a patch. It was a ground-up redesign of async execution.

## New Architecture

### AwaitScheduler

The new `AwaitScheduler` coordinated all async operations:

```csharp
public class AwaitScheduler
{
    private readonly Channel<AsyncTask> _taskQueue;
    private readonly CancellationTokenSource _cts;

    public void EnqueueMicrotask(Action task)
    {
        _taskQueue.Writer.TryWrite(new AsyncTask(task, Priority.Microtask));
    }

    public void EnqueueMacrotask(Action task)
    {
        _taskQueue.Writer.TryWrite(new AsyncTask(task, Priority.Macrotask));
    }

    public async Task RunEventLoopAsync()
    {
        while (!_cts.IsCancellationRequested)
        {
            // Process all microtasks first (Promise continuations)
            while (TryDequeueMicrotask(out var microtask))
            {
                microtask.Execute();
            }

            // Then one macrotask (setTimeout, setInterval)
            if (TryDequeueMacrotask(out var macrotask))
            {
                macrotask.Execute();
            }
            else
            {
                // Wait for more work
                await WaitForWorkAsync();
            }
        }
    }
}
```

### JsValueCache

A new caching layer for frequently-used values:

```csharp
public class JsValueCache
{
    // Small integer cache (-128 to 127)
    private static readonly JsValue[] _smallInts;

    // Common strings
    private static readonly Dictionary<string, JsValue> _stringCache;

    // Boolean constants
    public static readonly JsValue True = JsValue.FromBoolean(true);
    public static readonly JsValue False = JsValue.FromBoolean(false);
    public static readonly JsValue Undefined = JsValue.Undefined;
    public static readonly JsValue Null = JsValue.Null;

    public static JsValue FromInt32(int value)
    {
        if (value >= -128 && value < 128)
            return _smallInts[value + 128];
        return JsValue.FromNumber(value);
    }
}
```

### BaseRealmSnapshot

For fast realm initialization, a snapshot-based approach:

```csharp
public class BaseRealmSnapshot
{
    // Pre-built intrinsics
    private readonly JsObject _objectPrototype;
    private readonly JsObject _functionPrototype;
    private readonly JsObject _arrayPrototype;
    // ... all standard prototypes

    // Pre-wired constructors
    private readonly JsFunction _objectConstructor;
    private readonly JsFunction _arrayConstructor;
    private readonly JsFunction _functionConstructor;
    // ...

    public Realm CreateRealm()
    {
        // Clone from snapshot instead of building from scratch
        return new Realm(
            ClonePrototype(_objectPrototype),
            ClonePrototype(_functionPrototype),
            ClonePrototype(_arrayPrototype),
            // ...
        );
    }
}
```

## Async Generator Support

Full async generator implementation:

```csharp
// AsyncGenerator.prototype methods
[JsPrototype("AsyncGenerator")]
public partial class AsyncGeneratorPrototype
{
    [JsMethod("next")]
    public static JsValue Next(JsValue thisArg, JsValue[] args)
    {
        var generator = thisArg.GetInternalSlot<AsyncGeneratorState>();
        var value = args.Length > 0 ? args[0] : JsValue.Undefined;

        return generator.EnqueueRequest(
            AsyncGeneratorRequestKind.Next,
            value
        );
    }

    [JsMethod("return")]
    public static JsValue Return(JsValue thisArg, JsValue[] args)
    {
        var generator = thisArg.GetInternalSlot<AsyncGeneratorState>();
        var value = args.Length > 0 ? args[0] : JsValue.Undefined;

        return generator.EnqueueRequest(
            AsyncGeneratorRequestKind.Return,
            value
        );
    }

    [JsMethod("throw")]
    public static JsValue Throw(JsValue thisArg, JsValue[] args)
    {
        var generator = thisArg.GetInternalSlot<AsyncGeneratorState>();
        var exception = args.Length > 0 ? args[0] : JsValue.Undefined;

        return generator.EnqueueRequest(
            AsyncGeneratorRequestKind.Throw,
            exception
        );
    }
}
```

### Async Generator State Machine

```csharp
public class AsyncGeneratorState
{
    private enum State
    {
        SuspendedStart,
        SuspendedYield,
        Executing,
        AwaitingReturn,
        Completed
    }

    private State _state = State.SuspendedStart;
    private readonly Queue<AsyncGeneratorRequest> _requestQueue = new();

    public JsValue EnqueueRequest(AsyncGeneratorRequestKind kind, JsValue value)
    {
        var promise = new JsPromise();
        _requestQueue.Enqueue(new AsyncGeneratorRequest(kind, value, promise));

        if (_state != State.Executing)
        {
            ProcessQueue();
        }

        return JsValue.FromObject(promise);
    }

    private async void ProcessQueue()
    {
        while (_requestQueue.TryDequeue(out var request))
        {
            _state = State.Executing;

            try
            {
                var result = await ExecuteRequest(request);
                request.Promise.Resolve(result);
            }
            catch (Exception ex)
            {
                request.Promise.Reject(JsValue.FromError(ex));
            }
        }
    }
}
```

## DisposableStack Support

Modern resource management with `using`:

```csharp
[JsPrototype("DisposableStack")]
public partial class DisposableStackPrototype
{
    [JsMethod("use")]
    public static JsValue Use(JsValue thisArg, JsValue[] args)
    {
        var stack = thisArg.GetInternalSlot<DisposableStack>();
        var resource = args.Length > 0 ? args[0] : JsValue.Undefined;

        if (!resource.IsNullOrUndefined)
        {
            var dispose = resource.GetProperty(Symbol.Dispose);
            if (dispose.IsFunction)
            {
                stack.Push(resource, dispose.AsFunction());
            }
        }

        return resource;
    }

    [JsMethod("dispose")]
    public static JsValue Dispose(JsValue thisArg, JsValue[] args)
    {
        var stack = thisArg.GetInternalSlot<DisposableStack>();
        stack.Dispose();
        return JsValue.Undefined;
    }
}

[JsPrototype("AsyncDisposableStack")]
public partial class AsyncDisposableStackPrototype
{
    [JsMethod("disposeAsync")]
    public static JsValue DisposeAsync(JsValue thisArg, JsValue[] args)
    {
        var stack = thisArg.GetInternalSlot<AsyncDisposableStack>();
        var promise = new JsPromise();

        // Dispose resources in reverse order, awaiting each
        _ = DisposeAllAsync(stack, promise);

        return JsValue.FromObject(promise);
    }
}
```

## The JsEngine Restructure

The main engine class was reorganized:

```csharp
public class JsEngine
{
    private readonly AwaitScheduler _scheduler;
    private readonly Realm _realm;
    private readonly JsValueCache _valueCache;

    public JsEngine(JsEngineOptions? options = null)
    {
        options ??= JsEngineOptions.Default;

        _valueCache = JsValueCache.Shared;
        _realm = BaseRealmSnapshot.Default.CreateRealm();
        _scheduler = new AwaitScheduler(options.MaxConcurrency);

        InitializeBuiltIns();
    }

    public JsValue Execute(string code)
    {
        var program = Parse(code);
        return Evaluate(program);
    }

    public async Task<JsValue> ExecuteAsync(string code)
    {
        var program = Parse(code);
        var result = Evaluate(program);

        // Run event loop until all async work completes
        await _scheduler.RunUntilIdleAsync();

        return result;
    }

    public async Task<JsValue> ExecuteModuleAsync(string modulePath)
    {
        var module = await LoadModuleAsync(modulePath);
        await EvaluateModuleAsync(module);
        await _scheduler.RunUntilIdleAsync();
        return module.Namespace;
    }
}
```

## Benchmarks

The remake included Jint comparison benchmarks:

```csharp
[Benchmark]
public async Task AsyncAwaitChain_JsEngine()
{
    await _jsEngine.ExecuteAsync(@"
        async function delay(ms) {
            return new Promise(r => setTimeout(r, ms));
        }

        async function chain() {
            await delay(1);
            await delay(1);
            await delay(1);
            return 'done';
        }

        chain();
    ");
}

[Benchmark]
public async Task AsyncAwaitChain_Jint()
{
    await _jintEngine.ExecuteAsync(@"
        // Same code...
    ");
}
```

## Test Coverage

The remake added comprehensive async tests:

```javascript
// Test: Async function returns promise
async function test() { return 42; }
const p = test();
assert(p instanceof Promise);
p.then(v => assert(v === 42));

// Test: Await suspends correctly
let order = [];
async function f() {
    order.push(1);
    await Promise.resolve();
    order.push(3);
}
f();
order.push(2);
// After microtasks: order = [1, 2, 3]

// Test: Async generator yield
async function* ag() {
    yield await Promise.resolve(1);
    yield await Promise.resolve(2);
}
const gen = ag();
gen.next().then(r => assert(r.value === 1));
gen.next().then(r => assert(r.value === 2));
```

## Lessons Learned

1. **Sometimes Rewrite**: Accumulated debt can exceed refactoring cost
2. **Event Loop is Central**: Everything async flows through the scheduler
3. **Caching Helps**: Small int and string caching reduces allocations
4. **Snapshots Speed Startup**: Clone pre-built state vs. rebuild
5. **Test Async Early**: Async bugs are hard to reproduce

---

*Previous: [Chapter 6: Source Generators](Journey-06-Source-Generators)*
*Next: [Chapter 8: IR Revolution](Journey-08-IR-Revolution) - The instruction-based execution model*
