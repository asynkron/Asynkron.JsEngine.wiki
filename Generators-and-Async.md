# Generators and Async

How generators, async functions, and async generators work in Asynkron.JsEngine.

---

## Overview

| Type | Syntax | Returns | Yields |
|------|--------|---------|--------|
| **Sync Generator** | `function*` | Generator object with `.next()` | `yield` produces iterator results |
| **Async Function** | `async function` | Promise | N/A - uses await |
| **Async Generator** | `async function*` | Async iterator with `.next()` returning Promise | `yield` produces Promises |

```mermaid
flowchart TB
    subgraph SyncGen["Sync Generator"]
        SG1((Call)) --> SG2[/"Iterator"/]
        SG2 --> SG3((".next()"))
        SG3 --> SG4((Execute))
        SG4 --> SG5{yield?}
        SG5 -->|Yes| SG6[/"{value, done:false}"/]
        SG5 -->|No/return| SG7[/"{value, done:true}"/]
        SG6 -.-> SG3
    end
```

```mermaid    
flowchart TB
    subgraph AsyncFunc["Async Function"]
        AF1((Call)) --> AF2[/"Promise"/]
        AF2 --> AF3((Execute))
        AF3 --> AF4{await?}
        AF4 -->|resolved| AF3
        AF4 -->|pending| AF5((Suspend))
        AF5 -.->|.then| AF3
        AF3 --> AF6((resolve/reject))
    end
```

```mermaid 
flowchart TB   
    subgraph AsyncGen["Async Generator"]
        AG1((Call)) --> AG2[/"AsyncIterator"/]
        AG2 --> AG3((".next()"))
        AG3 --> AG4[/"Promise"/]
        AG4 --> AG5((Execute))
        AG5 --> AG6{yield/await?}
        AG6 -->|yield| AG7((resolve Promise))
        AG6 -->|await pending| AG8((Suspend))
        AG8 -.-> AG5
    end
```

---

## Sync Generators

**File:** `Ast/TypedAstEvaluator.SyncGeneratorInvoker.cs`

### Invocation

```csharp
public override JsValue Invoke(IReadOnlyList<JsValue> arguments, JsValue thisValue)
{
    var runner = CreateRunner(arguments, thisValue);
    runner.Initialize();  // Sets up environment, doesn't execute
    return (JsValue)runner.CreateGeneratorObject();  // Returns iterator
}
```

### Yield IR Pattern

A `yield expr` statement becomes:

```
YieldInstruction(expression)     -> pause, return { value: expr, done: false }
StoreResumeValue(targetSlot)     -> on resume, store passed value
```

### HandleYield

```csharp
private static InstructionResult HandleYield(
    ExecutionPlanRunner runner,
    ExecutionInstruction instr,
    ref JsEnvironment environment,
    EvaluationContext context,
    out JsValue returnValue)
{
    var instruction = Unsafe.As<YieldInstruction>(instr);
    var yieldedValue = JsValue.Undefined;

    if (instruction.YieldExpression is not null)
    {
        yieldedValue = instruction.YieldExpression.EvaluateExpression(environment, context);

        if (context.IsThrow)
        {
            return HandleYieldThrowSlow(runner, context, out returnValue);
        }
    }

    runner._programCounter = instruction.Next;
    runner.RecordYield(context, environment);
    runner._state = GeneratorState.Suspended;
    returnValue = CreateIteratorResult(yieldedValue, false);
    return InstructionResult.Return;
}
```

### Resume Modes

```csharp
enum ResumeMode
{
    Next,    // .next(value) -> resume normally with value
    Return,  // .return(value) -> early return
    Throw    // .throw(error) -> inject exception
}
```

### StoreResumeValue

```csharp
private static InstructionResult HandleStoreResumeValue(...)
{
    var (resumeKind, resumePayload) = runner.ConsumeResumeValue();

    if (resumeKind == ResumePayloadKind.Throw)
        context.SetThrow(resumePayload);  // Will be caught or propagate
    else if (resumeKind == ResumePayloadKind.Return)
        context.SetReturn(resumePayload); // Early return
    else if (instruction.TargetSymbol is { } slot)
        StoreSymbolValue(environment, slot, resumePayload);  // x = yield

    return InstructionResult.Continue;
}
```

