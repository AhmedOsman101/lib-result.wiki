# Examples

This page demonstrates some usage patterns for `lib-result` in both TypeScript and JavaScript.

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
  .pipe(x => Ok(x.toString())); // Ok("10")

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

## More

- Explore the [test files](https://github.com/AhmedOsman101/lib-result/tree/main/tests) for real-world scenarios.
- Explore the [[API-Details]] for detailed information.
