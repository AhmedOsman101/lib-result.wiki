# API Details

This page provides detailed documentation and example usage for every function and method in `lib-result`.

## Types

This section details the TypeScript types used throughout `lib-result`, distinguishing between types that are part of the public API and those used internally.

### Public Types

These types are exposed and intended for direct use when consuming the library.

#### Result

**Signature:**

```typescript
type Result<T, E extends Error = Error> = OkState<T, E> | ErrorState<E, T>;
```

The core type representing either a successful `Ok` state with a value `T` or an `Error` state with an error `E`. It's a discriminated union of `OkState` and `ErrorState`.

---

### Internal Types

These types are used internally by the library's implementation. While they are part of the type definitions, you generally won't need to interact with them directly.

#### ResultMethods

**Signature:**

```typescript
interface ResultMethods<T, E extends Error> {
  and<U>(result: Result<U, E>): Result<U, E>;
  andThen<U>(fn: (value: T) => Result<U, E>): Result<U, E>;
  isOk(): this is OkState<T, E>;
  isError(): this is ErrorState<E, T>;
  unwrap(): T;
  unwrapErr(): E;
  expect(message: string): T;
  expectErr(message: string): E;
  map<U>(fn: (value: T) => U): Result<U, E>;
  mapOr<U>(defaultValue: U, fn: (value: T) => U): U;
  mapOrElse<U>(defaultFn: (error: E) => U, fn: (value: T) => U): U;
  mapErr<U extends Error>(fn: (error: E) => U): Result<T, U>;
  match<U>(matchers: { okFn: (value: T) => U; errFn: (error?: E) => U }): U;
  inspect(fn: (value: T) => void): Result<T, E>;
  inspectErr(fn: (error: E) => void): Result<T, E>;
  or<F extends Error>(result: Result<T, F>): Result<T, F>;
  orElse<F extends Error>(fn: (error: E) => Result<T, F>): Result<T, F>;
  unwrapOrElse(fn: (error: E) => T): T;
  unwrapOr(fallback: T): T;
}
```

Defines methods for a `Result` type, providing type-safe operations for checking and extracting values. These methods are part of both `OkState` and `ErrorState`.

---

#### OkState

**Signature:**

```typescript
interface OkState<T, E extends Error = Error> extends ResultMethods<T, E> {
  ok: T;
  error: undefined;
}
```

Represents the successful state of a `Result` containing a value and no error (`undefined`). It includes all methods defined in `ResultMethods`.

---

#### ErrorState

**Signature:**

```typescript
interface ErrorState<E extends Error, T> extends ResultMethods<T, E> {
  ok: undefined;
  error: E;
}
```

Represents the error state of a `Result` containing an error of type `E` and no value (`undefined`). It includes all methods defined in `ResultMethods`.

---

#### CustomErrorProps

**Signature:**

```typescript
type CustomErrorProps<T extends OptionalKeyValue> =
  T extends undefined ? never
  : T &
      (T extends { message: string } ? {} : { message?: string }) &
      (T extends { cause: any } ? {} : { cause?: unknown });
```

Defines the shape of properties that can be added to a custom error. When `T` is `undefined`, resolves to `never`. Otherwise, it combines `T` with optional standard error properties like `message` and `cause` if they are not already present in `T`.

---

#### CustomError

**Signature:**

```typescript
type CustomError<T extends OptionalKeyValue = undefined> =
  T extends undefined ? Error : Error & CustomErrorProps<T>;
```

Represents a custom error type that extends the built-in `Error` object with additional properties defined in `CustomErrorProps<T>`. It is a conditional type that resolves to a standard `Error` if no additional properties are specified.

---

#### Callback

**Signature:**

```typescript
type Callback<Args extends unknown[], T> = (...args: Args) => T;
```

An internal generic utility type used to represent callbacks with arguments and a return type.

## Functions

### Ok

**Signature:**

```typescript
Ok<T, E extends Error = Error>(ok: T): OkState<T, E>
```

Creates an `Ok` result with a success value.

**Example:**

```typescript
import { Ok } from "lib-result";

const result = Ok(42);
console.log(result.isOk()); // true
console.log(result.ok); // 42
```

---

### Err

**Signature:**

```typescript
Err<T = undefined, E extends Error = Error>(error: E): ErrorState<E, T>
```

Creates an `ErrorState` result with an error instance. Throws `TypeError` if provided value is not an instance of `Error`.

**Example:**

