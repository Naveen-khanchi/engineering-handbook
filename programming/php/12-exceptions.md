# Exceptions

## Overview

Exceptions are objects that represent exceptional situations during application execution. They make it possible to handle failures gracefully rather than letting execution stop without controlled handling.

## Internal Working

Use `throw` to create an exception, `try` to contain risky code, and `catch` to handle an exception.

## Production Example

```php
try {
    processPayment();
} catch (Exception $exception) {
    Log::error($exception->getMessage());
}
```

An exception can be created with `throw new Exception('Payment failed');`.

## Interview Questions

- What are exceptions in PHP?
- What do `throw`, `try`, and `catch` do?
- How should an application handle a payment failure?

## Related Topics

- [Exceptions vs. Errors](exceptions-vs-errors.md)