---

## Yield* Delegation

`yield* iterable` forwards `.next()/.return()/.throw()` to inner iterator:

```csharp
private static InstructionResult HandleYieldStar(...)
{
    var instruction = Unsafe.As<YieldStarInstruction>(instr);

    // Get or create delegated state
    if (!TryGetSymbolValueJsValue(environment, instruction.StateSlotSymbol, out var stateValue) ||
        !stateValue.TryGetObject<YieldStarState>(out var yieldStarState))
    {
        yieldStarState = new YieldStarState();
        StoreSymbolValue(environment, instruction.StateSlotSymbol, yieldStarState);
    }

    // First entry: evaluate iterable
    if (yieldStarState.State is null)
    {
        var iterableValue = instruction.IterableExpression.EvaluateExpression(environment, context);
        yieldStarState.State = CreateDelegatedState(iterableValue, context);
    }

    // Main loop: forward calls to inner iterator
    while (true)
    {
        var iteratorResult = yieldStarState.State!.MoveNext(
            sendValue, propagateThrow, propagateReturn, context, out _);

        if (iteratorResult.Done)
        {
            // Store result value if needed
            if (instruction.ResultSlotSymbol is { } resultSlot)
            {
                StoreSymbolValue(environment, resultSlot, iteratorResult.Value);
            }
            runner._programCounter = instruction.Next;
            break;
        }

        // Yield intermediate value
        yieldStarState.AwaitingResume = true;
        runner._state = GeneratorState.Suspended;
        returnValue = CreateIteratorResult(iteratorResult.Value, false);
        return InstructionResult.Return;
    }

    returnValue = default;
    return InstructionResult.Continue;
}
```

---

## Async Functions

**File:** `Ast/TypedAstEvaluator.AsyncFunctionInvoker.cs`

### Key Difference

Async functions:
- Do NOT expose `.next()/.return()/.throw()` methods
- Drive execution automatically to completion
- Return a Promise that resolves/rejects with the function's result

### Execution Flow

```csharp
public JsValue Execute()
{
    var executor = new HostFunction((_, execArgs) =>
    {
        if (!TryGetExecutorCallbacks(execArgs, out var resolve, out var reject))
            return JsValue.Undefined;

        try
        {
            _inner = new ExecutionPlanRunner(...);
            _inner.Initialize();
            DriveToCompletion(ResumeMode.Next, JsValue.Undefined, resolve, reject);
        }
        catch (ThrowSignal signal)
        {
            AsyncInvokeWithOneArg(reject, signal.ThrownValue);
        }

        return JsValue.Undefined;
    });

    return promiseCtor.Invoke([(JsValue)executor], JsValue.Undefined);
}
```

### DriveToCompletion

```csharp
private void DriveToCompletion(
    ResumeMode mode,
    JsValue argument,
    IJsCallable resolve,
    IJsCallable reject)
{
    var step = _inner!.ExecuteAsyncStep(mode, argument);

    switch (step.Kind)
    {
        case AsyncGeneratorStepKind.Completed:
            AsyncInvokeWithOneArg(resolve, step.Value);
            break;

        case AsyncGeneratorStepKind.Yield:
            // Async functions don't yield externally
            DriveToCompletion(ResumeMode.Next, step.Value, resolve, reject);
            break;

        case AsyncGeneratorStepKind.Throw:
            AsyncInvokeWithOneArg(reject, step.Value);
            break;

        case AsyncGeneratorStepKind.Pending:
            HandlePendingStep(step, resolve, reject);
            break;
    }
}
```

---

## Await Handling

**File:** `Execution/AwaitScheduler.cs`

```mermaid
flowchart TB
    Await["await expr"] --> Check{Is Promise?}
    Check -->|No| Pass["Pass through value"]
    Check -->|Yes| Settled{Already settled?}
    
    Settled -->|Yes| Extract["Extract value"]
    Settled -->|No| Drain["Drain microtasks"]
    Drain --> Recheck{Settled now?}
    
    Recheck -->|Yes| Extract
    Recheck -->|No| Attach["Attach .then()"]
    Attach --> Suspend["Suspend execution"]
    Suspend -.->|"callback"| Resume["Resume with value"]
    
    Extract --> Continue["Continue execution"]
    Pass --> Continue
    Resume --> Continue
```

