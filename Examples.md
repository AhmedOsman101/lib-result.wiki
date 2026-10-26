# Examples

This page demonstrates usage patterns for `lib-result` in both TypeScript and JavaScript.

## Synchronous Error Handling

```javascript
import { wrap } from "lib-result";

const result = wrap(() => JSON.parse("{ invalid json }"));
if (result.isError()) {
  console.error(result.error.message); // Unexpected token ...
}
```

## Asynchronous Error Handling

```javascript
import { wrapAsync } from "lib-result";

const asyncResult = await wrapAsync(() =>
  fetch("https://jsonplaceholder.typicode.com/users/1")
);
if (asyncResult.isOk()) {
  console.log(asyncResult.ok.status); // 200
}
```

## Mapping and Chaining

```javascript
import { Ok } from "lib-result";

const result = Ok(5)
  .map(x => x * 2) // Ok(10)
  .andThen(x => Ok(x.toString())); // Ok("10")

if (result.isOk()) {
  console.log(result.ok); // "10"
}
```

## Custom Error Types

```typescript
import { Err, Ok, type Result } from "lib-result";

class MyError extends Error {
  code: number;
  constructor(message: string, code: number) {
    super(message);
    this.code = code;
  }
}

function mightFail(flag: boolean): Result<string, MyError> {
  if (!flag) return Err(new MyError("Failed!", 123));
  return Ok("Success");
}

const res = mightFail(false);
if (res.isError()) {
  console.error(res.error.message, res.error.code); // "Failed!", 123
}
```

## Using ErrFromUnknown for Catch Blocks

```typescript
import { ErrFromUnknown, type Result } from "lib-result";

function parseJson(json: string): Result<unknown> {
  try {
    return Ok(JSON.parse(json));
  } catch (error) {
    return ErrFromUnknown(error);
  }
}

const valid = parseJson('{"key": "value"}');
if (valid.isOk()) {
  console.log(valid.ok); // { key: "value" }
}

const invalid = parseJson("{invalid}");
if (invalid.isError()) {
  console.error(invalid.error.message); // SyntaxError message
}
```

## Using expect() for Custom Error Messages

```typescript
import { Err, Ok } from "lib-result";

const result = Err(new Error("Network timeout"));

try {
  result.expect("Failed to fetch user data");
} catch (e: any) {
  console.error(e.message); // "Failed to fetch user data"
  console.error(e.cause.message); // "Network timeout"
}
```

## Using match() for Pattern Matching

```typescript
import { Err, Ok } from "lib-result";

const result = Ok(42);

const message = result.match({
  okFn: value => `Success! Value is ${value * 2}`,
  errFn: error => `Error occurred: ${error.message}`,
});
console.log(message); // "Success! Value is 84"

const errorResult = Err(new Error("Something went wrong"));
const errorMessage = errorResult.match({
  okFn: value => `Got value: ${value}`,
  errFn: error => `Failed: ${error.message}`,
});
console.log(errorMessage); // "Failed: Something went wrong"
```

## Using unwrapOrElse() for Fallback Values

```typescript
import { Err, Ok } from "lib-result";

const okResult = Ok(42);
const valueOk = okResult.unwrapOrElse(e => {
  console.error("Using fallback due to:", e.message);
  return 0;
});
console.log(valueOk); // 42 (fallback function not called)

const errorResult = Err(new Error("Cannot process"));
const valueError = errorResult.unwrapOrElse(e => {
  console.error("Using fallback due to:", e.message);
  return 0;
});
// Logs: "Using fallback due to: Cannot process"
console.log(valueError); // 0
```

## Using orElse() for Result Recovery

```typescript
import { Err, Ok } from "lib-result";

const okResult = Ok(42);
const stillOk = okResult.orElse(() => Ok(0));
console.log(stillOk.ok); // 42

const errorResult = Err<number>(new Error("Cannot process"));
const recovered = errorResult.orElse(error => {
  console.error("Recovering from:", error.message);
  return Ok(0);
});

console.log(recovered.ok); // 0
```

## Using unwrapOr() for Safe Defaults

```typescript
import { Err, Ok } from "lib-result";

const okResult = Ok(100);
const valueUnwrapOk = okResult.unwrapOr(0);
console.log(valueUnwrapOk); // 100

const errorResult = Err(new Error("Cannot process"));
const valueUnwrapError = errorResult.unwrapOr(0);
console.log(valueUnwrapError); // 0
```

## Real-World Example: API Client

```typescript
import { Err, Ok, type Result, wrapAsync } from "lib-result";

type User = { id: number; name: string; email: string };

class ApiError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly statusCode?: number,
    public readonly cause?: unknown
  ) {
    super(message);
    this.name = "ApiError";
  }
}

async function fetchUser(id: number): Promise<Result<User, ApiError>> {
  const response = await wrapAsync(() =>
    fetch(`https://api.example.com/users/${id}`)
  );

  if (response.isError()) {
    return Err(
      new ApiError(
        "Network request failed",
        "NETWORK_ERROR",
        undefined,
        response.error
      )
    );
  }

  const res = response.ok;

  if (!res.ok) {
    return Err(new ApiError(`User not found`, "NOT_FOUND", res.status));
  }

  return Ok(await res.json());
}

// Usage
const user = await fetchUser(1);
if (user.isOk()) {
  console.log(`User: ${user.ok.name} (${user.ok.email})`);
} else {
  console.error(`Error: ${user.error.message}`);
  console.error(`Code: ${user.error.code}`);
}
```

## Converting Throwing Functions to Result-Returning Functions

```typescript
import { wrapThrowable } from "lib-result";

function parseInteger(value: string): number {
  const parsed = parseInt(value, 10);
  if (isNaN(parsed)) {
    throw new Error("Invalid integer");
  }
  return parsed;
}

const safeParseInt = wrapThrowable(parseInteger);

const result1 = safeParseInt("42");
if (result1.isOk()) {
  console.log(result1.ok); // 42
}

const result2 = safeParseInt("invalid");
if (result2.isError()) {
  console.error(result2.error.message); // "Invalid integer"
}
```

## More

- Explore the [test files](https://github.com/AhmedOsman101/lib-result/tree/main/tests) for real-world scenarios.
- Explore [[API-Details]] for detailed information.
- Check [[Basic-Usage]] for simple getting-started examples.
