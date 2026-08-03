# Abstraction vs. Encapsulation

## Overview

Both concepts hide information, but they hide different things. Abstraction hides implementation complexity and exposes required functionality. Encapsulation hides and protects an object's internal state by controlling how data is accessed or changed.

## Internal Working

An interface such as `PaymentGateway` abstracts payment processing: callers invoke `pay()` without seeing the processing logic. A private property such as `$password` is encapsulated because it cannot be modified directly from outside the class.

## Production Example

```php
interface PaymentGateway
{
    public function pay(): void;
}

final class User
{
    private string $passwordHash;

    public function setPassword(string $password): void
    {
        $this->passwordHash = password_hash($password, PASSWORD_DEFAULT);
    }
}
```

The interface is abstraction; the private password hash and controlled setter are encapsulation.

## Interview Questions

- What is the difference between abstraction and encapsulation?
- How can an interface demonstrate abstraction?
- Why should sensitive state be private?

## Related Topics

- [Four Pillars of OOP](four-pillars-of-oop.md)
- [Interfaces vs. Abstract Classes](interfaces-vs-abstract-classes.md)
