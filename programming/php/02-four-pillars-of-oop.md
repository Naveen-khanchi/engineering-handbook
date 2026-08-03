# Four Pillars of OOP

## Overview

The four pillars of OOP are encapsulation, abstraction, polymorphism, and inheritance.

## Internal Working

### Encapsulation

Encapsulation bundles data and methods inside a class and controls access to internal state through `private`, `protected`, and `public` access modifiers. It prevents unwanted external modification.

### Abstraction

Abstraction hides unnecessary implementation details and exposes only required functionality. Consumers need to know what an object does, not how it performs the work.

### Polymorphism

Polymorphism provides one interface with multiple implementations. Different classes can implement the same method with different behaviour.

### Inheritance

Inheritance lets a child class reuse and extend a parent class's properties and methods, which can reduce duplication.

## Production Example

```php
interface PaymentGateway
{
    public function pay(): void;
}

final class Stripe implements PaymentGateway
{
    public function pay(): void
    {
        // Stripe payment processing.
    }
}

final class Razorpay implements PaymentGateway
{
    public function pay(): void
    {
        // Razorpay payment processing.
    }
}
```

The `PaymentGateway` interface demonstrates abstraction and polymorphism: callers use `pay()` without depending on a particular payment processor.

```php
class Vehicle
{
    public function start(): void
    {
    }
}

class Car extends Vehicle
{
}
```

`Car` inherits `start()` from `Vehicle`.

## Interview Questions

- Explain the four pillars of OOP.
- Give a PHP example of polymorphism.
- When does inheritance reduce duplication, and when can it make a design harder to change?

## Related Topics

- [Object-Oriented Programming](object-oriented-programming.md)
- [Abstraction vs. Encapsulation](abstraction-vs-encapsulation.md)
- [Interfaces vs. Abstract Classes](interfaces-vs-abstract-classes.md)
