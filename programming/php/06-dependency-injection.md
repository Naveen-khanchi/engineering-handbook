# Dependency Injection

## Overview

Dependency injection (DI) is a design pattern in which a class receives dependencies from outside rather than creating them internally with `new`. It reduces coupling, improves testability, and makes code easier to maintain.

## Internal Working

Creating `PaymentService` inside `OrderService` tightly couples the two classes. Constructor injection supplies the dependency instead. Laravel's service container can resolve and inject dependencies automatically.

## Production Example

```php
final class OrderService
{
    public function __construct(private PaymentService $payment)
    {
    }

    public function process(): void
    {
        // Use $this->payment.
    }
}
```

Laravel can inject a service through a constructor:

```php
public function __construct(OrderService $service)
{
}
```

## Interview Questions

- What is dependency injection?
- What problem does constructing dependencies with `new` inside a class create?
- How does Laravel's service container support DI?

## Related Topics

- [Interfaces vs. Abstract Classes](interfaces-vs-abstract-classes.md)
- [Object-Oriented Programming](object-oriented-programming.md)
