# Execution Tiers: AST, IR, and IL

The engine uses a tiered execution model. This page documents the current state and future roadmap.

---

## Current State

```mermaid
flowchart TB
    subgraph Implemented["Implemented"]
        AST((AST Walking))
        IR((IR Execution))
    end
    
    subgraph Planned["Planned"])
        ExprBytecode((Expression Bytecode))
        IL((IL/JIT))
    end
    
    Source[/"JS Source"/] --> Parser((Parser))
    Parser --> ASTNode((AST))
    ASTNode --> Decision{with/eval?}
    Decision -->|Yes| AST
    Decision -->|No| Lowering((ExecutionPlanBuilder))
    Lowering --> IR
    
    IR -.->|"Next"| ExprBytecode
    ExprBytecode -.->|"Future"| IL
    
    AST --> Result[/"JsValue"/]
    IR --> Result
```

### Execution Tier Summary

| Tier | Status | Description |
|------|--------|-------------|
| **AST Walking** | Complete | Recursive evaluation, fallback path |
| **IR Execution** | Complete | Flat instruction sequence with control flow |
| **Expression Bytecode** | Planned | Bytecode for expression evaluation within IR |
| **IL/JIT** | Planned (future) | Native code compilation |

---

## Tier 1: AST Walking

Direct recursive evaluation of the AST tree.

### When Used

- Function contains `with` statement
- Function contains direct `eval()` call
- IR lowering fails (fallback)

### Location

**Files:** `Ast/Legacy/*.cs` (41 extension files)

### Pattern

```csharp
// Each AST node type has extension methods
internal static JsValue EvaluateForJsValue(
    this BlockStatement block,
    ref JsEnvironment environment,
    EvaluationContext context)
{
    JsValue result = JsValue.Undefined;
    
    foreach (var statement in block.Body)
    {
        result = statement.EvaluateForJsValue(ref environment, context);
        
        if (context.ShouldStopEvaluation)
            return result;
    }
    
    return result;
}
```

### Performance

- Slowest tier
- Virtual dispatch per AST node
- Deep call stacks for nested expressions
- No flat slot optimization

---

## Tier 2: IR Execution (Current Primary Path)

Lowered intermediate representation with explicit control flow.

### What It Does

- Flattens control flow (if/loops/switch) into linear instruction sequence
- Explicit jump targets replace nested AST structure
- Enables flat slot optimization for O(1) variable access
- Supports pause/resume for generators and async

### What It Does NOT Do (Yet)

- **Expressions are still AST nodes** - Instructions contain `ExpressionNode` references
- No bytecode for expression evaluation
- Expression evaluation still uses AST dispatch

### Instruction Types (43 kinds)

```csharp
internal enum InstructionKind : byte
{
    // Control flow - fully lowered
    Jump,
    Branch,              // Contains ExpressionNode for condition
    Break,
    Continue,
    Return,              // Contains ExpressionNode for return value
    
    // Statements - fully lowered  
    PushEnvironment,
    PopEnvironment,
    EnterTry,
    EnterCatch,
    LeaveTry,
    EndFinally,
    BreakableEnter,
    BreakableExit,
    
    // Iterators - fully lowered
    IteratorInit,        // Contains ExpressionNode for iterable
    IteratorMoveNext,
    IteratorClose,
    ForInInit,           // Contains ExpressionNode for object
    ForInMoveNext,
    
    // Generators - fully lowered
    Yield,               // Contains ExpressionNode for yield value
    YieldStar,           // Contains ExpressionNode for iterable
    StoreResumeValue,
    
    // Optimized operations
    BinaryOp,            // Contains ExpressionNode for left/right
    IncrementSlot,       // Fast path for i++/--i
    CompoundAssignmentSlot,  // Fast path for s += i
    
    // Still uses AST evaluation
    Statement,           // Wraps StatementNode
    EvaluateAndDiscard,  // Wraps ExpressionNode
    Expression,          // Wraps ExpressionNode
    SimpleVariableDeclaration,  // Contains ExpressionNode initializer
    ComplexVariableDeclaration, // Wraps VariableDeclaration
    ClassDeclaration,    // Wraps ClassDeclaration
    // ...
}
```

### Current Architecture

```mermaid
flowchart LR
    subgraph IR["IR Layer (Lowered)"]
        Jump["Jump"]
        Branch["Branch"]
        Push["PushEnvironment"]
        Iter["IteratorInit"]
    end
    
    subgraph AST["AST Layer (Not Lowered)"]
        Expr["ExpressionNode"]
        Cond["Condition"]
        Init["Initializer"]
    end
    
    Branch -->|contains| Cond
    Iter -->|contains| Expr
    SimpleVar["SimpleVarDecl"] -->|contains| Init
```

### Example: Branch Instruction

