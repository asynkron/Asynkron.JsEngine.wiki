# Promise and Microtasks

How Promises and the microtask queue work in Asynkron.JsEngine.

---

## Overview

```mermaid
flowchart TB
    subgraph Promise["Promise States"]
        Pending((Pending))
        Fulfilled((Fulfilled))
        Rejected((Rejected))
        
        Pending -->|"resolve(value)"| Fulfilled
        Pending -->|"reject(reason)"| Rejected
    end
    
    subgraph Queue["Execution"]
        Microtask["Microtask Queue"]
        Handler["Handler Processing"]
        Next["Next Promise"]
    end
    
    Fulfilled --> Microtask
    Rejected --> Microtask
    Microtask --> Handler
    Handler --> Next
```

---

## Promise States

```csharp
internal enum PromiseState
{
    Pending,    // Initial state, not yet settled
    Fulfilled,  // Resolved with a value
    Rejected    // Rejected with a reason
}
```

A promise can only transition once: `Pending -> Fulfilled` or `Pending -> Rejected`.

---

## JsPromise Implementation

**File:** `JsTypes/JsPromise.cs`

```csharp
public sealed class JsPromise : IMicrotask
{
    private readonly JsEngine _engine;
    private PromiseState _state = PromiseState.Pending;
    private JsValue _value;
    
    // Handler chain: (onFulfilled, onRejected, nextPromise)
    private List<(IJsCallable?, IJsCallable?, JsPromise)>? _handlers;
    private bool _handlersScheduled;
    
    // Epoch for selective microtask draining
    int IMicrotask.Epoch { get; set; }
}
```

### Resolve

```csharp
public void Resolve(JsValue value)
{
    if (_state != PromiseState.Pending) return;
    
    // Check if value is a thenable
    if (value.IsObject &&
        value.TryGetObject<IJsPropertyAccessor>(out var accessor) &&
        accessor.TryGetProperty("then", out var thenValue) &&
        thenValue.TryGetObject<IJsCallable>(out var thenMethod))
    {
        // Adopt thenable's state
        ResolveThenable(accessor, thenMethod);
        return;
    }
    
    // Direct fulfillment
    _state = PromiseState.Fulfilled;
    _value = value;
    ScheduleProcessing();
}
```

### Reject

```csharp
public void Reject(JsValue reason)
{
    if (_state != PromiseState.Pending) return;
    
    _state = PromiseState.Rejected;
    _value = reason;
    ScheduleProcessing();
}
```

### Then

```csharp
public JsPromise Then(IJsCallable? onFulfilled, IJsCallable? onRejected = null)
{
    var nextPromise = new JsPromise(_engine);
    (_handlers ??= []).Add((onFulfilled, onRejected, nextPromise));
    
    if (_state != PromiseState.Pending)
    {
        ScheduleProcessing();  // Already settled, schedule immediately
    }
    
    return nextPromise;
}
```

---

## Microtask Queue

### IMicrotask Interface

```csharp
internal interface IMicrotask
{
    int Epoch { get; set; }  // For selective draining
    void Execute();
}
```

### Queue Structure

```csharp
// In JsEngine
private readonly Queue<IMicrotask> _microtaskQueue = new();
private int _currentEpoch;
private bool _isDrainingMicrotasks;
```

### Scheduling

```mermaid
flowchart LR
    Settle["Promise settles"] --> Schedule["ScheduleProcessing()"]
    Schedule --> Check{Already scheduled?}
    Check -->|No| Queue["QueueMicrotask(this)"]
    Check -->|Yes| Skip["Skip"]
    Queue --> Epoch["Tag with current epoch"]
```

```csharp
private void ScheduleProcessing()
{
    if (_handlersScheduled) return;
    
    _handlersScheduled = true;
    _engine.QueueMicrotask(this);  // Promise implements IMicrotask
}

internal void QueueMicrotask(IMicrotask task)
{
    task.Epoch = _currentEpoch;
    _microtaskQueue.Enqueue(task);
}
```

---

## Draining Microtasks

```csharp
internal void DrainMicrotasks(int maxEpoch = int.MaxValue, bool force = false)
{
    if (_isDrainingMicrotasks) return;
    
    // Don't drain during module body execution unless forced
    if (_moduleBodyExecutionDepth > 0 && !force) return;
    
    _isDrainingMicrotasks = true;
    try
    {
        List<IMicrotask>? deferred = null;
        
        while (_microtaskQueue.Count > 0)
        {
            var task = _microtaskQueue.Dequeue();
            
            // Defer tasks from later epochs
            if (task.Epoch > maxEpoch)
            {
                deferred ??= [];
                deferred.Add(task);
                continue;
            }
            
            try { task.Execute(); }
            catch (Exception ex) { /* Log, don't propagate */ }
        }
        
        // Re-queue deferred tasks
        if (deferred is { Count: > 0 })
        {
            foreach (var t in deferred)
                _microtaskQueue.Enqueue(t);
        }
    }
    finally
    {
        _isDrainingMicrotasks = false;
    }
}
```

### Epoch-Based Draining

Epochs allow selective microtask draining during module loading:

```mermaid
sequenceDiagram
    participant Module as Module A
    participant Queue as Microtask Queue
    participant Drain as DrainMicrotasks
    
    Module->>Queue: Promise.resolve() [epoch=1]
    Module->>Queue: Then callback [epoch=1]
    Note over Module: Import Module B
    Module->>Queue: Module B promise [epoch=2]
    Drain->>Queue: Drain(maxEpoch=1)
    Note over Queue: Only epoch 1 tasks run
    Note over Queue: Epoch 2 tasks preserved
```

---

## Handler Processing

When `IMicrotask.Execute()` is called on a settled promise:

```csharp
private void ProcessHandlersCore()
{
    if (_state == PromiseState.Pending) return;
    
    var count = _handlers?.Count ?? 0;
    if (count == 0) return;
    
    // Swap handlers to allow new handlers during processing
    var handlersToProcess = _handlers!;
    _handlers = _spareHandlers;
    _spareHandlers = null;
    
    for (var i = 0; i < handlersToProcess.Count; i++)
    {
        var (onFulfilled, onRejected, nextPromise) = handlersToProcess[i];
        
        try
        {
            if (_state == PromiseState.Fulfilled)
                ProcessFulfilledHandler(onFulfilled, nextPromise);
            else
                ProcessRejectedHandler(onRejected, nextPromise);
        }
        catch (Exception ex)
        {
            nextPromise.Reject(new JsValue(ex.Message));
        }
    }
    
    // Reuse list to avoid allocation
    handlersToProcess.Clear();
    _spareHandlers = handlersToProcess;
}
```

---

## Thenable Adoption

When resolving with a thenable (object with `.then()` method):

```csharp
private void ResolveThenable(IJsPropertyAccessor thenable, IJsCallable thenMethod)
{
    var resolveCallback = new ThenableResolveCallback(this);
    var rejectCallback = new ThenableRejectCallback(this);
    
    try
    {
        thenMethod.Invoke([resolveCallback, rejectCallback], thenableValue);
    }
    catch (ThrowSignal signal)
    {
        if (_state == PromiseState.Pending)
            Reject(signal.ThrownValue);
    }
}
```

This allows native promises to interoperate with user-defined thenables.

---

## Promise Combinators

**File:** `StdLib/Promise/PromisePrototype.cs`

### Promise.all()

```javascript
Promise.all([p1, p2, p3]).then(results => { /* all fulfilled */ });
```

Resolves when all promises fulfill, rejects on first rejection.

### Promise.race()

```javascript
Promise.race([p1, p2, p3]).then(first => { /* first to settle */ });
```

Settles with the first promise to settle.

### Promise.allSettled()

```javascript
Promise.allSettled([p1, p2, p3]).then(results => {
    // results: [{ status: 'fulfilled', value }, { status: 'rejected', reason }, ...]
});
```

Waits for all to settle, never rejects.

### Promise.any()

```javascript
Promise.any([p1, p2, p3]).then(first => { /* first to fulfill */ });
```

Fulfills with first fulfillment, rejects with AggregateError if all reject.

---

## Async/Await Integration

Async functions use promises internally:

```mermaid
flowchart TB
    subgraph AsyncFunc["async function()"]
        A1["Create promise"]
        A2["Execute body"]
        A3{await?}
        A4["Attach .then()"]
        A5["Suspend"]
        A6["Resume"]
        A7["Resolve promise"]
    end
    
    A1 --> A2
    A2 --> A3
    A3 -->|"await expr"| A4
    A4 --> A5
    A5 -.->|"microtask"| A6
    A6 --> A2
    A3 -->|"return"| A7
```

See [Generators & Async](Generators-and-Async) for full details.

---

## Performance Optimizations

### 1. No Delegate Allocation

`JsPromise` implements `IMicrotask` directly, avoiding delegate allocation:

```csharp
// Instead of: engine.QueueMicrotask(() => ProcessHandlers())
engine.QueueMicrotask(this);  // this implements IMicrotask
```

### 2. Handler List Swapping

Reuses handler lists to avoid repeated allocations:

```csharp
var handlersToProcess = _handlers!;
_handlers = _spareHandlers;  // Swap
_spareHandlers = null;
// ... process ...
handlersToProcess.Clear();
_spareHandlers = handlersToProcess;  // Save for reuse
```

### 3. Lazy JsObject Creation

```csharp
public JsObject JsObject
{
    get
    {
        if (field is not null) return field;
        
        field = new JsObject();
        field.SetPromiseSlot(this);
        return field;
    }
}
```

The wrapper object is only created when JS code accesses properties.

### 4. Call Depth Tracking

Prevents infinite promise chains:

```csharp
if (++_engine.PromiseCallDepth > _engine.MaxCallDepth)
    throw new InvalidOperationException("Exceeded maximum call depth");
```

---

## queueMicrotask Global

```javascript
queueMicrotask(() => {
    console.log('Runs as microtask');
});
```

```csharp
private JsValue QueueMicrotaskGlobal(IReadOnlyList<JsValue> args)
{
    if (args.Count == 0 || !args[0].TryGetCallable(out var callback))
        throw new ThrowSignal(new JsValue("TypeError: queueMicrotask requires callable"));
    
    QueueMicrotask(JsCallableMicrotask.Rent(callback));
    return JsValue.Undefined;
}
```

---

## See Also

- [Generators & Async](Generators-and-Async) - Async function mechanics
- [Host Integration API](Host-Integration-API) - CreatePromiseFromTask
- [Architecture Overview](Architecture-Overview) - Event loop
- [Performance Patterns](Performance-Patterns) - Pooling strategies
