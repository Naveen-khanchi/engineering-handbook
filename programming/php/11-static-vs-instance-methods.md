# Static vs. Instance Methods

## Overview

Static methods belong to a class and can be called without creating an object. Instance methods belong to an object and require an instance.

## Internal Working

Instance methods can access `$this`; static methods cannot because no object instance is available.

## Production Example

```php
final class Calculator
{
    public static function add(int $left, int $right): int
    {
        return $left + $right;
    }
}

final class User
{
    public function getName(): string
    {
        return 'Naveen';
    }
}

$sum = Calculator::add(1, 2);
$user = new User();
$name = $user->getName();
```

## Interview Questions

- How do static and instance methods differ?
- Why can an instance method access `$this` but a static method cannot?
- When is a static method appropriate?

## Related Topics

- [Object-Oriented Programming](object-oriented-programming.md)
