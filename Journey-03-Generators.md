# Chapter 3: Generators

*November 2025 - Pausable functions and the state machine pattern*

## The Challenge

Generators are functions that can pause (`yield`) and resume:

```javascript
function* counter() {
    yield 1;
    yield 2;
    yield 3;
}

const gen = counter();
gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
gen.next(); // { value: 3, done: false }
gen.next(); // { value: undefined, done: true }
```

Unlike async functions (which return one Promise), generators can yield multiple values over time. This requires true suspension and resumption of execution state.

## The Commits

**Commit:** `1be6e300`
**Message:** "Add generator/iterator transformer infrastructure with parsing support"

**Commit:** `4f21bad3`
**Message:** "Fix generator state machine to properly resume execution"

## The State Machine Approach

Generators were compiled to state machines:

```javascript
// Original
function* example() {
    const a = yield 1;
    const b = yield a + 1;
    return b + 1;
}

// Conceptual transformation
function example() {
    let state = 0;
    let a, b;

    return {
        next(input) {
            switch (state) {
                case 0:
                    state = 1;
                    return { value: 1, done: false };
                case 1:
                    a = input;
                    state = 2;
                    return { value: a + 1, done: false };
                case 2:
                    b = input;
                    state = 3;
                    return { value: b + 1, done: true };
            }
        }
    };
}
```

## YieldTracker

The initial implementation used `YieldTracker` to manage generator state:

```csharp
public class YieldTracker
{
    private int _yieldIndex;
    private int _resumeIndex;
    private object? _sentValue;

    public bool ShouldYield(int index)
    {
        if (_yieldIndex == index)
        {
            _yieldIndex++;
            return true;
        }
        return false;
    }

    public void Resume(object? value)
    {
        _sentValue = value;
        _resumeIndex++;
    }
}
```

The evaluator would:
1. Execute the generator function body
2. When hitting a `yield`, check `YieldTracker.ShouldYield()`
3. If true, save state and return the yielded value
4. On `next()`, increment `_resumeIndex` and re-execute from the beginning
5. Skip yields until reaching `_resumeIndex`, then continue

### The "Replay" Problem

This approach had a significant flaw: **replay**. Each `next()` call re-executed the entire function from the start, skipping past yields already processed. This meant:

- Side effects could run multiple times
- Performance degraded with more yields
- Complex control flow was error-prone

## Iterator Protocol

Generators implement the iterator protocol:

```javascript
const gen = counter();

// Manual iteration
let result = gen.next();
while (!result.done) {
    console.log(result.value);
    result = gen.next();
}

// for...of iteration
for (const value of counter()) {
    console.log(value);
}
```

The engine needed both:
- `next()` method returning `{ value, done }`
- `[Symbol.iterator]()` returning the generator itself

## yield* Delegation

**Commit:** `dd477438`
**Message:** "Fix yield* environment restoration on generator resume"

Generator delegation was particularly tricky:

```javascript
function* inner() {
    yield 1;
    yield 2;
}

function* outer() {
    yield* inner();  // Delegate to inner generator
    yield 3;
}
```

The `yield*` operator required:
1. Getting an iterator from the operand
2. Delegating `next()` calls to it
3. Forwarding values back and forth
4. Detecting when the inner generator is done
5. Resuming the outer generator

Environment restoration on resume was a subtle bug that took careful debugging to resolve.

## The Path to IR

**Critical Milestone - December 24, 2025:**

**Commit:** `2033c643`
**Message:** "Remove YieldTracker replay mechanism - all yields now lowered to IR"

This commit marked the end of the YieldTracker era. Instead of replaying, generators were now compiled to IR instructions that explicitly encoded the state machine:

```
LABEL state_0:
    YIELD $1
    JUMP_IF_DONE end
    STORE $a, <input>

LABEL state_1:
    ADD $tmp, $a, $1
    YIELD $tmp
    JUMP_IF_DONE end
    STORE $b, <input>

LABEL state_2:
    ADD $result, $b, $1
    RETURN $result

LABEL end:
    RETURN_DONE
```

No replay. No re-execution. True suspension.

## Key Lessons

1. **Replay is expensive**: Re-executing to skip yields doesn't scale
2. **State must be explicit**: The state machine pattern works but needs proper encoding
3. **IR enables true suspension**: Instruction-based execution can pause at any point

## Timeline

| Date | Milestone |
|------|-----------|
| Nov 2025 | Generator transformer infrastructure |
| Nov 2025 | State machine with YieldTracker |
| Dec 2025 | yield* delegation fixes |
| Dec 24, 2025 | **YieldTracker removed - IR handles all yields** |

---

*Previous: [Chapter 2: CPS for Async](Journey-02-CPS-Async)*
*Next: [Chapter 4: Test262](Journey-04-Test262) - ECMAScript compliance testing*
