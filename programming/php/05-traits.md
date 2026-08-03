# Traits

## Overview

Traits are a PHP feature for code reuse. They let multiple classes include methods and properties without using inheritance.

Traits are useful when unrelated classes need shared functionality but do not have an "is-a" relationship.

## Production Example

```php
trait Logger
{
    public function log(string $message): void
    {
        // Send the message to the application's logger.
    }
}

final class User
{
    use Logger;
}
```

Laravel commonly uses traits such as `SoftDeletes`, `HasFactory`, and `Notifiable`.

## Interview Questions

- What are traits in PHP?
- When are traits a better fit than inheritance?
- Name Laravel traits you have used.

## Related Topics

- [Four Pillars of OOP](four-pillars-of-oop.md)
- [Interfaces vs. Abstract Classes](interfaces-vs-abstract-classes.md)
