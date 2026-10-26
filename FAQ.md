# FAQ

## What is `lib-result`?

A Rust-inspired `Result<T, E>` type for type-safe error handling in TypeScript and JavaScript, providing a functional API for working with success and error states.

## How do I check if a result is Ok or Error?

Use the method-based API (introduced in v3.0.0):

```typescript
if (result.isOk()) {
  console.log(result.ok); // safe to access
}
if (result.isError()) {
  console.error(result.error.message); // safe to access
}
```

**Note:** In versions before v3.0.0, standalone functions like `isOk(result)` and `isErr(result)` were available, but these have been removed in favor of the more intuitive method-based API.

## How do I extract the value or error?

- Use `result.ok` for the value (if Ok), or `result.error` for the error (if Error).
- Use `result.unwrap()` to get the `ok` value or throw if Error.
- Use `result.unwrapOr(defaultValue)` to safely get the value with a fallback.
- Use `result.unwrapOrElse(fn)` to provide a computed fallback value.
- Use `result.orElse(fn)` to recover with another `Result`.

## Can I use this with async code?

Yes! Use `wrapAsync` to wrap async functions and get a `Result`. You can also use `wrapAsyncThrowable` to convert async functions that throw into functions that return Results.

## What's the difference between `unwrap()`, `unwrapOr()`, `unwrapOrElse()`, and `orElse()`?

- `unwrap()`: Returns the value if Ok, throws the error if Err. Use when you're certain the result won't fail.
- `unwrapOr(default)`: Returns the value if Ok, or the provided default value if Err. Use for simple fallback values.
- `unwrapOrElse(fn)`: Returns the value if Ok, or calls the function to compute a fallback value if Err. Use for computed fallback values.
- `orElse(fn)`: Returns the current `Ok` result unchanged, or calls the function to recover from an `Err` with another `Result`.

## How does `match()` work?

`match()` allows you to handle both Ok and Err cases in a single expression, returning a common type:

```typescript
const message = result.match({
  okFn: value => `Success: ${value}`,
  errFn: error => `Error: ${error.message}`,
});
```

Both branches must return the same type.

## When should I use `expect()` vs `unwrap()`?

- `unwrap()`: Throws the original error if the result is an Error.
- `expect("Custom message")`: Throws a custom error with your message, preserving the original error as the `cause` property. Use this when you want to provide more context about where and why an error occurred.

## How do I handle unknown errors in catch blocks?

Use `ErrFromUnknown()` which intelligently converts unknown values to proper Error instances:

```typescript
try {
  // some code
} catch (error) {
  return ErrFromUnknown(error); // Creates a proper Result from unknown
}
```

## How do I create custom errors with additional properties?

Define a custom `Error` subclass and pass an instance to `Err()`:

```typescript
class UserError extends Error {
  constructor(
    message: string,
    public readonly code: number,
    public readonly userId: number
  ) {
    super(message);
    this.name = "UserError";
  }
}

const err: Result<never, UserError> = Err(
  new UserError("User not found", 404, 123)
);

if (err.isError()) {
  console.log(err.error.code); // 404
  console.log(err.error.userId); // 123
}
```

This gives you `instanceof UserError` checks and clean type narrowing. `ErrFromObject` was removed because its inline-type inference (`Error & { ... }`) was noisy in editors.

## Are the standalone functions (`isOk`, `isErr`, `unwrap`) still available?

No, they were removed in v3.0.0. Use the method-based API instead:

- ~~`isOk(result)`~~ -> `result.isOk()`
- ~~`isErr(result)`~~ -> `result.isError()`
- ~~`unwrap(result)`~~ -> `result.unwrap()`

## How do I wrap functions that throw errors?

Use `wrapThrowable` for synchronous functions or `wrapAsyncThrowable` for async functions:

```typescript
const safeDivide = wrapThrowable((a: number, b: number) => {
  if (b === 0) throw new Error("Division by zero");
  return a / b;
});

const result = safeDivide(10, 0);
// Returns: Err({ ok: undefined, error: Error("Division by zero") })
```

## Can I chain operations that might fail?

Yes, use `andThen()` to chain operations that return Results. The chain short-circuits on the first error:

```typescript
const result = Ok(5)
  .andThen(x => divide(x, 2))
  .andThen(x => Ok(x.toString()));

if (result.isError()) {
  // Error from any step in the chain
  console.error(result.error.message);
}
```

## What's the difference between `map()` and `andThen()`?

- `map(fn)`: Transforms the value with a function that returns a regular value. The function can throw, which will be caught.
- `andThen(fn)`: Chains a transformation that returns a Result. Use this when the transformation itself can fail and you want to maintain the Result pattern.

```typescript
// map: transformation cannot fail (or throws are caught)
Ok(5).map(x => x * 2); // Ok(10)

// andThen: transformation returns a Result
Ok(5).andThen(x => divide(x, 2)); // Could be Ok or Err
```

## Where can I find more examples?

- See the [[Basic-Usage]] page for simple getting-started examples.
- See [[Examples]] for advanced usage, including async, mapping, and chaining.
- Explore the [test files](https://github.com/AhmedOsman101/lib-result/tree/main/tests) for real-world scenarios.

## Is this library production-ready?

Yes! `lib-result` is actively maintained, well-tested, and currently at version 4.0.0. See the [GitHub repository](https://github.com/AhmedOsman101/lib-result) for more details.

## Does this work with JavaScript?

Yes! While TypeScript provides the best experience with full type safety, the library works perfectly with JavaScript too. You just won't get the compile-time type checking.

## How do I migrate from v2.x to v3.x?

The main change is moving from standalone functions to methods:

- Replace `isOk(result)` with `result.isOk()`
- Replace `isErr(result)` with `result.isError()`
- Replace `unwrap(result)` with `result.unwrap()`

The Result type and constructor functions (Ok, Err, etc.) remain the same.
