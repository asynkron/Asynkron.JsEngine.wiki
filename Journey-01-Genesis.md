# Chapter 1: Genesis - A JavaScript Engine with Lisp at its Core

*November 7, 2025 - The day it all began*

## The Prompt That Started It All

Before there was Asynkron.JsEngine, there was a simple idea typed into Codex:

> **"I want to create a JS execution engine using C#**
>
> 1. it will need a js parser/grammar.
> 2. I want to represent the result of the parser as S-expressions / CDR/Cons
> 3. the execution engine can then treat the code similar to lisp"

Three sentences. That's all it took.

The vision was clear: **Parse JavaScript. Treat it like Lisp.** A recursive descent parser producing cons cells that a Lisp-style evaluator could walk. No bytecode compilation. No complex JIT. Just the elegant simplicity of S-expressions.

---

## The True Origin: OTelMCP

**Repository:** `asynkron/Asynkron.OTelMCP`
**Branch:** `codex/create-js-execution-engine-in-c#`
**Date:** Early November 2025

Codex took that prompt and generated the initial implementation in a single response:

### Codex Output Summary

> **Summary**
>
> Introduced the new Asynkron.JsEngine library with cons-based S-expression primitives, a lexer/parser, and an evaluator so JavaScript-like code can run with Lisp-style semantics and host interop hooks.
>
> Added parser and evaluator unit tests that lock in expression shapes, arithmetic, functions, closures, and host callbacks for the engine.
>
> Updated repository context documentation to cover the new runtime and its dedicated test project.
>
> **Testing**
> - `dotnet build Asynkron.OTelMCP.sln`
> - `dotnet test Asynkron.OTelMCP.sln`
>
> **Files: 23**

23 files. One prompt. A working JavaScript engine with tests.

It was called `JsLispEngine` and had this architecture:

```
src/Asynkron.JsEngine/
├── Parsing/JsSExpressionBuilder.cs  ← Esprima AST → S-expressions
├── Runtime/JsLispEngine.cs          ← The original engine class
├── SExpressions/SExpression.cs      ← Cons, Symbol, Literal, Nil
└── context.md
```