```csharp
// The Branch instruction is lowered (explicit targets)
// But it still contains an AST node for the condition
internal sealed record BranchInstruction(
    ExpressionNode Condition,  // <-- Still AST!
    int ConsequentIndex,       // Lowered target
    int AlternateIndex)        // Lowered target
    : ExecutionInstruction(InstructionKind.Branch, -1);

// Handler evaluates condition via AST
private static InstructionResult HandleBranch(...)
{
    // This calls AST evaluation!
    var conditionValue = instruction.Condition.EvaluateExpression(
        ref environment, context);
    
    if (JsOps.ToBoolean(conditionValue))
        runner._programCounter = instruction.ConsequentIndex;
    else
        runner._programCounter = instruction.AlternateIndex;
    
    return InstructionResult.Jump;
}
```

### Optimized Fast Paths

Some expressions have specialized instructions that bypass AST evaluation:

```csharp
// IncrementSlot - fast path for i++, ++i, i--, --i
internal sealed record IncrementSlotInstruction(
    int Next,
    Symbol TargetSymbol,
    bool IsIncrement,
    bool IsPrefix,
    int FlatSlotId = -1)  // Direct slot access when >= 0

// Handler uses flat slots directly when available
private static InstructionResult HandleIncrementSlot(...)
{
    if (instruction.FlatSlotId >= 0 && runner._flatSlots is not null)
    {
        // Super fast path - no AST, no symbol lookup
        ref var slot = ref runner._flatSlots[instruction.FlatSlotId];
        var oldValue = slot.NumberValue;
        slot = new JsValue(instruction.IsIncrement ? oldValue + 1 : oldValue - 1);
        return InstructionResult.Continue;
    }
    
    // Slow path - symbol lookup
    return HandleIncrementSlotSlow(...);
}
```

---

## Tier 3: Expression Bytecode (Planned)

The next step is to lower expressions into bytecode, eliminating AST evaluation from the hot path.

### Goal

Replace `ExpressionNode` references in instructions with bytecode sequences.

### Conceptual Design

```mermaid
flowchart TB
    subgraph Current["Current"]
        IR1["IR Instruction"]
        AST1["ExpressionNode"]
        IR1 -->|contains| AST1
        AST1 -->|evaluates via| Walk["AST Walking"]
    end
    
    subgraph Planned["Planned"]
        IR2["IR Instruction"]
        BC["Expression Bytecode"]
        IR2 -->|contains| BC
        BC -->|evaluates via| Stack["Stack Machine"]
    end
```

### Example Transformation

```javascript
// Source
if (a + b > c) { ... }
```

**Current IR:**
```
BranchInstruction(
    Condition: BinaryExpression(  // AST node
        Operator: GreaterThan,
        Left: BinaryExpression(   // Nested AST
            Operator: Add,
            Left: IdentifierExpression(a),
            Right: IdentifierExpression(b)
        ),
        Right: IdentifierExpression(c)
    ),
    ConsequentIndex: 5,
    AlternateIndex: 10
)
```

**Planned with Bytecode:**
```
BranchInstruction(
    ConditionBytecode: [
        LoadSlot(flatSlotId: 0),    // a
        LoadSlot(flatSlotId: 1),    // b
        Add,
        LoadSlot(flatSlotId: 2),    // c
        GreaterThan
    ],
    ConsequentIndex: 5,
    AlternateIndex: 10
)
```

### Benefits

| Aspect | AST Evaluation | Bytecode |
|--------|---------------|----------|
| Dispatch | Virtual per node | Array indexing |
| Memory | AST node allocations | Compact byte array |
| Inlining | Limited | JIT-friendly |
| Cache locality | Poor (pointer chasing) | Good (sequential) |

### Expression Opcodes (Conceptual)

```csharp
// NOT IMPLEMENTED - conceptual design
internal enum ExpressionOpcode : byte
{
    // Stack operations
    LoadConst,      // Push constant
    LoadSlot,       // Push slot value
    LoadProperty,   // Push obj.property
    
    // Arithmetic
    Add,
    Subtract,
    Multiply,
    Divide,
    Modulo,
    Power,
    Negate,
    
    // Comparison
    Equals,
    StrictEquals,
    NotEquals,
    StrictNotEquals,
    LessThan,
    LessThanOrEqual,
    GreaterThan,
    GreaterThanOrEqual,
    
    // Logical
    Not,
    
    // Type
    TypeOf,
    InstanceOf,
    In,
    
    // Call
    Call,
    New,
    
    // Store
    StoreSlot,
    StoreProperty,
}
```

---

## Tier 4: IL/JIT Compilation (Future)

Native code generation for maximum performance.

### Status

**Not planned for near term.** Expression bytecode is the priority.

### Rationale

1. IR + bytecode will cover most performance needs
2. IL generation is complex and hard to maintain
3. Debugging JIT-compiled code is difficult
4. Startup time increases with JIT