```typescript
import { Err } from "lib-result";

const result = Err(new Error("Something went wrong"));
console.log(result.isError()); // true
console.log(result.error.message); // "Something went wrong"

// Usage with a custom error
class ApiError extends Error {
  constructor(
    message: string,
    public statusCode: number
  ) {
    super(message);
  }
}
const notFound = Err(new ApiError("NOT_FOUND", 404));
console.log(notFound.isError()); // true
console.log(notFound.error.statusCode); // 404
```

---

### ErrFromText

**Signature:**

```typescript
ErrFromText<T = undefined>(message: string): ErrorState<Error, T>
```

Creates an `ErrorState` result from a string message.

**Example:**

```typescript
import { ErrFromText } from "lib-result";

const result = ErrFromText("Failed");
try {
  result.unwrap();
} catch (e) {
  console.error(e.message); // "Failed"
}
```

---

### ErrFromObject

**Signature:**

```typescript
ErrFromObject<P extends KeyValue = KeyValue, T = undefined>(
  props: CustomErrorProps<P>
): ErrorState<CustomError<P>, T>;
```

Creates a failure `Result` in the `Error` state with a custom error object containing additional properties.

**Example:**

```typescript
import { ErrFromObject } from "lib-result";

const err = ErrFromObject<number, { code: number; info: string }>({
  message: "Custom error",
  code: 404,
  info: "Not Found",
});
console.log(err.isError()); // true
console.log(err.error.code); // 404
console.log(err.error.info); // "Not Found"
console.log(err.error.message); // "Custom error"

// Using cause property
try {
  // some operation
} catch (originalError) {
  const enhancedError = ErrFromObject({
    message: "Operation failed",
    cause: originalError,
    timestamp: new Date().toISOString(),
  });
  if (enhancedError.isError()) {
    console.error(enhancedError.error.message);
    console.error("Original cause:", enhancedError.error.cause);
  }
}
```

---

### ErrFromUnknown

**Signature:**

```typescript
ErrFromUnknown<T = undefined>(error: unknown): ErrorState<CustomError, T>
```

Creates a failure `Result` in the `Error` state from an `unknown` variable. This is particularly useful in catch blocks where the error type is unknown.

**Example:**

```typescript
import { ErrFromUnknown } from "lib-result";

function parseJson(json: string) {
  try {
    return Ok(JSON.parse(json));
  } catch (error) {
    return ErrFromUnknown(error);
  }
}

const valid = parseJson('{"key": "value"}');
console.log(valid.isOk()); // true

const invalid = parseJson("{invalid}");
console.log(invalid.isError()); // true
console.log(invalid.error.message); // SyntaxError message
```

---

### wrap

**Signature:**

```typescript
wrap<T>(callback: () => T): Result<T, CustomError>
```

Wraps a synchronous function, capturing its return value as an `Ok` result or any thrown error as an `Error` result.

**Example:**

```typescript
import { wrap } from "lib-result";

const result = wrap(() => JSON.parse('{ "key": "value" }')); // Successful parse
if (result.isOk()) {
  console.log(result.ok); // { key: "value" }
}

const errorResult = wrap(() => JSON.parse("{ invalid json }")); // Invalid JSON
if (errorResult.isError()) {
  console.error(errorResult.error.message); // SyntaxError: Unexpected token ...
}
```

---

### wrapAsync

**Signature:**

```typescript
wrapAsync<T>(
  callback: () => Promise<T>
): Promise<Result<T, CustomError>>;
```

Wraps an asynchronous function, capturing its resolved value as an `Ok` result or any rejected error as an `Error` result.

**Example:**

```typescript
import { wrapAsync } from "lib-result";

// Successful fetch
const result = await wrapAsync(
  fetch("https://jsonplaceholder.typicode.com/users/1")
);
if (result.isOk()) {
  console.log(result.ok.ok); // true
}

// Failed fetch (e.g., network error or invalid URL)
const errorResult = await wrapAsync(fetch("invalid-url"));
if (errorResult.isError()) {
  console.error(errorResult.error.message); // Error message
}
```

---

### wrapThrowable

**Signature:**

```typescript
wrapThrowable<T, Args extends unknown[] = []>(
  callback: Callback<Args, T>
): Callback<Args, Result<T, CustomError>>;
```

Wraps a function that might throw errors into a function that returns a Result type. This is useful for converting existing functions that throw errors into functions that return Result types.

**Example:**

