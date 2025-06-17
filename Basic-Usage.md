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

## More Examples

- See [Examples](./Examples.md) for advanced usage, including async, mapping, and chaining.
- For more, check the test files ([TypeScript](../tests/result.test.ts), [JavaScript](../tests/result.test.js)).