### If/When Implemented

The approach would likely be:
- Tiered compilation (interpret first, JIT hot functions)
- Expression-level compilation, not whole functions
- Bailout to interpreter on deoptimization

---

## Execution Path Decision

```mermaid
flowchart TD
    Call["Function Call"] --> Check{Has with/eval?}
    Check -->|Yes| AST["AST Walking"]
    Check -->|No| Cache{Plan Cached?}
    Cache -->|Yes| Run["Run IR"]
    Cache -->|No| Build["Build ExecutionPlan"]
    Build --> Success{Lowering OK?}
    Success -->|Yes| Store["Cache Plan"]
    Store --> Run
    Success -->|No| AST
    
    Run --> Expr{Expression?}
    Expr -->|"Current"| ASTEval["AST Evaluate"]
    Expr -->|"Planned"| BCEval["Bytecode Evaluate"]
    
    ASTEval --> Result[/"JsValue"/]
    BCEval --> Result
    AST --> Result
```

---

## Coverage Matrix

### Control Flow (Fully Lowered)

| Construct | IR Instruction | Status |
|-----------|---------------|--------|
| `if/else` | `BranchInstruction` | Control lowered, condition is AST |
| `for` | `Jump` + `Branch` | Control lowered |
| `while` | `Jump` + `Branch` | Control lowered |
| `do-while` | `Jump` + `Branch` | Control lowered |
| `switch` | `Branch` chain | Control lowered |
| `try/catch/finally` | `EnterTry`/`LeaveTry`/`EndFinally` | Fully lowered |
| `break/continue` | `BreakInstruction`/`ContinueInstruction` | Fully lowered |
| `return` | `ReturnInstruction` | Lowered, value is AST |
| `throw` | `ThrowInstruction` | Lowered, value is AST |

### Generators/Async (Fully Lowered)

| Construct | IR Instruction | Status |
|-----------|---------------|--------|
| `yield` | `YieldInstruction` | Lowered, value is AST |
| `yield*` | `YieldStarInstruction` | Lowered, iterable is AST |
| `await` | Reuses yield mechanism | Lowered |
| Resume | `StoreResumeValueInstruction` | Fully lowered |

### Iterators (Partially Lowered)

| Construct | IR Instructions | Status |
|-----------|-----------------|--------|
| `for-of` | `IteratorInit`/`MoveNext`/`Close` | Control lowered, iterable is AST |
| `for-in` | `ForInInit`/`MoveNext` | Control lowered, object is AST |
| Destructuring | `ArrayDestructuring*` | Control lowered |

### Expressions (Not Lowered - Uses AST)

| Category | Examples | Status |
|----------|----------|--------|
| Arithmetic | `a + b`, `x * y` | AST evaluation |
| Comparison | `a > b`, `x === y` | AST evaluation |
| Logical | `a && b`, `!x` | AST evaluation |
| Property access | `obj.prop`, `arr[i]` | AST evaluation |
| Function calls | `fn()`, `obj.method()` | AST evaluation |
| Object/Array literals | `{}`, `[]` | AST evaluation |
| Template literals | `` `hello ${name}` `` | AST evaluation |

### Optimized Fast Paths (Bypass AST)

| Pattern | Instruction | Condition |
|---------|-------------|-----------|
| `i++`, `++i`, `i--`, `--i` | `IncrementSlotInstruction` | Identifier with resolved slot |
| `s += x`, `s -= x`, etc. | `CompoundAssignmentSlotInstruction` | Identifier with resolved slot |

---

## Debug Tools

### AssertNoAstEvaluation

Verify IR execution doesn't fall back to AST:

```csharp
#if DEBUG
EvaluationContext.AssertNoAstEvaluation = true;
// Throws if code uses AST walking
engine.Evaluate("...");
#endif
```

Note: This will throw for most code since expressions still use AST.

### ExecutionPlan Printing

```csharp
var plan = ExecutionPlanBuilder.Build(function);
var output = ExecutionPlanPrinter.Print(plan);
```

---

## Roadmap Summary

```mermaid
gantt
    title Execution Tier Roadmap
    dateFormat YYYY
    section Complete
    AST Walking           :done, ast, 2023, 2024
    IR Control Flow       :done, ir, 2023, 2024
    IR Generators/Async   :done, gen, 2023, 2024
    section In Progress
    IR Fast Paths         :active, fast, 2024, 2025
    section Planned
    Expression Bytecode   :expr, 2025, 2026
    section Future
    IL/JIT               :il, 2026, 2027
```

---

## See Also

- [IR Execution](IR-Execution) - Detailed IR instruction handling
- [Architecture Overview](Architecture-Overview) - High-level execution model
- [Performance Patterns](Performance-Patterns) - Optimization techniques
- [Generators & Async](Generators-and-Async) - Pauseable execution