```typescript
import { wrapThrowable } from "lib-result";

function divide(a: number, b: number): number {
  if (b === 0) throw new Error("Division by zero");
  return a / b;
}

const safeDivide = wrapThrowable(divide);

const result = safeDivide(10, 2); // Returns Ok({ ok: 5, error: undefined })
if (result.isOk()) {
  console.log(result.ok); // 5
}

const errorResult = safeDivide(10, 0); // Returns Err({ ok: undefined, error: Error("Division by zero") })
if (errorResult.isError()) {
  console.error(errorResult.error.message); // "Division by zero"
}
```

---

### wrapAsyncThrowable

**Signature:**

```typescript
wrapAsyncThrowable<T, Args extends unknown[] = []>(
  callback: Callback<Args, Promise<T>>
): Callback<Args, Promise<Result<T, CustomError>>>;
```

Wraps an async function that might throw errors into a function that returns a Promise of Result type. This is useful for converting existing async functions that throw errors into functions that return Result types.

**Example:**

```typescript
import { wrapAsyncThrowable } from "lib-result";

const fetchJson = wrapAsyncThrowable(async (url: string) => {
  const res = await fetch(url);
  if (!res.ok) throw new Error("Failed to fetch");
  return res.json();
});

const result = await fetchJson("https://jsonplaceholder.typicode.com/users/1");
if (result.isOk()) {
  console.log(result.ok); // JSON data
} else {
  console.error(result.error.message); // "Failed to fetch" or other error message
}

const errorResult = await fetchJson("invalid-url");
if (errorResult.isError()) {
  console.error(errorResult.error.message); // Error message from fetch or json parsing
}
```

## Result Methods

### result.isOk()

**Signature:**

```typescript
result.isOk(): this is OkState<T, E>
```

Returns `true` if the result is `Ok`. Narrows the type to `OkState<T, E>`.

**Example:**

```typescript
const result = Ok(1);
if (result.isOk()) {
  console.log(result.ok); // 1 (TypeScript knows result.ok is number, not undefined)
}
```

---

### result.isError()

**Signature:**

```typescript
result.isError(): this is ErrorState<E, T>
```

Returns `true` if the result is `ErrorState`. Narrows the type to `ErrorState<E, T>`.

**Example:**

```typescript
const result = Err(new Error("fail"));
if (result.isError()) {
  console.error(result.error.message); // "fail" (TypeScript knows result.error is Error, not undefined)
}
```

---

### result.unwrap()

**Signature:**

```typescript
result.unwrap(): T
```

Returns the `Ok` value or throws the `ErrorState` error.

**Example:**

```typescript
const result = Ok(42);
console.log(result.unwrap()); // 42

const errorResult = ErrFromText("fail");
try {
  errorResult.unwrap();
} catch (e) {
  console.error(e.message); // "fail"
}
```

---

### result.expect(message)

**Signature:**

```typescript
result.expect(message: string): T
```

Extracts the success value from an `OkState<T>` result. If the result is an `ErrorState<E>`, it throws a `CustomError` with the provided message, and the original error from `ErrorState<E>` is passed as the `cause` property.

**Example:**

```typescript
import { type CustomError, Ok, Err } from "lib-result";

const result = Ok(42);
console.log(result.expect("This should not throw")); // 42

const errorResult = Err(new Error("Original error"));
try {
  errorResult.expect("Failed to get value");
} catch (e) {
  const customError = e as CustomError<{ cause: Error }>;
  console.error(customError.message); // "Failed to get value"
  console.error((customError.cause as Error).message); // "Original error"
}
```

---

### result.expectErr(message)

**Signature:**

```typescript
result.expectErr(message: string): E
```

Extracts the error value from an `Err` result. If the result is `Ok`, it throws a custom error with the provided message.

**Example:**

```typescript
import { Err, Ok } from "lib-result";

const error = Err(new Error("Original error"));
console.log(error.expectErr("Expected an error").message); // "Original error"

try {
  Ok(42).expectErr("Expected error result");
} catch (e) {
  console.error((e as Error).message); // "Expected error result"
}
```

---

### result.and(result)

**Signature:**

```typescript
result.and<U>(result: Result<U, E>): Result<U, E>
```

Returns the provided `Result` if the current result is `Ok`, otherwise preserves the current error.

**Example:**

```typescript
import { Err, Ok } from "lib-result";

const okResult = Ok(1).and(Ok("done"));
console.log(okResult.ok); // "done"

const errorResult = Err<string>(new Error("Failed")).and(Ok("done"));
console.log(errorResult.error.message); // "Failed"
```

---

### result.map(fn)

**Signature:**

