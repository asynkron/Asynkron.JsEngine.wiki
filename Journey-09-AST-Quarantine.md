# Chapter 9: AST Quarantine

*January 10, 2026 - Sending the old code to live on a farm*

## The Situation

I had two execution paths running in parallel:
- The old tree-walking AST evaluator
- The new IR-based system

Both worked. Both passed tests. Both required maintenance.

This was dumb. Pick one. Ship it.

## The Decision

IR won. It was faster, cleaner, and unified async/generators/sync into one model.

The AST evaluators? Time for them to go.

But I didn't delete them. That felt... wrong. They worked. They taught me things. They might be useful for debugging weird IR bugs later.

So I quarantined them.

## The Commit

**Commit:** `242a58fd`
**Message:** "Quarantine AST evaluators to Legacy namespace (#550)"
**Damage:** 84 files moved

Everything got the `[Obsolete]` attribute:

```csharp
namespace Asynkron.JsEngine.Ast.Legacy
{
    [Obsolete("Use IR-based execution. This is here for reference only.")]
    public class ForStatementEvaluator
    {
        // The old way...
    }
}
```

Try to use them? Compiler warning. Accidentally depend on them? Compiler warning. The compiler became the bouncer.

## What Moved

```
src/Asynkron.JsEngine/Ast/Legacy/
├── ArrayEvaluator.cs
├── AsyncEvaluator.cs
├── AsyncGeneratorEvaluator.cs
├── BinaryExpressionEvaluator.cs
├── BlockStatementEvaluator.cs
├── CallExpressionEvaluator.cs
├── ClassDeclarationEvaluator.cs
├── ... (84 files total)
```

84 files. Moved, not deleted. They still exist. They just live in the `Legacy` namespace now, quietly judging the new code.

## The New World

After quarantine, the execution flow is clean:

```
JavaScript Source
       ↓
    Parser
       ↓
   TypedAST
       ↓
    Emitters
       ↓
  ExecutionPlan (IR)
       ↓
 ExecutionPlanRunner
       ↓
    Result
```

One path. No feature flags. No "which evaluator should I use?" questions from new contributors.

## Why Keep Them?

Reasonable question. Here's my thinking:

1. **Reference** - Tree-walking is easier to read than IR. When someone asks "how does ForStatement work?", the legacy code is a readable answer.

2. **Debugging** - When IR produces garbage, comparing against the AST evaluator helps find the bug.

3. **Safety net** - If IR breaks spectacularly, I can re-enable the old path while fixing it.

4. **History** - The evolution tells a story. Code is documentation.

## Test Results

**After quarantine:** 2,764 tests passed, 6 failures remaining.

The 6 failures were edge cases I was actively working:
- Nested loops with labeled break
- Async generators with finally
- Eval weirdness

The migration didn't break anything significant. Good.

## The Cleanup Sprint

With the legacy code safely quarantined, I could clean house.

But cleaning a codebase this size? You need tools.

### The Roslyn Hammer

First, I cranked Roslyn diagnostics to maximum pain:

- Unused variable? **Error**
- Unused method? **Error**
- Wrong nullability? **Warning**
- Possible null dereference? **Error**

The IDE lit up like a Christmas tree. Yellow and red everywhere.

Annoying? Absolutely. But it forces you to fix things *now* instead of "later" (which means never).

### The Duplication Problem

Standard code duplication analyzers are slow. Minutes for a large codebase. When you need a quick feedback loop during cleanup, minutes is unacceptable.

So I built [Asynkron.QuickDup](https://github.com/asynkron/Asynkron.QuickDup):

```bash
$ quickdup --path src/Asynkron.JsEngine --ext .cs --min 2
Found 3 duplications in 487ms
```

**487ms** for 100,000+ lines of code.

Fast enough to run on every commit. Fast enough to actually use. Fast enough for AI agents in their workflow.

### The Ralph Wiggum Method

I let AI agents constantly clean the codebase:

1. Find something smelly
2. Fix it
3. Check: more or less code after the fix?
4. If less, keep it
5. Repeat

No grand plans. No architectural debates. Just continuous small improvements. Like a Roomba for code.

### The Results

**PR #564: "Clean up code"**
- Killed duplicate code
- Inlined unnecessary wrappers
- Removed dead helpers

Each cleanup PR made the IR path cleaner. No more "but this might be used by the legacy evaluator" hesitation.

## The Numbers

| Before | After |
|--------|-------|
| 168 active evaluator files | 84 new IR-based files |
| 2 execution paths | 1 execution path |
| 3 feature flags | 0 feature flags |
| "Which path?" | "IR path" |

## Lessons

1. **Quarantine beats delete** - Keep the knowledge, prevent accidents
2. **One path is simpler** - Dual maintenance is expensive
3. **`[Obsolete]` works** - Compiler warnings prevent drift
4. **Namespace isolation is clear** - `Legacy` says what it means
5. **Tests validate everything** - 2,764 passing tests = confidence

## What's Next

With the old code quarantined, I could focus on:
- IR optimization
- Maybe JIT someday
- New features go straight to IR
- Performance improvements

The quarantine drew the line: **IR is the future. Everything else is history.**

---

*Previous: [Chapter 8: IR Revolution](Journey-08-IR-Revolution)*
*Next: [Chapter 10: Human Moments](Journey-10-Human-Moments) - The emotional bits*
