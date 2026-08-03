# Interfaces vs. Abstract Classes

## Overview

An interface defines a contract that implementing classes must follow. An abstract class can declare abstract methods and provide concrete methods with shared implementation.

## Internal Working

Use an interface when you need flexibility and multiple implementations. Use an abstract class when related classes share common functionality.

## Production Example

```php
interface PaymentGateway
{
    public function pay(): void;
}

abstract class Notification
{
    public function log(): void
    {
        // Shared logic.
    }

    abstract public function send(): void;
}
```

`Stripe`, `Razorpay`, and `PayPal` can each implement `PaymentGateway`. Related notification types can inherit shared `log()` behaviour from `Notification` while providing their own `send()` implementation.

## Interview Questions

- How does an interface differ from an abstract class?
- When would you choose an interface?
- When is an abstract class appropriate?

## Related Topics

- [Four Pillars of OOP](four-pillars-of-oop.md)
- [Dependency Injection](dependency-injection.md)
- [Traits](traits.md)
