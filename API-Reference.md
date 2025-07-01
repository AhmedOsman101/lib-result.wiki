# API Reference

## Functions

- `Ok<T, E extends Error = Error>(ok: T)`: Creates an `Ok` result with a success value.
- `Err<E extends Error, T>(error: E)`: Creates an `ErrorState` result with an error instance.
- `ErrFromText<T>(message: string)`: Creates an `ErrorState` result from a string message.
- `ErrFromUnknown<T>(error: unknown)`: Creates an `ErrorState` result from an unknown value.
- `ErrFromObject<P extends KeyValue = KeyValue, T = undefined>(props: CustomErrorProps<P>)`: Creates an `ErrorState` result with a custom error object containing additional properties.
- `wrap<T>(callback: () => T): Result<T, CustomError>`: Wraps a synchronous function, returning an `Ok` result for the return value or an `ErrorState` result for thrown errors.
- `wrapAsync<T>(callback: () => Promise<T>): Promise<Result<T, CustomError>>`: Wraps an asynchronous function, returning a `Promise` resolving to an `Ok` result for resolved values or an `ErrorState` result for rejected errors.
- `wrapThrowable<T, Args extends unknown[] = []>(callback: Callback<Args, T>): Callback<Args, Result<T, CustomError>>`: Wraps a function that might throw errors into a function that returns a Result type.
- `wrapAsyncThrowable<T, Args extends unknown[] = []>(callback: Callback<Args, Promise<T>>): Callback<Args, Promise<Result<T, CustomError>>>`: Wraps an async function that might throw errors into a function that returns a Promise of Result type.
- ~~`unwrap<T, E extends Error>(result: Result<T, E>)` _(Deprecated)_: Extracts the `Ok` value or throws the `ErrorState` error. Use `result.unwrap()` instead.~~
- ~~`isOk<T, E extends Error>(result: Result<T, E>)` _(Deprecated)_: Checks if the result is `Ok`. Use `result.isOk()` instead.~~
- ~~`isErr<T, E extends Error>(result: Result<T, E>)` _(Deprecated)_: Checks if the result is `Err`. Use `result.isError()` instead.~~

## Result Methods

- `result.isOk()`: Returns `true` if the result is `Ok`.
- `result.isError()`: Returns `true` if the result is `ErrorState`.
- `result.unwrap()`: Returns the `Ok` value or throws the `ErrorState` error.
- `result.map(fn)`: Transforms the `Ok` value if present, preserving errors.
- `result.pipe(fn)`: Chains a transformation that returns a new `Result`, short-circuiting on errors.

---

For detailed type signatures and more, see the [[API-Details]].