**Key difference:** The original used **Esprima** (a C# port of the Esprima JavaScript parser) to parse JavaScript, then converted the Esprima AST nodes into S-expressions.

From the original `context.md`:
> *"This project hosts a lightweight JavaScript execution engine that lowers Esprima's JavaScript AST into Lisp-style S-expressions and evaluates them using a small Lisp interpreter."*

### The Rewrite

Between the Codex generation and the "first" commit, the code was significantly rewritten:

| Original (OTelMCP) | Rewritten (JsEngine) |
|-------------------|---------------------|
| Esprima parser (external) | Handwritten Lexer/Parser |
| `JsLispEngine` class | `Evaluator` static class |
| `SExpression.cs` (all-in-one) | Split: `Cons.cs`, `Symbol.cs` |
| Basic evaluation | Added: `JsObject`, `JsArray`, `JsFunction` |
| No control flow signals | `BreakSignal`, `ContinueSignal`, etc. |

The Esprima dependency was removed in favor of a handwritten recursive descent parser - a decision that would prove crucial for later features like generators and async/await.

---

## The First Commit

**Commit:** `b56a9075`
**Date:** November 7, 2025
**Message:** "Initial commit"

Just the boilerplate - `.gitignore`, `LICENSE`, a minimal `README.md`. The calm before the storm.

## The Real Beginning

**Commit:** `44d26990`
**Date:** November 7, 2025 22:23:23 +0100
**Message:** "first"
**Size:** 4,270 insertions across 26 files

One word. Lowercase. But behind it: a complete JavaScript interpreter built on Lisp fundamentals.

## The Radical Design Decision

Most JavaScript engines parse JavaScript into a traditional AST with typed nodes (BinaryExpression, FunctionDeclaration, etc.). This engine took a different path:

**Parse JavaScript. Evaluate it as Lisp.**

The architecture drew directly from classic Lisp interpreters:
- **Cons cells** for all AST structure
- **Interned symbols** for identifiers and operators
- **Environment chains** for lexical scoping
- **A recursive evaluator** that pattern-matches on cons cells

### Files Created

```
src/Asynkron.JsEngine/
├── Asynkron.JsEngine.csproj    # .NET 8.0 project
├── Cons.cs                     # S-expression cons cells (201 lines)
├── Symbol.cs                   # Interned symbols (46 lines)
├── JsSymbols.cs                # Predefined symbols
├── Environment.cs              # Lexical scoping (98 lines)
├── Evaluator.cs                # The Lisp-style interpreter (1,174 lines!)
├── Lexer.cs                    # JavaScript tokenizer (309 lines)
├── Parser.cs                   # JS → S-expression compiler (940 lines)
├── BreakSignal.cs              # Control flow signals
├── ContinueSignal.cs
├── ReturnSignal.cs
├── ThrowSignal.cs
├── JsObject.cs                 # JavaScript object semantics
├── JsArray.cs
├── JsFunction.cs
├── HostFunction.cs             # C# interop
├── IJsCallable.cs
├── JsEngine.cs                 # Public API
└── ...
```

## The Lisp Core

### Cons Cells: The Universal Data Structure

In Lisp, everything is a list built from cons cells. Each cons has a `head` (car) and `tail` (cdr):

```csharp
public sealed class Cons
{
    public object Head { get; }    // The first element (car)
    public object Tail { get; }    // The rest of the list (cdr)

    public static readonly Cons Nil = null!;  // Empty list

    public Cons(object head, object? tail)
    {
        Head = head;
        Tail = tail;
    }
}
```

A list `(1 2 3)` is represented as:
```
Cons(1, Cons(2, Cons(3, Nil)))
```

### JavaScript as S-Expressions

The parser compiled JavaScript syntax into S-expression form:

```javascript
// JavaScript source
let x = 1 + 2;

// Parsed to S-expression (conceptually):
(let x (+ 1 2))

// Actual Cons structure:
Cons(Symbol("let"),
  Cons(Symbol("x"),
    Cons(Cons(Symbol("+"),
           Cons(1,
             Cons(2, Nil))),
      Nil)))
```

More complex examples:

```javascript
// JavaScript
function add(a, b) { return a + b; }

// S-expression
(function add (a b)
  (return (+ a b)))

// JavaScript
if (x > 0) { y = 1; } else { y = 2; }

// S-expression
(if (> x 0)
  (block (= y 1))
  (block (= y 2)))

// JavaScript
for (let i = 0; i < 10; i++) { sum += i; }

// S-expression
(for (let i 0) (< i 10) (++ i)
  (block (+= sum i)))
```

### Symbol Interning: Efficient Identity

Just like in Lisp, symbols were interned - each unique name exists only once in memory:

```csharp
public sealed class Symbol
{
    private static readonly Dictionary<string, Symbol> _symbols = new();
    public string Name { get; }

    private Symbol(string name) => Name = name;

    public static Symbol Get(string name)
    {
        if (!_symbols.TryGetValue(name, out var sym))
        {
            sym = new Symbol(name);
            _symbols[name] = sym;
        }
        return sym;
    }
}
```

This allowed the evaluator to use reference equality for fast comparisons:

```csharp
// Fast identity check instead of string comparison
if (head == JsSymbols.Let) { /* handle let */ }
if (head == JsSymbols.If) { /* handle if */ }
if (head == JsSymbols.Function) { /* handle function */ }
```

### Predefined Symbols

```csharp
public static class JsSymbols
{
    public static readonly Symbol Let = Symbol.Get("let");
    public static readonly Symbol Const = Symbol.Get("const");
    public static readonly Symbol Var = Symbol.Get("var");
    public static readonly Symbol If = Symbol.Get("if");
    public static readonly Symbol While = Symbol.Get("while");
    public static readonly Symbol For = Symbol.Get("for");
    public static readonly Symbol Function = Symbol.Get("function");
    public static readonly Symbol Return = Symbol.Get("return");
    public static readonly Symbol Add = Symbol.Get("+");
    public static readonly Symbol Sub = Symbol.Get("-");
    public static readonly Symbol Mul = Symbol.Get("*");
    public static readonly Symbol Div = Symbol.Get("/");
    // ... many more
}
```

## The Evaluator: A Classic Lisp Interpreter

The evaluator was a textbook Lisp `eval` function that pattern-matched on the head symbol:

```csharp
public class Evaluator
{
    public object Evaluate(object expr, Environment env)
    {
        // Self-evaluating: numbers, strings, booleans
        if (expr is double or string or bool)
            return expr;

        // Symbol lookup
        if (expr is Symbol sym)
            return env.Lookup(sym.Name);

        // Cons cell: it's a form to evaluate
        if (expr is Cons cons)
        {
            var head = cons.Head;

            // Special forms
            if (head == JsSymbols.Let)
                return EvaluateLet(cons, env);
            if (head == JsSymbols.If)
                return EvaluateIf(cons, env);
            if (head == JsSymbols.While)
                return EvaluateWhile(cons, env);
            if (head == JsSymbols.Function)
                return EvaluateFunction(cons, env);
            if (head == JsSymbols.Return)
                throw new ReturnSignal(Evaluate(Cadr(cons), env));

            // Operators
            if (head == JsSymbols.Add)
                return EvaluateAdd(cons, env);

            // Function application
            return EvaluateCall(cons, env);
        }

        throw new Exception($"Cannot evaluate: {expr}");
    }
}
```

### Environment Chains (Lexical Scoping)

Just like Scheme/Lisp, scoping used linked environments:

```csharp
public class Environment
{
    private readonly Dictionary<string, object> _bindings = new();
    private readonly Environment? _parent;

    public Environment(Environment? parent = null)
    {
        _parent = parent;
    }

    public void Define(string name, object value)
    {
        _bindings[name] = value;
    }

    public object Lookup(string name)
    {
        if (_bindings.TryGetValue(name, out var value))
            return value;
        if (_parent != null)
            return _parent.Lookup(name);
        throw new ReferenceError($"'{name}' is not defined");
    }

    public void Set(string name, object value)
    {
        if (_bindings.ContainsKey(name))
            _bindings[name] = value;
        else if (_parent != null)
            _parent.Set(name, value);
        else
            throw new ReferenceError($"'{name}' is not defined");
    }
}
```

Closures captured their lexical environment:

```javascript
function makeCounter() {
    let count = 0;
    return function() { return ++count; };
}
```

The inner function stored a reference to the environment where `count` was defined.

### Control Flow via Exceptions (Signals)

A clever Lisp-ism: non-local control flow using exceptions:

```csharp
public class BreakSignal : Exception { }
public class ContinueSignal : Exception { }

public class ReturnSignal : Exception
{
    public object Value { get; }
    public ReturnSignal(object value) => Value = value;
}

public class ThrowSignal : Exception
{
    public object Value { get; }
    public ThrowSignal(object value) => Value = value;
}
```

When evaluating a `return` statement:
```csharp
if (head == JsSymbols.Return)
{
    var value = Evaluate(Cadr(cons), env);
    throw new ReturnSignal(value);
}
```

The enclosing function caught it:
```csharp
object EvaluateCall(Cons call, Environment env)
{
    var func = Evaluate(Car(call), env);
    var args = EvaluateArgs(Cdr(call), env);

    try
    {
        return func.Invoke(args);
    }
    catch (ReturnSignal signal)
    {
        return signal.Value;
    }
}
```

This pattern made loops with `break`/`continue` straightforward:
```csharp
object EvaluateWhile(Cons while_, Environment env)
{
    var condition = Cadr(while_);
    var body = Caddr(while_);

    while (IsTruthy(Evaluate(condition, env)))
    {
        try
        {
            Evaluate(body, env);
        }
        catch (BreakSignal)
        {
            break;
        }
        catch (ContinueSignal)
        {
            continue;
        }
    }
    return JsUndefined.Value;
}
```

## Why Lisp?

The Lisp-style architecture offered several advantages:

1. **Simplicity**: One data structure (cons) for everything
2. **Uniformity**: All constructs evaluated the same way
3. **Extensibility**: Adding new forms was trivial
4. **Debugging**: S-expressions are easy to print and inspect
5. **Transformation**: AST transforms (like CPS) were natural list operations

It also had drawbacks that would drive later evolution:
- **Performance**: Cons cell allocation for every expression
- **Type Safety**: `object` boxing everywhere
- **Optimization**: Hard to analyze for fast paths

## The Test Suite

From day one, 932 tests ensuring correctness:

- **565 evaluator tests** - runtime behavior
- **367 parser tests** - S-expression generation

This test-first mentality would prove crucial as the architecture evolved.

## What Came Next

Within hours of "first":

| PR | Feature |
|----|---------|
| #1 | README, solution structure |
| #2 | Ternary operator, template literals, getters/setters |
| #3 | Spread/rest operators |
| #4 | Array methods, Math object |
| #5 | Date, JSON objects |
| #6-7 | CPS transformer infrastructure |

The Lisp foundation was solid. The rapid iteration had begun.

---

*Next: [Chapter 2: CPS for Async](Journey-02-CPS-Async) - Introducing continuation-passing style*
