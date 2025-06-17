# FAQ

## What is `lib-result`?

A Rust-inspired `Result<T, E>` type for type-safe error handling in TypeScript and JavaScript, providing a functional API for working with success and error states.

## How do I check if a result is Ok or Error?

Use the method-based API:

```typescript
if (result.isOk()) {
  console.log(result.ok); // safe to access
}
if (result.isError()) {
  console.error(result.error.message); // safe to access
}
```

## How do I extract the value or error?

- Use `result.ok` for the value (if Ok), or `result.error` for the error (if Error).
- Use `result.unwrap()` to get the `ok` value or throw if Error.

## Can I use this with async code?

Yes! Use `wrapAsync` to wrap async functions and get a `Result`.

## Are the standalone functions like `isOk` and `unwrap` deprecated?

Yes. Use the method-based API: `result.isOk()`, `result.isError()`, `result.unwrap()`.

## Where can I find more examples?

- See the [Basic Usage](./Basic-Usage.md)
- See [Examples](./Examples.md) for advanced usage, including async, mapping, and chaining.
- Check the test files: [TypeScript](../tests/result.test.ts), [JavaScript](../tests/result.test.js)

## Is this library production-ready?

Yes, and it is actively maintained. See the [GitHub repository](https://github.com/AhmedOsman101/lib-result).
