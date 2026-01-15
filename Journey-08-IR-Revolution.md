# Chapter 8: IR Revolution - The Instruction-Based Execution Model

*December 2025 - From tree-walking to bytecode-ish execution*

## The Three-Headed Hydra

Before IR, the engine ran **three different execution models simultaneously**:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Code Execution (Pre-IR)                       │
├─────────────────────────────────────────────────────────────────┤
│  Sync Functions      │  Async Functions    │  Generators        │
│  ─────────────────   │  ─────────────────  │  ─────────────     │
│  AST Tree-Walking    │  CPS Transformation │  YieldTracker      │
│  (TypedAST Eval)     │  (Continuation)     │  (State Machine)   │
└─────────────────────────────────────────────────────────────────┘
```

A single script could invoke all three:

```javascript
function sync() { return 1 + 2; }           // AST tree-walking
async function getData() { return await p; } // CPS transformed
function* gen() { yield 1; yield 2; }       // YieldTracker state machine
```

**Problems with three models:**
- Different suspension mechanisms
- Hard to debug (which model is running?)
- CPS adds code size overhead
- YieldTracker replayed from start (expensive)
- Edge cases where models interact badly

## Why IR?

IR unifies everything into one execution model. Tree-walking interpreters have inherent limitations:

1. **Call Stack Depth**: Recursive evaluation can overflow
2. **Suspension**: Can't pause mid-expression without CPS
3. **Optimization**: Hard to apply peephole optimizations
4. **Cache Locality**: Chasing pointers through AST nodes is cache-unfriendly

The solution: compile **all code** to a linear sequence of instructions (Intermediate Representation).

```
┌─────────────────────────────────────────────────────────────────┐
│                    Code Execution (Post-IR)                      │
├─────────────────────────────────────────────────────────────────┤
│  Sync Functions      │  Async Functions    │  Generators        │
│  ─────────────────   │  ─────────────────  │  ─────────────     │
│        IR            │        IR           │       IR           │
│    (Execute)         │   (Await instr)     │  (Yield instr)     │
└─────────────────────────────────────────────────────────────────┘
```

One model. One debugger. One optimization pipeline.

## The Critical Milestone

**Commit:** `2033c643`
**Date:** December 24, 2025
**Message:** "Remove YieldTracker replay mechanism - all yields now lowered to IR"

This was the moment IR became real. Generators no longer replayed from the start - they had true suspension at any point.

## Instruction Set Design

### Core Instructions

```csharp
public abstract record Instruction;

// Stack operations
public record PushConstant(JsValue Value) : Instruction;
public record PushUndefined() : Instruction;
public record Pop() : Instruction;
public record Dup() : Instruction;

// Variable access
public record LoadSlot(int Slot) : Instruction;
public record StoreSlot(int Slot) : Instruction;
public record LoadGlobal(string Name) : Instruction;
public record StoreGlobal(string Name) : Instruction;

// Property access
public record GetProperty(string Name) : Instruction;
public record SetProperty(string Name) : Instruction;
public record GetElement() : Instruction;
public record SetElement() : Instruction;

// Binary operations
public record Add() : Instruction;
public record Sub() : Instruction;
public record Mul() : Instruction;
public record Div() : Instruction;
public record Eq() : Instruction;
public record StrictEq() : Instruction;
public record Lt() : Instruction;
public record Gt() : Instruction;

// Control flow
public record Jump(int Target) : Instruction;
public record JumpIfTrue(int Target) : Instruction;
public record JumpIfFalse(int Target) : Instruction;
public record JumpIfTruthy(int Target) : Instruction;

// Function calls
public record Call(int ArgCount) : Instruction;
public record New(int ArgCount) : Instruction;
public record Return() : Instruction;

// Generator/async
public record Yield() : Instruction;
public record Await() : Instruction;
public record YieldStar() : Instruction;

// Exception handling
public record Throw() : Instruction;
public record EnterTry(int CatchLabel, int FinallyLabel) : Instruction;
public record LeaveTry() : Instruction;
```

### Execution Plan

An `ExecutionPlan` packages instructions with metadata:

```csharp
public class ExecutionPlan
{
    public IReadOnlyList<Instruction> Instructions { get; }
    public IReadOnlyList<JsValue> Constants { get; }
    public int LocalCount { get; }
    public int ParameterCount { get; }
    public string? Name { get; }
    public bool IsGenerator { get; }
    public bool IsAsync { get; }

    // Exception handler table
    public IReadOnlyList<ExceptionHandler> Handlers { get; }