```typescript
result.map<U>(fn: (value: T) => U): Result<U, E>
```

Transforms `Ok` value if present, preserving errors. The transformation function can throw, and any thrown error will be caught and converted to an `ErrorState`.

**Example:**

```typescript
const result = Ok(5).map(x => x * 2);
console.log(result.ok); // 10

// map handles errors in the transformation
const failedResult = Ok(5)
  .map(x => `value is ${x}`)
  .map(x => JSON.parse(x)); // JSON.parse would throw
console.log(failedResult.isError()); // true
console.log(failedResult.error?.message); // "Unexpected token..."
```

---

### result.inspect(fn)

**Signature:**

```typescript
result.inspect(fn: (value: T) => void): Result<T, E>
```

Runs a side-effect function on the success value when the result is `Ok`. The original result is returned unchanged.

**Example:**

```typescript
import { Err, Ok } from "lib-result";

Ok(42)
  .inspect(value => console.log("value:", value))
  .map(value => value + 1);

Err<number>(new Error("Failed")).inspect(value => {
  console.log(value); // never runs
});
```

---

### result.inspectErr(fn)

**Signature:**

```typescript
result.inspectErr(fn: (error: E) => void): Result<T, E>
```

Runs a side-effect function on the error value when the result is `Err`. The original result is returned unchanged.

**Example:**

```typescript
import { Err, Ok } from "lib-result";

Err(new Error("Failed")).inspectErr(error => {
  console.error(error.message); // "Failed"
});

Ok(42).inspectErr(error => {
  console.error(error.message); // never runs
});
```

---

### result.andThen(fn)

**Signature:**

```typescript
result.andThen<U>(fn: (value: T) => Result<U, E>): Result<U, E>
```

Chains a transformation that returns a new `Result`, short-circuiting on errors. The transformation function can throw, and any thrown error will be caught and converted to an `ErrorState`.

**Example:**

```typescript
const result = Ok(5)
  .andThen(x => Ok(x * 2))
  .andThen(x => Ok(x.toString()));
console.log(result.ok); // "10"

// andThen short-circuits on first error
const failedResult = Ok(5)
  .andThen(x => Ok(`value is ${x}`))
  .andThen(x => Ok(JSON.parse(x))); // JSON.parse would throw
console.log(failedResult.isError()); // true

// andThen preserves existing errors
const errorResult = Err(new Error("Initial error")).andThen(x => Ok(x * 2)); // This function is never called
console.log(errorResult.error.message); // "Initial error"
```

---

### result.match(matchers)

**Signature:**

```typescript
result.match<U>(matchers: {
  okFn: (value: T) => U;
  errFn: ((error: E) => U) | (() => U);
}): U
```

Pattern matches on the Result state, transforming both `Ok` and `Err` cases into a common type. Both functions must return the same type `U`.

**Example:**

```typescript
import { Ok, Err } from "lib-result";

const okResult = Ok(42);
const messageOk = okResult.match({
  okFn: value => `Success: ${value * 2}`,
  errFn: error => `Error: ${error.message}`,
});
console.log(messageOk); // "Success: 84"

const errorResult = Err(new Error("Something went wrong"));
const messageError = errorResult.match({
  okFn: value => `Success: ${value}`,
  errFn: error => `Error: ${error.message.toUpperCase()}`,
});
console.log(messageError); // "Error: SOMETHING WENT WRONG"

// errFn can also handle no error parameter
const result = Ok(100);
const display = result.match({
  okFn: value => value,
  errFn: () => 0,
});
console.log(display); // 100
```

---

### result.mapOr(defaultValue, fn)

**Signature:**

```typescript
result.mapOr<U>(defaultValue: U, fn: (value: T) => U): U
```

Transforms the `Ok` value into a plain value, or returns the provided default when the result is `Err`.

**Example:**

```typescript
import { Err, Ok } from "lib-result";

console.log(Ok(5).mapOr(0, value => value * 2)); // 10
console.log(Err<number>(new Error("Failed")).mapOr(0, value => value * 2)); // 0
```

---

### result.mapOrElse(defaultFn, fn)

**Signature:**

```typescript
result.mapOrElse<U>(defaultFn: (error: E) => U, fn: (value: T) => U): U
```

Transforms either branch of the result into a plain value.

**Example:**

```typescript
import { Err, Ok } from "lib-result";

const okValue = Ok(5).mapOrElse(
  error => error.message.length,
  value => value * 2
);
console.log(okValue); // 10

const errorValue = Err<number>(new Error("Failed")).mapOrElse(
  error => error.message.length,
  value => value * 2
);
console.log(errorValue); // 6
```

