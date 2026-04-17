# Basic Usage

`lib-result` provides a simple and type-safe way to handle errors and results in both TypeScript and JavaScript.

## TypeScript Example

```typescript
import { Err, Ok, type Result } from "lib-result";

class DivisionError extends Error {}

function divide(a: number, b: number): Result<number, DivisionError> {
  if (b === 0) {
    return Err(new DivisionError("Cannot Divide By Zero"));
  }
  return Ok(a / b);
}

const result = divide(6, 2);
if (result.isOk()) {
  console.log(result.ok); // 3
} else {
  console.error(result.error.message);
}
```

## JavaScript Example

```javascript
import { Err, Ok } from "lib-result";

class DivisionError extends Error {}

function divide(a, b) {
  if (b === 0) {
    return Err(new DivisionError("Cannot Divide By Zero"));
  }
  return Ok(a / b);
}

const result = divide(6, 2);
if (result.isOk()) {
  console.log(result.ok); // 3
} else {
  console.error(result.error.message);
}
```

## Basic Result Operations

### Checking Result State

```typescript
import { Ok } from "lib-result";

const result = Ok(42);

// Check if result is Ok
if (result.isOk()) {
  console.log("Got value:", result.ok); // "Got value: 42"
}

// Check if result is an error
if (result.isError()) {
  console.log("Got error:", result.error);
} else {
  console.log("No error!");
}
```

### Extracting Values

```typescript
import { Err, Ok } from "lib-result";

const okResult = Ok(100);

// Unwrap (throws if error)
const value = okResult.unwrap(); // 100

// Safe unwrap with fallback
const safeValue = okResult.unwrapOr(0); // 100

// With error result
const errorResult = Err(new Error("Failed"));

// unwrapOr provides fallback
const fallback = errorResult.unwrapOr(0); // 0

// unwrapOrElse provides computed fallback
const computedFallback = errorResult.unwrapOrElse(err => {
  console.error("Using fallback due to:", err.message);
  return -1;
}); // -1

// orElse recovers with another Result
const recovered = errorResult.orElse(err => {
  console.error("Recovering from:", err.message);
  return Ok(0);
});
```

### Using expect() for Better Error Messages

```typescript
import { Err, Ok } from "lib-result";

const result = Err(new Error("Network timeout"));

try {
  result.expect("Failed to fetch user data");
} catch (e: any) {
  console.error(e.message); // "Failed to fetch user data"
  console.error("Cause:", e.cause.message); // "Network timeout"
}
```

### Pattern Matching with match()

```typescript
import { Err, Ok } from "lib-result";

const result = Ok(42);

const message = result.match({
  okFn: value => `Success: ${value}`,
  errFn: error => `Error: ${error.message}`,
});
console.log(message); // "Success: 42"
```

## Handling Unknown Errors

```typescript
import { ErrFromUnknown, Ok } from "lib-result";

function parseJson(json: string) {
  try {
    return Ok(JSON.parse(json));
  } catch (error) {
    return ErrFromUnknown(error); // Converts unknown to proper Error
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

## More Examples

- See [[Examples]] for more usage examples, including async, mapping, and chaining.
- Explore [[API-Details]] for detailed information.
- Check [[FAQ]] for common questions.
