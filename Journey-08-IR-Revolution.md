# Chapter 8: IR Revolution

*December 2025 - From three-headed monster to one execution model*

## The Problem: Three Heads

OK, remember the execution model situation? Let me paint the picture:

```
┌───────────────────────────────────────────────────────┐
│                  The Three-Headed Monster              │
├───────────────────────────────────────────────────────┤
│  Sync Code         │  Async Code       │  Generators  │
│  ─────────────     │  ─────────────    │  ────────    │
│  AST Tree-Walk     │  CPS Transform    │  YieldTracker│
└───────────────────────────────────────────────────────┘
```

One script could hit all three:

```javascript
function sync() { return 1; }           // AST evaluator
async function fetchData() { await x; } // CPS transformed
function* gen() { yield 1; yield 2; }   // YieldTracker state machine
```

Debugging? Good luck figuring out which model was running.

Performance? Three different overhead profiles.

Maintenance? Three codepaths to update for every change.

I hated it. Let's fix it.

## The Solution: IR

Intermediate Representation. Compile everything to a flat sequence of instructions. One model. One debugger. One optimization pipeline.

```
┌───────────────────────────────────────────────────────┐
│                  The Unified Model                     │
├───────────────────────────────────────────────────────┤
│  Sync Code         │  Async Code       │  Generators  │
│  ─────────────     │  ─────────────    │  ────────    │
│       IR           │       IR          │      IR      │
│    (Execute)       │   (Await instr)   │ (Yield instr)│
└───────────────────────────────────────────────────────┘
```

One model. One codebase. One headache instead of three.

## The Instruction Set

I designed a simple stack-based instruction set:

```csharp
// Stack manipulation
public record PushConstant(JsValue Value) : Instruction;
public record Pop() : Instruction;
public record Dup() : Instruction;

// Variables (slot-based)
public record LoadSlot(int Slot) : Instruction;
public record StoreSlot(int Slot) : Instruction;

// Operations
public record Add() : Instruction;
public record Sub() : Instruction;
public record Mul() : Instruction;
public record Call(int ArgCount) : Instruction;

// Control flow
public record Jump(int Target) : Instruction;
public record JumpIfFalse(int Target) : Instruction;

// The magic ones
public record Yield() : Instruction;
public record Await() : Instruction;
```

`Yield` and `Await` are basically just instructions like any other. They save state and return control. No transformation, no replay, just execution.

## The Emitters

**December 29, 2025** - The emitter refactor:

Instead of one giant "compile everything" function, specialized emitters for each construct:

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

Each emitter knows how to compile one thing. Compose them for complex code. Clean separation of concerns.

## The Executor

Running IR is straightforward:

```csharp
public class ExecutionPlanRunner
{
    private JsValue[] _stack;
    private int _sp;  // Stack pointer
    private int _ip;  // Instruction pointer
    private JsValue[] _locals;

    public JsValue Run(ExecutionPlan plan, JsValue[] args)
    {
        while (_ip < plan.Instructions.Count)
        {
            var instr = plan.Instructions[_ip++];

            switch (instr)
            {
                case PushConstant pc:
                    _stack[_sp++] = pc.Value;
                    break;

                case Add:
                    var right = _stack[--_sp];
                    var left = _stack[--_sp];
                    _stack[_sp++] = JsValue.Add(left, right);
                    break;

                case Yield:
                    // Save state, return control
                    throw new YieldException(_stack[--_sp], _ip, _locals);

                case Await:
                    // Save state, schedule continuation
                    var promise = _stack[--_sp];
                    throw new AwaitException(promise, _ip, _locals);
            }
        }
    }
}
```

Fetch instruction, execute instruction, repeat. When you hit `Yield` or `Await`, save state and bail out. Resume later from the saved state.

## The Critical Milestone

**December 24, 2025** - Christmas Eve. The commit message:

> "Remove YieldTracker replay mechanism - all yields now lowered to IR"

No more replay. Generators compile to IR instructions that can suspend and resume at any point. O(1) resume time.

This was the moment IR became real.

## Performance

| Metric | AST + CPS + YieldTracker | IR |
|--------|-------------------------|-----|
| Function calls | 1x | ~2x faster |
| Loops | 1x | ~3x faster |
| Generator yield | O(n) replay | O(1) resume |
| Memory | 3 code paths | 1 code path |

The numbers speak for themselves.

## But How Do You Know?

OK, here's the thing about performance claims: they're worthless without measurement.

"IR is faster" - how do you know? "This optimization helps" - prove it.

I needed visibility. Not just for me - for my AI agents too. When an agent asks "why is this slow?", it needs to actually *see* the answer. No screenshots, no GUIs.

## Building the Profiler

So, I built one: [Asynkron.Profiler](https://github.com/asynkron/Asynkron.Profiler)

A terminal-based profiler that shows:
- CPU hotspots
- Memory allocations
- Exception counts
- Lock contention

```
┌─────────────────────────────────────────────────────┐
│  CPU Hotspots                                       │
├─────────────────────────────────────────────────────┤
│  ExecutionPlanRunner.Run         45.2%   ████████  │
│  JsValue.Add                     12.1%   ██        │
│  PropertyDescriptor.Get           8.3%   █         │
└─────────────────────────────────────────────────────┘
```

Text output. Parseable. AI-readable.

This is how I validated the IR performance claims. Not "it feels faster" but "here's the profile, here's the hotspot, here's the improvement."

In the agentic era, your tools need to work for agents too.

## Instruction Optimization

Once everything was IR, optimization became possible:

```csharp
// Hot path: both numbers (common case)
[MethodImpl(MethodImplOptions.AggressiveInlining)]
private void ExecuteAdd()
{
    var right = _stack[--_sp];
    var left = _stack[--_sp];

    if (left.IsNumber && right.IsNumber)
    {
        // Fast path - inline
        _stack[_sp++] = JsValue.FromNumber(
            left.AsNumber() + right.AsNumber()
        );
        return;
    }

    // Slow path - handle strings, objects, coercion
    ExecuteAddSlow(left, right);
}
```

Hot/cold path separation. Inline the common case. Make the slow path not inline so it doesn't bloat the hot path.

## What IR Enables

1. **True suspension** - Save instruction pointer, resume later
2. **Unified debugging** - One model to trace
3. **Optimization** - Peephole, constant folding, etc.
4. **JIT potential** - IR is one step from machine code

We're not doing JIT yet. **But:** we could. The architecture supports it.

## Lessons

1. **One model beats three** - Always
2. **IR is the natural endpoint** - Tree-walking hits walls, IR doesn't
3. **Christmas Eve commits are valid** - If the code is ready, ship it
4. **Replay was always wrong** - I knew it, shipped it anyway, fixed it later

In short: the IR revolution took weeks of work. It simplified everything that came after.

---

*Previous: [Chapter 7: Async Remake](Journey-07-Async-Remake)*
*Next: [Chapter 9: AST Quarantine](Journey-09-AST-Quarantine) - Sending the old code to live on a farm*

//Roger