### TryAwaitPromiseSync (Synchronous Path)

```csharp
public static bool TryAwaitPromiseSync(
    JsValue candidate,
    EvaluationContext context,
    out JsValue resolvedValue,
    bool drainMicrotasks = true)
{
    resolvedValue = candidate;

    // Fast path: non-promise values pass through
    if (!candidate.IsObject)
        return true;

    // Fast path: already settled
    if (TryGetSettledValueFast(candidate, out var settledValue, out var isRejected))
    {
        if (isRejected)
        {
            context.SetThrow(settledValue);
            return false;
        }
        resolvedValue = settledValue;
        return true;
    }

    // Drain microtasks and recheck
    if (drainMicrotasks)
        engine?.DrainMicrotasks(force: true);

    // Slow path: attach then() handlers
    while (resolvedValue.IsObject && IsPromiseLike(resolvedValue))
    {
        var awaitState = RentState();
        var onFulfilled = new AwaitFulfilledCallback(awaitState);
        var onRejected = new AwaitRejectedCallback(awaitState);

        thenCallable.Invoke([(JsValue)onFulfilled, (JsValue)onRejected], promiseObj);

        if (drainMicrotasks)
            engine?.DrainMicrotasks(force: true);

        if (Volatile.Read(ref awaitState.Completed) == 0)
            return false;  // Still pending

        resolvedValue = awaitState.Value;
    }

    return true;
}
```

### TryResolvePromiseOrYield (Async-Aware Path)

For async generators in step mode:

```csharp
public static bool TryResolvePromiseOrYield(
    JsValue candidate,
    bool asyncStepMode,
    ref JsValue pendingPromise,
    EvaluationContext context,
    out JsValue resolvedValue)
{
    // When not in async-step mode, use blocking semantics
    if (!asyncStepMode)
        return TryAwaitPromiseSync(candidate, context, out resolvedValue);

    // Async-aware mode: ALWAYS create async boundary per ES spec
    if (IsPromiseLike(candidate))
    {
        pendingPromise = candidate;
        resolvedValue = JsValue.Undefined;
        return false;  // Signal: SUSPEND HERE
    }

    // Non-promise: wrap in resolved promise for spec compliance
    var resolvedPromise = ResolvedPromiseValue.Rent(candidate, engine);
    pendingPromise = resolvedPromise.AsJsValue;
    resolvedValue = JsValue.Undefined;
    return false;  // Signal: SUSPEND HERE
}
```

---

## Async Generators

**File:** `Ast/TypedAstEvaluator.AsyncGeneratorInvoker.cs`

### Creating the Async Iterator

```csharp
public JsObject CreateAsyncIteratorObject()
{
    var asyncIterator = CreateGeneratorIteratorObject(
        args => CreateStepPromise(ResumeMode.Next, args[0]),
        args => CreateStepPromise(ResumeMode.Return, args[0]),
        args => CreateStepPromise(ResumeMode.Throw, args[0]),
        prototype);

    // asyncIterator[Symbol.asyncIterator] returns itself
    asyncIterator.SetProperty(SymbolKeys.AsyncIterator,
        (JsValue)new HostFunction((thisValue, _) => thisValue));

    return asyncIterator;
}
```

### Step Promise Creation

Each `.next()`, `.return()`, or `.throw()` creates a Promise:

```csharp
private JsValue CreateStepPromise(ResumeMode mode, JsValue argument)
{
    var executor = new HostFunction((_, execArgs) =>
    {
        var (resolve, reject) = TryGetExecutorCallbacks(execArgs);

        var step = _inner.ExecuteAsyncStep(mode, argument);

        switch (step.Kind)
        {
            case AsyncGeneratorStepKind.Yield:
            case AsyncGeneratorStepKind.Completed:
                var result = CreateAsyncIteratorResult(step.Value, step.Done);
                resolve.Invoke([result], JsValue.Undefined);
                break;

            case AsyncGeneratorStepKind.Throw:
                reject.Invoke([step.Value], JsValue.Undefined);
                break;

            case AsyncGeneratorStepKind.Pending:
                HandlePendingStep(step, resolve, reject);
                break;
        }

        return JsValue.Undefined;
    });

    return promiseCtor.Invoke([(JsValue)executor], JsValue.Undefined);
}
```

