# Chapter 5: TypedAST - Moving Beyond S-Expressions

*November - December 2025 - The great AST migration*

## The Problem with Cons Cells

The Lisp-style S-expression approach served well for rapid prototyping, but cracks were showing:

```csharp
// Every AST operation looked like this:
var head = ((Cons)expr).Head as Symbol;
var args = ((Cons)((Cons)expr).Tail;
var firstArg = ((Cons)args).Head;
// Casting, casting everywhere...
```

**Issues:**

1. **Type Safety**: Everything was `object` - no compile-time checking
2. **Performance**: Boxing/unboxing overhead, Cons allocation
3. **Readability**: `Car`, `Cdr`, `Cadr`, `Caddr` are cryptic
4. **Tooling**: No IDE support for structure navigation
5. **Optimization**: Hard to pattern-match for specialized evaluation

## The TypedAST Solution

Instead of generic Cons cells, use strongly-typed C# records for each AST node:

```csharp
// Before: Generic cons cells
// (let x (+ 1 2))
Cons(Symbol("let"), Cons(Symbol("x"), Cons(Cons(Symbol("+"), ...))))

// After: Typed AST nodes
public record LetDeclaration(
    string Name,
    Expression? Initializer,
    bool IsConst
) : Declaration;

public record BinaryExpression(
    Expression Left,
    BinaryOperator Operator,
    Expression Right
) : Expression;

var node = new LetDeclaration(
    Name: "x",
    Initializer: new BinaryExpression(
        Left: new NumberLiteral(1),
        Operator: BinaryOperator.Add,
        Right: new NumberLiteral(2)
    ),
    IsConst: false
);
```

## The Migration

This wasn't a flag-day rewrite. It was a gradual, PR-by-PR migration spanning PRs #183-203.

### Phase 1: Core Expression Nodes

```csharp
public abstract record Expression;

public record NumberLiteral(double Value) : Expression;
public record StringLiteral(string Value) : Expression;
public record BooleanLiteral(bool Value) : Expression;
public record NullLiteral() : Expression;
public record UndefinedLiteral() : Expression;
public record Identifier(string Name) : Expression;

public record BinaryExpression(
    Expression Left,
    BinaryOperator Op,
    Expression Right
) : Expression;

public record UnaryExpression(
    UnaryOperator Op,
    Expression Operand,
    bool Prefix
) : Expression;

public record CallExpression(
    Expression Callee,
    IReadOnlyList<Expression> Arguments
) : Expression;

public record MemberExpression(
    Expression Object,
    Expression Property,
    bool Computed
) : Expression;
```

### Phase 2: Statements

```csharp
public abstract record Statement;

public record BlockStatement(
    IReadOnlyList<Statement> Body
) : Statement;

public record IfStatement(
    Expression Test,
    Statement Consequent,
    Statement? Alternate
) : Statement;

public record WhileStatement(
    Expression Test,
    Statement Body
) : Statement;

public record ForStatement(
    Statement? Init,
    Expression? Test,
    Expression? Update,
    Statement Body
) : Statement;

public record ReturnStatement(Expression? Argument) : Statement;
public record ThrowStatement(Expression Argument) : Statement;
public record BreakStatement(string? Label) : Statement;
public record ContinueStatement(string? Label) : Statement;
```

### Phase 3: Declarations and Functions

```csharp
public abstract record Declaration : Statement;

public record VariableDeclaration(
    VariableKind Kind,
    IReadOnlyList<VariableDeclarator> Declarations
) : Declaration;

public record VariableDeclarator(
    Pattern Id,
    Expression? Init
);

public record FunctionDeclaration(
    string? Name,
    IReadOnlyList<Pattern> Params,
    BlockStatement Body,
    bool IsAsync,
    bool IsGenerator
) : Declaration;

public record ClassDeclaration(
    string? Name,
    Expression? SuperClass,
    ClassBody Body
) : Declaration;
```

### Phase 4: Patterns (Destructuring)

