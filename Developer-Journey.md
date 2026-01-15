# Developer Journey

A chronicle of building Asynkron.JsEngine from the ground up - the technical milestones, architectural pivots, and the human moments that shaped this JavaScript engine.

## The Story

What started as a Lisp-inspired S-expression interpreter on November 7, 2025 evolved through **3,036 commits** into a full IR-based JavaScript engine with ECMAScript compliance. This logbook captures that journey.

## Timeline

```
Nov 7, 2025   Genesis - S-expression interpreter with Cons cells
     |
     |-----> CPS transformation for async functions
     |-----> Generator state machine with YieldTracker
     |-----> Test262 integration (80,000+ test cases)
     |
Dec 2025     TypedAST migration begins
     |-----> Source generators for stdlib
     |-----> Async system complete overhaul
     |-----> IR revolution - Emitters architecture
     |
Jan 2026     AST evaluators quarantined
     |-----> IR becomes primary execution engine
```

## Chapters

### Foundation
- **[Chapter 1: Genesis](Journey-01-Genesis)** - The first commit and original Lisp-inspired architecture

### Building the Runtime
- **[Chapter 2: CPS for Async](Journey-02-CPS-Async)** - Continuation Passing Style transformation
- **[Chapter 3: Generators](Journey-03-Generators)** - State machines and yield semantics
- **[Chapter 4: Test262](Journey-04-Test262)** - ECMAScript compliance testing

### The Great Refactoring
- **[Chapter 5: TypedAST](Journey-05-TypedAST)** - Moving beyond Cons cells
- **[Chapter 6: Source Generators](Journey-06-Source-Generators)** - Roslyn-powered code generation
- **[Chapter 7: Async Remake](Journey-07-Async-Remake)** - Complete async system overhaul

### The IR Era
- **[Chapter 8: IR Revolution](Journey-08-IR-Revolution)** - The instruction-based execution model
- **[Chapter 9: AST Quarantine](Journey-09-AST-Quarantine)** - Legacy namespace and the migration

### Behind the Commits
- **[Chapter 10: Human Moments](Journey-10-Human-Moments)** - The "works" commits, breakthroughs, and emotional journey

## Statistics

| Metric | Value |
|--------|-------|
| Total Commits | 3,036 |
| Development Period | Nov 7, 2025 - Present |
| Major PRs | 570+ |
| Test262 Tests Added | 80,000+ |
| Files in Legacy Quarantine | 84 |

## The Evolution

The engine went through distinct phases, including a remarkable period where **three execution models ran simultaneously**:

### Phase 1: Pure Lisp (Nov 2025)
- S-expression AST with Cons cells
- Signal-based control flow (BreakSignal, ReturnSignal, etc.)
- Environment chains for scoping
- **Everything** tree-walked through the evaluator

### Phase 2: The Three-Headed Hydra (Nov-Dec 2025)
At its most complex, the engine juggled **three different execution models** depending on what code was running:

| Code Type | Execution Model |
|-----------|-----------------|
| Synchronous code | **AST tree-walking** - Cons cells, then TypedAST |
| Async functions | **CPS transformation** - Rewritten to continuation-passing style |
| Generators | **IR + YieldTracker** - State machine with instruction-like control |

A single script might touch all three:
```javascript
function sync() { return 1; }           // AST tree-walking
async function fetchData() { ... }      // CPS transformed
function* gen() { yield 1; yield 2; }   // IR state machine
```

This complexity was necessary but painful to maintain.

### Phase 3: TypedAST Unification (Dec 2025)
- Strongly-typed AST nodes replaced Cons cells
- CPS transformation operated on typed nodes
- YieldTracker state machine improved
- Still 3 models, but better organized

### Phase 4: IR Takes Over (Late Dec 2025 - Jan 2026)
- Generators fully lowered to IR (YieldTracker removed)
- Async functions converted to IR with suspend/resume
- AST evaluators quarantined to Legacy namespace
- **One execution model** to rule them all

## Notable Commits

| Commit | Message | Significance |
|--------|---------|--------------|
| `b56a9075` | Initial commit | The beginning |
| `44d26990` | first | 4,270 lines of actual implementation |
| `670b1926` | Add Test262 test suite | 80,000+ compliance tests |
| `2033c643` | Remove YieldTracker replay | IR handles all yields |
| `242a58fd` | Quarantine AST evaluators | The great migration |
| `de7089af` | CRITICAL BREAKTHROUGH | All-caps celebration |

---

*This logbook serves as both documentation and memory - a record of decisions made, problems solved, and lessons learned.*