    // Source mapping for debugging
    public IReadOnlyList<SourceMapping> SourceMaps { get; }
}
```

## The Emitter Architecture

**Commit:** `4161e424`
**Date:** December 29, 2025
**Message:** "Emitters"
**Size:** 1,694 insertions

Instead of one monolithic emitter, specialized emitters for each construct:

```
src/Asynkron.JsEngine/Execution/Emitters/
├── BlockEmitter.cs
├── ControlFlowEmitter.cs
├── DeclarationEmitter.cs
├── ExpressionEmitter.cs
├── ForOfEmitter.cs
├── LoopEmitter.cs
├── SwitchEmitter.cs
├── TryEmitter.cs
├── WithEmitter.cs
└── YieldEmitter.cs
```

### Emitter Example: ForOf

```csharp
public class ForOfEmitter
{
    private readonly EmitterContext _ctx;

    public void Emit(ForOfStatement forOf)
    {
        // 1. Evaluate iterable
        _ctx.ExpressionEmitter.Emit(forOf.Right);

        // 2. Get iterator
        _ctx.Emit(new GetIterator());

        // Loop start
        var loopStart = _ctx.DefineLabel("for_of_loop");
        var loopEnd = _ctx.DefineLabel("for_of_end");

        _ctx.MarkLabel(loopStart);

        // 3. Call iterator.next()
        _ctx.Emit(new Dup());                 // Keep iterator on stack
        _ctx.Emit(new CallMethod("next", 0));
        _ctx.Emit(new Dup());                 // Keep result on stack
        _ctx.Emit(new GetProperty("done"));
        _ctx.Emit(new JumpIfTrue(loopEnd));

        // 4. Get value and bind to loop variable
        _ctx.Emit(new GetProperty("value"));
        EmitBinding(forOf.Left);

        // 5. Execute body
        _ctx.BlockEmitter.Emit(forOf.Body);

        // 6. Loop back
        _ctx.Emit(new Jump(loopStart));

        _ctx.MarkLabel(loopEnd);
        _ctx.Emit(new Pop());  // Clean up iterator
    }
}
```

### Emitter Example: TryCatch

```csharp
public class TryEmitter
{
    public void Emit(TryStatement tryStmt)
    {
        var catchLabel = _ctx.DefineLabel("catch");
        var finallyLabel = tryStmt.Finalizer != null
            ? _ctx.DefineLabel("finally")
            : -1;
        var endLabel = _ctx.DefineLabel("try_end");

        // Enter try block
        _ctx.Emit(new EnterTry(catchLabel, finallyLabel));

        // Try body
        _ctx.BlockEmitter.Emit(tryStmt.Block);
        _ctx.Emit(new LeaveTry());
        _ctx.Emit(new Jump(finallyLabel >= 0 ? finallyLabel : endLabel));

        // Catch block
        if (tryStmt.Handler != null)
        {
            _ctx.MarkLabel(catchLabel);
            EmitCatchBinding(tryStmt.Handler.Param);
            _ctx.BlockEmitter.Emit(tryStmt.Handler.Body);
            _ctx.Emit(new Jump(finallyLabel >= 0 ? finallyLabel : endLabel));
        }

        // Finally block
        if (tryStmt.Finalizer != null)
        {
            _ctx.MarkLabel(finallyLabel);
            _ctx.BlockEmitter.Emit(tryStmt.Finalizer);
        }

        _ctx.MarkLabel(endLabel);
    }
}
```

## The Executor

The `ExecutionPlanRunner` interprets IR instructions:

```csharp
public class ExecutionPlanRunner
{
    private JsValue[] _stack;
    private int _sp;  // Stack pointer
    private int _ip;  // Instruction pointer
    private JsValue[] _locals;
    private ExecutionPlan _plan;

    public JsValue Run(ExecutionPlan plan, JsValue[] args)
    {
        _plan = plan;
        _stack = new JsValue[256];
        _locals = new JsValue[plan.LocalCount];
        _ip = 0;
        _sp = 0;

        // Copy args to locals
        for (int i = 0; i < args.Length && i < plan.ParameterCount; i++)
            _locals[i] = args[i];

        while (_ip < plan.Instructions.Count)
        {
            var instr = plan.Instructions[_ip++];
            Execute(instr);
        }

        return _sp > 0 ? _stack[--_sp] : JsValue.Undefined;
    }