---

## ExecuteAsyncStep

**File:** `Ast/TypedAstEvaluator.ExecutionPlanRunner.Core.cs`

Core stepping mechanism for async generators:

```csharp
internal AsyncGeneratorStepResult ExecuteAsyncStep(ResumeMode mode, JsValue resumeValue)
{
    var previousAsyncStepMode = AsyncStateRef.AsyncStepMode;
    AsyncStateRef.AsyncStepMode = true;
    AsyncStateRef.PendingPromise = JsValue.Undefined;

    try
    {
        var result = ExecutePlan(mode, resumeValue);

        // Pending promise was hit
        if (AsyncStateRef.PendingPromise.TryGetPropertyAccessor(out _))
        {
            return new AsyncGeneratorStepResult(
                AsyncGeneratorStepKind.Pending,
                JsValue.Undefined,
                false,
                AsyncStateRef.PendingPromise);
        }

        // Parse iterator result { value, done }
        if (result.TryGetObject<IJsPropertyAccessor>(out var obj))
        {
            obj.TryGetProperty("done", out var doneRaw);
            obj.TryGetProperty("value", out var value);
            var done = doneRaw.IsTruthy;
            return done
                ? new AsyncGeneratorStepResult(AsyncGeneratorStepKind.Completed, value, true)
                : new AsyncGeneratorStepResult(AsyncGeneratorStepKind.Yield, value, false);
        }

        return new AsyncGeneratorStepResult(AsyncGeneratorStepKind.Completed, JsValue.Undefined, true);
    }
    finally
    {
        AsyncStateRef.AsyncStepMode = previousAsyncStepMode;
    }
}
```

---

## AsyncGeneratorStepKind

```csharp
internal enum AsyncGeneratorStepKind
{
    Yield,      // Generator yielded a value (not done)
    Completed,  // Generator completed (done: true)
    Throw,      // Generator threw an error
    Pending     // Generator hit a pending promise (await not settled)
}
```

---

## Poolable Callbacks

For memory efficiency, async callbacks are pooled:

```csharp
private sealed class AsyncResumeCallback : IJsCallable
{
    [ThreadStatic] private static AsyncResumeCallback? TCachedFulfilled;
    [ThreadStatic] private static AsyncResumeCallback? TCachedRejected;

    public JsValue Invoke(IReadOnlyList<JsValue> args, JsValue thisValue)
    {
        var executor = _executor!;
        var resolve = _resolve!;
        var reject = _reject!;

        // Clear state before execution
        _executor = null;
        _resolve = null;
        _reject = null;

        var value = args.Count > 0 ? args[0] : JsValue.Undefined;
        var mode = _isRejection ? ResumeMode.Throw : ResumeMode.Next;

        try
        {
            var resumed = executor._inner.ExecuteAsyncStep(mode, value);
            executor.ResolveFromStep(resumed, resolve, reject);
        }
        finally
        {
            // Return to pool
            if (_isRejection)
                TCachedRejected = this;
            else
                TCachedFulfilled = this;
        }

        return JsValue.Undefined;
    }
}
```

---

## Promise Detection

```csharp
public static bool IsPromiseLike(JsValue candidate)
{
    // Fast path: check internal promise slot
    if (JsPromise.TryGetInternalPromise(candidate, out _))
        return true;

    if (!candidate.TryGetObject(out var obj))
        return false;

    // Has a .then() method
    return obj.TryGetProperty("then", out var thenValue) &&
           thenValue.TryGetCallable(out _);
}
```

---

## See Also

- [Architecture Overview](Architecture-Overview) - Execution model overview
- [IR Execution](IR-Execution) - Instruction handling details
- [Performance Patterns](Performance-Patterns) - Callback pooling
