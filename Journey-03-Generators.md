# Chapter 3: Generators

*November 2025 - yield, yield*, and the replay nightmare*

## What Are Generators?

Generators are functions that can pause and resume:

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

Each `yield` pauses execution. Each `next()` resumes from where we left off.

Unlike async functions (which return one Promise), generators can yield multiple values over time. This requires true suspension and resumption of execution state.

So, how do you implement that in a tree-walking interpreter?

## My First Approach: Replay

My initial idea was... not great.

**But:** it worked! (Sort of.)

The `YieldTracker` tracked how many yields we'd processed:

```csharp
public class YieldTracker
{
    private int _yieldIndex;
    private int _resumeIndex;

    public bool ShouldYield(int index)
    {
        if (_yieldIndex == index)
        {
            _yieldIndex++;
            return true;
        }
        return false;
    }
}
```

On each `next()` call, we'd **re-execute the entire function from the start**, skipping yields until we reached the one we needed.

Yes, really.

```javascript
function* example() {
    console.log('a');  // Runs on next() #1, #2, #3...
    yield 1;
    console.log('b');  // Runs on next() #2, #3...
    yield 2;
    console.log('c');  // Runs on next() #3...
    yield 3;
}
```

Every `next()` re-runs from the top. "a" gets logged three times. "b" gets logged twice.

I told you it wasn't great. :-)

## Why It Worked (Barely)

For pure generators without side effects, replay was fine. The state machine correctly tracked which yield to stop at.

**But:** side effects? Disaster. API calls, DOM mutations, file writes - all would execute multiple times.

## yield* Delegation

OK, now things got worse with `yield*`:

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

`yield*` basically means "yield everything from this other iterator."

Now we had nested generators, each with their own replay state. The environment restoration bugs were... fun.

## The Breaking Point

I knew replay was a hack. But fixing it meant fundamentally changing how generators worked.

That meant IR.

**December 24, 2025** - The commit that changed everything:

> "Remove YieldTracker replay mechanism - all yields now lowered to IR"

No more replay. Generators now compiled to actual instruction sequences that could save and restore state properly:

```
LABEL state_0:
    LOG "a"
    YIELD 1
    STORE_STATE 1
    RETURN_YIELD

LABEL state_1:
    LOG "b"
    YIELD 2
    STORE_STATE 2
    RETURN_YIELD

LABEL state_2:
    LOG "c"
    YIELD 3
    RETURN_DONE
```

Each `next()` jumps to the right label and continues from there. No replay. O(1) resume.

## Lessons

1. **Replay is a trap** - It works until it doesn't, and then it *really* doesn't
2. **Side effects expose bad designs** - If your approach can't handle `console.log`, it's wrong
3. **Sometimes you need to throw it away** - YieldTracker worked for months before we killed it
4. **IR enables things AST can't** - True suspension needs explicit state

In short: the replay approach shipped. It passed tests. It was demonstrably wrong for real-world code.

Sometimes "it works" isn't good enough.

---

*Previous: [Chapter 2: CPS for Async](Journey-02-CPS-Async)*
*Next: [Chapter 4: Test262](Journey-04-Test262) - 93,000 ways to be humbled*

//Roger