    private void Execute(Instruction instr)
    {
        switch (instr)
        {
            case PushConstant pc:
                _stack[_sp++] = pc.Value;
                break;

            case LoadSlot ls:
                _stack[_sp++] = _locals[ls.Slot];
                break;

            case StoreSlot ss:
                _locals[ss.Slot] = _stack[--_sp];
                break;

            case Add:
                var right = _stack[--_sp];
                var left = _stack[--_sp];
                _stack[_sp++] = JsValue.Add(left, right);
                break;

            case JumpIfFalse jif:
                if (!_stack[--_sp].ToBoolean())
                    _ip = jif.Target;
                break;

            case Call call:
                ExecuteCall(call.ArgCount);
                break;

            case Yield:
                // Save state and return control
                throw new YieldException(_stack[--_sp], _ip, _locals);

            case Await:
                // Save state and schedule continuation
                var promise = _stack[--_sp];
                throw new AwaitException(promise, _ip, _locals);

            // ... other instructions
        }
    }
}
```

## Generator Suspension with IR

The key innovation: generators no longer replay. They save and restore state:

```csharp
public class GeneratorInstance
{
    private int _suspendedIp;
    private JsValue[] _suspendedLocals;
    private JsValue[] _suspendedStack;
    private ExecutionPlan _plan;

    public JsValue Next(JsValue input)
    {
        var runner = new ExecutionPlanRunner();

        try
        {
            // Resume from suspended state
            return runner.Resume(
                _plan,
                _suspendedIp,
                _suspendedLocals,
                _suspendedStack,
                input
            );
        }
        catch (YieldException yield)
        {
            // Save state for next resume
            _suspendedIp = yield.ResumePoint;
            _suspendedLocals = yield.Locals;
            _suspendedStack = yield.Stack;

            return new IteratorResult(yield.Value, done: false);
        }
        catch (ReturnException ret)
        {
            return new IteratorResult(ret.Value, done: true);
        }
    }
}
```

## Top-Level Script Execution

**Commit:** `47f5e9f1`
**Date:** December 30, 2025
**Message:** "Top-Level IR Execution for Scripts"

Scripts (not just functions) now ran through IR:

```csharp
public class ScriptRunner
{
    private readonly ExecutionPlanCache _cache;

    public JsValue Execute(ProgramNode program, Realm realm)
    {
        // Get or compile execution plan
        var plan = _cache.GetOrCreate(program, () =>
        {
            var emitter = new ScriptEmitter(realm);
            return emitter.Emit(program);
        });

        var runner = new ExecutionPlanRunner(realm);
        return runner.Run(plan, Array.Empty<JsValue>());
    }
}
```

## Performance Impact

IR execution brought measurable improvements:

| Metric | Tree-Walking | IR |
|--------|--------------|-----|
| Function calls | 1x | ~2x faster |
| Loops | 1x | ~3x faster |
| Generator yield | Replay overhead | O(1) resume |
| Stack depth | Limited | Unlimited (via explicit stack) |

## Instruction Optimization

**Commit:** `e03e1d55` (Jan 2026)
**Message:** "Audit instruction struct sizes and optimization opportunities"

```csharp
// Before: Instructions were classes with virtual dispatch
public abstract class Instruction { }
public class Add : Instruction { }

// After: Instructions are structs with tag-based dispatch
public readonly struct Instruction
{
    public readonly InstructionKind Kind;
    public readonly int Operand1;
    public readonly int Operand2;

    // 12 bytes total - fits in cache line nicely
}
```

**Commit:** `4e4ecd87`
**Message:** "Apply hot/cold path separation to instruction handlers"

```csharp
// Hot path: common operations inlined
[MethodImpl(MethodImplOptions.AggressiveInlining)]
private void ExecuteAdd()
{
    var right = _stack[--_sp];
    var left = _stack[--_sp];

    // Fast path: both numbers
    if (left.IsNumber && right.IsNumber)
    {
        _stack[_sp++] = JsValue.FromNumber(
            left.AsNumber() + right.AsNumber()
        );
        return;
    }

    // Cold path: complex coercion
    ExecuteAddSlow(left, right);
}

[MethodImpl(MethodImplOptions.NoInlining)]
private void ExecuteAddSlow(JsValue left, JsValue right)
{
    // String concatenation, object coercion, etc.
}
```

## What IR Enabled

1. **True Generator Suspension**: No more replay
2. **Async without CPS**: Await saves state naturally
3. **Optimization Potential**: Peephole, constant folding
4. **Debugging**: Linear instruction stream is inspectable
5. **JIT-Ready**: IR is a stepping stone to native code

---

*Previous: [Chapter 7: Async Remake](Journey-07-Async-Remake)*
*Next: [Chapter 9: AST Quarantine](Journey-09-AST-Quarantine) - The great migration completes*
