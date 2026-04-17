# lib-result Wiki

Welcome to **lib-result** — a Rust-inspired `Result<T, E>` type for type-safe error handling in TypeScript and JavaScript.

## Overview

`lib-result` provides a robust `Result<T, E>` type for handling success (`Ok`) and error (`Error`) states, with a modern, method-based API for functional error handling. It is inspired by Rust's `Result` and brings similar ergonomics to TypeScript and JavaScript.

- **Type-safe error handling** with full TypeScript support
- **Functional API**: `isOk()`, `isError()`, `unwrap()`, `expect()`, `andThen()`, `map()`, `mapErr()`, `match()`, `orElse()`, `unwrapOrElse()`, `unwrapOr()`
- **Sync & async support**: `wrap`, `wrapAsync`, `wrapThrowable`, `wrapAsyncThrowable`
- **Custom error types** with `ErrFromObject`, `ErrFromText`, `ErrFromUnknown`
- **Method-based API** since v3.0.0 (no more standalone functions like `isOk(result)`)

## Quick Links

- [[Installation]]
- [[Basic-Usage]]
- [[API-Reference]]
- [[API-Details]]
- [[Examples]]
- [[FAQ]]

## Getting Started

- See [[Installation]] to add `lib-result` to your project.
- Explore [[Basic-Usage]] for a quick introduction.
- Dive into the [[API-Reference]] for details on all functions and methods.
- Check [[Examples]] for real-world usage patterns (TypeScript & JavaScript).

## What's New

### v4.0.0 (Latest)

- Renamed `pipe()` to `andThen()` for Rust-style chaining semantics
- Changed `orElse()` to Rust-style `Result` recovery
- Added `unwrapOrElse()`, `and()`, `or()`, `unwrapErr()`, `expectErr()`, `inspect()`, `inspectErr()`, `mapOr()`, and `mapOrElse()`

### v3.2.0

- Added `ErrFromUnknown` for creating error results from unknown values (perfect for catch blocks)

### v3.1.0

- Added `expect()` method for unwrapping with custom error messages
- Added `match()` method for exhaustive pattern matching
- Added `orElse()` method for providing fallback values
- Added `unwrapOr()` method for safe unwrapping with defaults

### v3.0.0

- Major update: Removed deprecated standalone functions (`isOk()`, `isErr()`, `unwrap()`)
- All functionality moved to method-based API: `result.isOk()`, `result.isError()`, `result.unwrap()`

## About

`lib-result` is actively maintained and currently at version 4.0.0. For more, see the [GitHub repository](https://github.com/AhmedOsman101/lib-result).