---

### result.mapErr(fn)

**Signature:**

```typescript
result.mapErr<U extends Error>(fn: (error: E) => U): Result<T, U>
```

Transforms the error value of a `Result`, preserving the success value when the result is `Ok`.

**Example:**

```typescript
import { Err, Ok } from "lib-result";

class AppError extends Error {
  constructor(
    message: string,
    public readonly code: number
  ) {
    super(message);
  }
}

const mappedError = Err(new Error("boom")).mapErr(
  error => new AppError(error.message, 500)
);
console.log(mappedError.error.code); // 500

const unchangedOk = Ok(42).mapErr(error => new AppError(error.message, 500));
console.log(unchangedOk.ok); // 42
```

---

### result.or(result)

**Signature:**

```typescript
result.or<F extends Error>(result: Result<T, F>): Result<T, F>
```

Returns the current result if it is `Ok`, otherwise returns the provided fallback `Result`.

**Example:**

```typescript
import { Err, Ok } from "lib-result";

const okResult = Ok(42).or(Ok(0));
console.log(okResult.ok); // 42

const fallback = Err<number>(new Error("Failed")).or(Ok(0));
console.log(fallback.ok); // 0
```

---

### result.orElse(fn)

**Signature:**

```typescript
result.orElse<F extends Error>(fn: (error: E) => Result<T, F>): Result<T, F>
```

Returns the current result if it is `Ok`, or calls the provided function with the error to recover with another `Result`.

**Example:**

```typescript
import { Ok, Err } from "lib-result";

const okResult = Ok(42);
const valueOk = okResult.orElse(() => Ok(0));
console.log(valueOk.ok); // 42

const errorResult = Err<number>(new Error("Failed"));
const fallbackValue = errorResult.orElse(e => {
  console.error("Recovering due to:", e.message);
  return Ok(0);
});
// Logs: "Recovering due to: Failed"
console.log(fallbackValue.ok); // 0
```

---

### result.unwrapErr()

**Signature:**

```typescript
result.unwrapErr(): E
```

Extracts the error from an `Err` result. Throws when called on an `Ok` result.

**Example:**

```typescript
import { Err, Ok } from "lib-result";

const error = Err(new Error("Failed")).unwrapErr();
console.log(error.message); // "Failed"

try {
  Ok(42).unwrapErr();
} catch (e) {
  console.error((e as Error).message);
}
```

---

### result.unwrapOrElse(fn)

**Signature:**

```typescript
result.unwrapOrElse(fn: (error: E) => T): T
```

Returns the success value if Result is `Ok`, or computes a fallback value from the current error.

**Example:**

```typescript
import { Ok, Err } from "lib-result";

const okResult = Ok(42);
console.log(okResult.unwrapOrElse(() => 0)); // 42

const errorResult = Err<number>(new Error("Failed"));
const fallbackValue = errorResult.unwrapOrElse(e => {
  console.error("Using fallback due to:", e.message);
  return 0;
});
console.log(fallbackValue); // 0
```

---

### result.unwrapOr(fallback)

**Signature:**

```typescript
result.unwrapOr(fallback: T): T
```

Returns the success value if Result is `Ok`, or the fallback value if it's `Err`.

**Example:**

```typescript
import { Ok, Err } from "lib-result";

const okResult = Ok(100);
const valueUnwrapOk = okResult.unwrapOr(0);
console.log(valueUnwrapOk); // 100

const errorResult = Err(new Error("Cannot process"));
const valueUnwrapError = errorResult.unwrapOr(0);
console.log(valueUnwrapError); // 0
```

## Version History

### v4.0.0

- Renamed `pipe()` to `andThen()`
- Changed `orElse()` from value fallback to `Result` recovery
- Added `unwrapOrElse()` and additional Rust-style helper methods

### v3.2.0

- Added `ErrFromUnknown()` function for handling unknown errors from catch blocks

### v3.1.0

- Added `expect()` method for unwrapping with custom error messages
- Added `match()` method for exhaustive pattern matching
- Added `orElse()` method for providing computed fallback values
- Added `unwrapOr()` method for safe unwrapping with default values

### v3.0.0

- **Breaking Change**: Removed deprecated standalone functions (`isOk`, `isErr`, `unwrap`)
- All functionality moved to method-based API (`result.isOk()`, `result.isError()`, `result.unwrap()`)
