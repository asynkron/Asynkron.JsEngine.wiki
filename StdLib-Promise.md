# Promise

The `Promise` built-in provides asynchronous programming support.

**Implementation Status: 100% Complete**

## Overview

| Category | Methods | Implemented |
|----------|---------|-------------|
| Static Methods | 7 | 7 |
| Prototype Methods | 3 | 3 |
| **Total** | **10** | **10** |

## Static Methods (Promise.xxx)

| Method | Status | Description |
|--------|--------|-------------|
| `Promise.resolve(value)` | Implemented | Returns resolved promise |
| `Promise.reject(reason)` | Implemented | Returns rejected promise |
| `Promise.all(iterable)` | Implemented | Resolves when all resolve |
| `Promise.race(iterable)` | Implemented | Settles with first settled |
| `Promise.allSettled(iterable)` | Implemented | Returns all outcomes (ES2020) |
| `Promise.any(iterable)` | Implemented | Resolves with first fulfilled (ES2021) |
| `Promise.withResolvers()` | Implemented | Returns {promise, resolve, reject} (ES2024) |
| `Promise[Symbol.species]` | Implemented | Returns constructor |

## Prototype Methods

| Method | Status | Description |
|--------|--------|-------------|
| `then(onFulfilled, onRejected)` | Implemented | Chains handlers |
| `catch(onRejected)` | Implemented | Handles rejections |
| `finally(onFinally)` | Implemented | Cleanup handler (ES2018) |

## Constructor

```javascript
new Promise((resolve, reject) => {
    // Executor function called synchronously
    resolve(value);  // Fulfill promise
    reject(reason);  // Reject promise
});
```

## Combinators

### Promise.all
```javascript
Promise.all([p1, p2, p3])
    .then(([r1, r2, r3]) => { /* all resolved */ })
    .catch(error => { /* first rejection */ });
```

### Promise.race
```javascript
Promise.race([p1, p2])
    .then(first => { /* first to settle (resolve) */ })
    .catch(first => { /* first to settle (reject) */ });
```

### Promise.allSettled
```javascript
Promise.allSettled([p1, p2]).then(results => {
    // results = [
    //   { status: "fulfilled", value: v1 },
    //   { status: "rejected", reason: e2 }
    // ]
});
```

### Promise.any
```javascript
Promise.any([p1, p2])
    .then(first => { /* first fulfillment */ })
    .catch(aggregateError => {
        // All rejected - AggregateError with all reasons
    });
```

### Promise.withResolvers (ES2024)
```javascript
const { promise, resolve, reject } = Promise.withResolvers();
// Use resolve/reject externally
setTimeout(() => resolve(42), 1000);
```

## Implementation Notes

### Microtask Queue
Promise callbacks are scheduled on the microtask queue, not the main event loop.

### Species Support
Derived promise classes can customize the constructor used via `Symbol.species`.

### Same-Constructor Optimization
`Promise.resolve()` returns the same promise if it's already a Promise with matching constructor.

## Files

| File | Purpose |
|------|---------|
| `StdLib/Promise/PromiseConstructor.cs` | Constructor and static methods |
| `StdLib/Promise/PromisePrototype.cs` | Prototype methods |
| `StdLib/Promise/PromiseHelper.cs` | Internal helpers |
| `JsTypes/JsPromise.cs` | Core promise implementation |

## See Also

- [[Promise-and-Microtasks]] - Microtask queue details
- [[Generators-and-Async]] - Async/await integration
