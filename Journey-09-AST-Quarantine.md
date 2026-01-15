# Chapter 9: AST Quarantine - The Great Migration Completes

*January 10, 2026 - Drawing the line between past and future*

## The Decision

For weeks, two execution paths coexisted:
- **TypedAST Evaluator**: The original tree-walking interpreter
- **IR Execution**: The new instruction-based system

Both worked. Both passed tests. But maintaining both was unsustainable.

It was time to pick a winner.

## The Commit

**Commit:** `242a58fd`
**Date:** January 10, 2026
**Message:** "Quarantine AST evaluators to Legacy namespace (#550)"
**Impact:** 84 files moved

This wasn't deletion. It was quarantine - acknowledging that the code might be needed for reference or fallback, but marking it clearly as **not the future**.

## What Moved to Legacy

```
src/Asynkron.JsEngine/Ast/Legacy/
├── ArrayEvaluator.cs
├── AsyncEvaluator.cs
├── AsyncGeneratorEvaluator.cs
├── BinaryExpressionEvaluator.cs
├── BlockStatementEvaluator.cs
├── CallExpressionEvaluator.cs
├── ClassDeclarationEvaluator.cs
├── ConditionalExpressionEvaluator.cs
├── DestructuringEvaluator.cs
├── ForInStatementEvaluator.cs
├── ForOfStatementEvaluator.cs
├── ForStatementEvaluator.cs
├── FunctionDeclarationEvaluator.cs
├── GeneratorEvaluator.cs
├── IfStatementEvaluator.cs
├── LiteralEvaluator.cs
├── LogicalExpressionEvaluator.cs
├── MemberExpressionEvaluator.cs
├── ObjectExpressionEvaluator.cs
├── SwitchStatementEvaluator.cs
├── TemplateExpressionEvaluator.cs
├── TryStatementEvaluator.cs
├── UnaryExpressionEvaluator.cs
├── UpdateExpressionEvaluator.cs
├── VariableDeclarationEvaluator.cs
├── WhileStatementEvaluator.cs
└── ... (84 files total)
```

## The Obsolete Attribute

Every legacy file received the `[Obsolete]` attribute:

```csharp
namespace Asynkron.JsEngine.Ast.Legacy
{
    [Obsolete("Use IR-based execution instead. This evaluator is maintained for reference only.")]
    public class ForStatementEvaluator
    {
        public static JsValue Evaluate(
            ForStatement node,
            JsEnvironment env,
            EvaluatorContext ctx)
        {
            // The old tree-walking implementation...
        }
    }
}
```

This ensured:
1. Compiler warnings if anyone tries to use them
2. Clear documentation of intent
3. No accidental dependencies from new code

## The New Primary Path

With AST evaluators quarantined, the execution flow simplified:

```
JavaScript Source
       ↓
    Parser
       ↓
   TypedAST
       ↓
    Emitters  ←── BlockEmitter, LoopEmitter, etc.
       ↓
  ExecutionPlan (IR)
       ↓
 ExecutionPlanRunner
       ↓
    Result
```

No more branching based on feature flags. One path forward.

## The Architecture After Quarantine

```
src/Asynkron.JsEngine/
├── Ast/
│   ├── Nodes/                 # TypedAST node definitions (active)
│   │   ├── Expression.cs
│   │   ├── Statement.cs
│   │   ├── Declaration.cs
│   │   └── ...
│   ├── Legacy/                # Quarantined evaluators
│   │   └── [84 files]
│   └── TypedAstEvaluator.cs   # Entry point (delegates to IR)
├── Execution/
│   ├── Emitters/              # AST → IR compilation (active)
│   │   ├── BlockEmitter.cs
│   │   ├── ExpressionEmitter.cs
│   │   └── ...
│   ├── ExecutionPlan.cs       # IR representation (active)
│   ├── ExecutionPlanRunner.cs # IR interpreter (active)
│   └── Instruction.cs         # IR instructions (active)
├── Parser/                    # JavaScript parser (active)
├── Runtime/                   # Object model (active)
└── StdLib/                    # Built-in objects (active)
```

## Why Not Delete?

The legacy code wasn't deleted for several reasons:

1. **Reference Implementation**: Tree-walking is easier to understand than IR. New contributors can read the legacy code to understand JavaScript semantics, then look at IR to see how it's optimized.

2. **Debugging Aid**: When IR produces wrong results, comparing against the AST evaluator helps isolate bugs.

3. **Fallback Safety**: If a critical IR bug is found, the legacy path could be re-enabled temporarily.

4. **Educational Value**: The evolution from tree-walking to IR tells a story. The code is documentation.

## Test Results Post-Quarantine

**Result:** 2,764 tests passed, 6 remaining failures

The 6 failures were edge cases being actively worked:
- Complex nested loop with labeled break
- Async generator with finally block
- Eval in strict mode with new declarations
- (etc.)

The migration didn't break anything significant.

## The Cleanup That Followed

After quarantine, cleanup PRs streamlined the codebase:

**PR #564: "Clean up code"**
- Extracted shared utilities
- Removed 43+ lines of duplicate code
- Inlined unnecessary wrappers

**Standard library consolidation:**
- Remove DateHelper, WeakRefHelper
- Extract JsIteratorBase
- Inline StandardLibrary helpers

Each cleanup made the IR-primary architecture cleaner.

## Metrics

| Metric | Before Quarantine | After |
|--------|-------------------|-------|
| Active evaluator files | 168 | 84 (new) |
| Execution paths | 2 | 1 |
| Feature flags | 3 | 0 |
| Test coverage | Same | Same |
| New contributor onboarding | "Which path?" | "IR path" |

## Lessons Learned

1. **Quarantine > Delete**: Preserve knowledge, prevent accidents
2. **One Path is Simpler**: Dual maintenance is expensive
3. **Obsolete Attribute Works**: Compiler warnings prevent drift
4. **Namespace Isolation**: `Legacy` namespace makes intent clear
5. **Tests Validate Migration**: 2,764 passing tests = confidence

## The Future

With the AST evaluators quarantined, the team could focus on:
- IR optimization
- JIT compilation (future)
- New language features via IR only
- Performance improvements

The quarantine drew a clear line: **IR is the future. Everything else is history.**

---

*Previous: [Chapter 8: IR Revolution](Journey-08-IR-Revolution)*
*Next: [Chapter 10: Human Moments](Journey-10-Human-Moments) - The emotional journey behind the code*
