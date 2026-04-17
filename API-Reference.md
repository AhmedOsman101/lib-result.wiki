# API Reference

## Functions

### Constructors

- `Ok<T, E extends Error = Error>(ok: T)`: Creates an `Ok` result with a success value.
- `Err<T = undefined, E extends Error = Error>(error: E)`: Creates an `ErrorState` result with an error instance.
- `ErrFromText<T>(message: string)`: Creates an `ErrorState` result from a string message.
- `ErrFromUnknown<T>(error: unknown)`: Creates an `ErrorState` result from an unknown value (perfect for catch blocks).
- `ErrFromObject<P extends KeyValue = KeyValue, T = undefined>(props: CustomErrorProps<P>)`: Creates an `ErrorState` result with a custom error object containing additional properties.

### Wrappers

- `wrap<T>(callback: () => T): Result<T, CustomError>`: Wraps a synchronous function, returning an `Ok` result for the return value or an `ErrorState` result for thrown errors.
- `wrapAsync<T>(callback: () => Promise<T>): Promise<Result<T, CustomError>>`: Wraps an asynchronous function, returning a `Promise` resolving to an `Ok` result for resolved values or an `ErrorState` result for rejected errors.
- `wrapThrowable<T, Args extends unknown[] = []>(callback: Callback<Args, T>): Callback<Args, Result<T, CustomError>>`: Wraps a function that might throw errors into a function that returns a Result type.
- `wrapAsyncThrowable<T, Args extends unknown[] = []>(callback: Callback<Args, Promise<T>>): Callback<Args, Promise<Result<T, CustomError>>>`: Wraps an async function that might throw errors into a function that returns a Promise of Result type.

### Deprecated (Removed in v3.0.0)

- ~~`unwrap<T, E extends Error>(result: Result<T, E>)`~~ _(Removed)_: Use `result.unwrap()` instead.
- ~~`isOk<T, E extends Error>(result: Result<T, E>)`~~ _(Removed)_: Use `result.isOk()` instead.
- ~~`isErr<T, E extends Error>(result: Result<T, E>)`~~ _(Removed)_: Use `result.isError()` instead.

## Result Methods

### State Checking

- `result.isOk()`: Returns `true` if the result is `Ok`. Narrows the type to `OkState<T, E>`.
- `result.isError()`: Returns `true` if the result is `ErrorState`. Narrows the type to `ErrorState<E, T>`.

### Value Extraction

- `result.unwrap()`: Returns the `Ok` value or throws the `ErrorState` error.
- `result.expect(message: string)`: Returns the `Ok` value or throws a custom error with the provided message and the original error as the cause.
- `result.unwrapErr()`: Returns the `Err` value or throws if the result is `Ok`.
- `result.expectErr(message: string)`: Returns the `Err` value or throws a custom error with the provided message if the result is `Ok`.
- `result.unwrapOr(fallback: T)`: Returns the `Ok` value if present, or the fallback value if the result is an error.
- `result.unwrapOrElse(fn)`: Returns the `Ok` value if present, or computes a fallback value from the error.

### Transformations

- `result.and(result)`: Returns the provided `Result` if the current result is `Ok`, otherwise preserves the current error.
- `result.andThen(fn)`: Chains a transformation that returns a new `Result`, short-circuiting on errors.
- `result.map(fn)`: Transforms the `Ok` value if present, preserving errors. Returns a new `Result`.
- `result.mapOr(defaultValue, fn)`: Transforms the `Ok` value into a plain value, or returns the default when `Err`.
- `result.mapOrElse(defaultFn, fn)`: Transforms either branch into a plain value.
- `result.mapErr(fn)`: Transforms the `Err` value if present, preserving the success value.
- `result.match(matchers)`: Pattern matches on the Result state, transforming both `Ok` and `Err` cases into a common type.
- `result.inspect(fn)`: Runs a side-effect for `Ok` values and returns the original result.
- `result.inspectErr(fn)`: Runs a side-effect for `Err` values and returns the original result.
- `result.or(result)`: Returns the current result if it is `Ok`, otherwise returns the provided fallback `Result`.
- `result.orElse(fn)`: Recovers from an `Err` by returning another `Result`.

---

For detailed type signatures and examples, see the [[API-Details]].