```csharp
public abstract record Pattern;

public record IdentifierPattern(string Name) : Pattern;

public record ArrayPattern(
    IReadOnlyList<Pattern?> Elements,
    Pattern? Rest
) : Pattern;

public record ObjectPattern(
    IReadOnlyList<PropertyPattern> Properties,
    Pattern? Rest
) : Pattern;

public record AssignmentPattern(
    Pattern Left,
    Expression Right
) : Pattern;
```

## The Commit That Changed Everything

**Commit:** `e9647072`
**Message:** "Replace cons-based transformer with TypedAST (#203)"

This was the culmination - the final piece moving the transformer infrastructure to typed nodes:

```csharp
// Before: CPS transformer operated on Cons cells
public Cons Transform(Cons asyncFunc)
{
    var body = Caddr(asyncFunc);
    var transformed = TransformBody(body);
    return Cons(Symbol("function"), ...);
}

// After: CPS transformer operates on typed nodes
public FunctionDeclaration Transform(FunctionDeclaration asyncFunc)
{
    var transformedBody = TransformBody(asyncFunc.Body);
    return asyncFunc with { Body = transformedBody, IsAsync = false };
}
```

## Benefits Realized

### 1. Compile-Time Safety

```csharp
// Compiler catches mistakes
void Visit(Expression expr)
{
    switch (expr)
    {
        case NumberLiteral n:
            Console.WriteLine(n.Value);
            break;
        case BinaryExpression b:
            Visit(b.Left);   // Compiler knows Left is Expression
            Visit(b.Right);
            break;
        // Compiler warns if cases are missing!
    }
}
```

### 2. Performance

```csharp
// No more boxing for common types
public record NumberLiteral(double Value) : Expression;
// Value is stored inline, no object allocation

// Pattern matching is fast
if (expr is BinaryExpression { Op: BinaryOperator.Add })
{
    // Direct field access, no casting
}
```

### 3. Readability

```csharp
// Before
var funcName = ((Symbol)Cadr(funcDecl)).Name;
var params = CdAddr(funcDecl);
var body = CddAddr(funcDecl);

// After
var funcName = funcDecl.Name;
var params = funcDecl.Params;
var body = funcDecl.Body;
```

### 4. Tooling

- IDE autocomplete works
- Refactoring is safe
- Go-to-definition works
- Static analysis possible

## The Parallel Evaluators

During migration, both evaluation paths existed:

```csharp
public class Engine
{
    private readonly ConsEvaluator _consEval;    // Legacy path
    private readonly TypedAstEvaluator _typedEval; // New path

    public JsValue Execute(string code)
    {
        var ast = Parse(code);

        // Feature flag to switch
        if (_useTypedAst)
            return _typedEval.Evaluate(ast);
        else
            return _consEval.Evaluate(ToConsTree(ast));
    }
}
```

This allowed gradual migration with safety nets.

## Related Commits

**Commit:** `efdd6513`
**Message:** "Replace Cons CPS and constant expression transformers (#199)"

The CPS transformer was one of the trickiest to migrate - it needed to preserve async semantics while operating on typed nodes.

## The S-Expression Legacy

The Cons cells didn't disappear entirely. They evolved:

- **Parser output**: TypedAST directly
- **Evaluation**: TypedAST evaluator
- **Transformations**: TypedAST → TypedAST
- **Legacy**: Cons-based code quarantined (see Chapter 9)

The Lisp DNA remained in the architecture's spirit - pattern matching, recursive descent, environment chains - but the implementation moved to modern C# idioms.

## Lessons Learned

1. **Gradual Migration Works**: PR-by-PR is safer than big bang
2. **Type Systems Help**: Compile-time errors beat runtime surprises
3. **Keep Both Paths**: Feature flags enable safe rollout
4. **Records Are Great**: C# 9+ records are perfect for AST nodes
5. **Naming Matters**: `Cadr` → `node.Left` is a huge readability win

---

*Previous: [Chapter 4: Test262](Journey-04-Test262)*
*Next: [Chapter 6: Source Generators](Journey-06-Source-Generators) - Roslyn-powered code generation*
