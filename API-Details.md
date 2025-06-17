# API Details

This page provides detailed documentation and example usage for every function and method in `lib-result`.

---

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
Err<E extends Error, T>(error: E): ErrorState<E, T>
```

Creates an `ErrorState` result with an error instance.

**Example:**

```typescript
import { Err } from "lib-result";
const result = Err(new Error("Something went wrong"));
console.log(result.isError()); // true
console.log(result.error.message); // "Something went wrong"

// Usage with a custom error
class ApiError extends Error {
  constructor(message: string, statusCode: number) {
    super(message);
    this.statusCode = statusCode;
  }
}
const notFound = Err(new ApiError("NOT_FOUND", 404));
console.log(result.isError()); // true
console.log(result.error.statusCode); // 404
```

---

### ErrFromText

**Signature:**

```typescript
ErrFromText<T>(message: string): ErrorState<Error, T>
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
ErrFromObject<T>(props: CustomErrorProps, message?: string): ErrorState<CustomError, T>
```

Creates an `ErrorState` result with a custom error object and message.

**Example:**

```typescript
import { ErrFromObject } from "lib-result";
const err = ErrFromObject<number>(
  { code: 404, info: "Not Found" },
  "Custom error"
);
console.log(err.isError()); // true
console.log(err.error.code); // 404
console.log(err.error.info); // "Not Found"
console.log(err.error.message); // "Custom error"
```

---

### wrap

**Signature:**

```typescript
wrap<T, E extends Error = Error>(callback: () => T): Result<T, E>
```

Wraps a synchronous function, returning an `Ok` result for the return value or an `ErrorState` result for thrown errors.

**Example:**

```typescript
import { wrap } from "lib-result";
const result = wrap(() => JSON.parse("{ invalid json }"));
if (result.isError()) {
  console.error(result.error.message); // Unexpected token ...
}
```

---

### wrapAsync

**Signature:**

```typescript
wrapAsync<T, E extends Error = Error>(callback: () => Promise<T>): Promise<Result<T, E>>
```

Wraps an asynchronous function, returning a `Promise` resolving to an `Ok` result for resolved values or an `ErrorState` result for rejected errors.

**Example:**

```typescript
import { wrapAsync } from "lib-result";
const result = await wrapAsync(() =>
  fetch("https://jsonplaceholder.typicode.com/users/1")
);
if (result.isOk()) {
  console.log(result.ok.status); // 200
}
```

---

### unwrap (Deprecated)

**Signature:**

```typescript
unwrap<T, E extends Error>(result: Result<T, E>): T
```

Extracts the `Ok` value or throws the `ErrorState` error. Prefer `result.unwrap()`.

**Example:**

```typescript
import { ErrFromText, unwrap } from "lib-result";
const result = ErrFromText("Failed");
try {
  unwrap(result);
} catch (e) {
  console.error(e.message); // "Failed"
}
```

---

### isOk (Deprecated)

**Signature:**

```typescript
isOk<T, E extends Error>(result: Result<T, E>): boolean
```

Checks if the result is `Ok`. Prefer `result.isOk()`.

**Example:**

```typescript
import { Ok, isOk } from "lib-result";
const result = Ok(1);
console.log(isOk(result)); // true
```

---

### isErr (Deprecated)

**Signature:**

```typescript
isErr<T, E extends Error>(result: Result<T, E>): boolean
```

Checks if the result is `Err`. Prefer `result.isError()`.

**Example:**

```typescript
import { Err, isErr } from "lib-result";
const result = Err(new Error("fail"));
console.log(isErr(result)); // true
```

---

## Result Methods

### result.isOk()

**Signature:**

```typescript
result.isOk(): this is OkState<T, E> // this refers to the `result` object
```

Returns `true` if the result is `Ok`.

**Example:**

```typescript
const result = Ok(1);
if (result.isOk()) {
  console.log(result.ok); // 1
}
```

---

### result.isError()

**Signature:**

```typescript
result.isError(): this is ErrorState<E, T>  // this refers to the `result` object
```

Returns `true` if the result is `ErrorState`.

**Example:**

```typescript
const result = Err(new Error("fail"));
if (result.isError()) {
  console.error(result.error.message); // "fail"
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

### result.map(fn)

**Signature:**

```typescript
result.map<U>(fn: (value: T) => U): Result<U, E>
```

Transforms the `Ok` value if present, preserving errors.

**Example:**

```typescript
const result = Ok(5).map((x) => x * 2);
console.log(result.ok); // 10

const failedResult = Ok(5)
  .map((x) => `value is ${x}`)
  .map((x) => JSON.parse(x));
console.log(result.isError()); // true
```

---

### result.pipe(fn)

**Signature:**

```typescript
result.pipe<U>(fn: (value: T) => Result<U, E>): Result<U, E>
```

Chains a transformation that returns a new `Result`, short-circuiting on errors.

**Example:**

```typescript
const result = Ok(5)
  .pipe((x) => Ok(x * 2))
  .pipe((x) => Ok(x.toString()));
console.log(result.ok); // "10"

const failedResult = Ok(5)
  .pipe((x) => Ok(`value is ${x}`)) // successfully transformed to Result<string, Error>
  .pipe((x) => Ok(JSON.parse(x))); // JSON.parse would throw an error failing the pipe
console.log(failedResult.isError()); // true
```
