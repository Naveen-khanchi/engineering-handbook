# Magic Methods

## Overview

Magic methods are special PHP methods that begin with double underscores (`__`). PHP calls them automatically during particular language events.

## Internal Working

- `__construct()` runs when an object is created.
- `__get()` runs when inaccessible properties are read.
- `__set()` runs when inaccessible properties are written.
- `__call()` runs when an undefined or inaccessible method is called.
- `__toString()` runs when an object is converted to a string.

Laravel uses magic methods extensively in Eloquent models; attribute access such as `$user->name` is handled internally through them.

## Production Example

```php
final class User
{
    private array $attributes = [];

    public function __get(string $name): mixed
    {
        return $this->attributes[$name] ?? null;
    }

    public function __set(string $name, mixed $value): void
    {
        $this->attributes[$name] = $value;
    }
}

$user = new User();
$user->name = 'Naveen';
```

## Interview Questions

- What are magic methods in PHP?
- When are `__get()` and `__set()` called?
- How does Eloquent use magic methods?

## Related Topics

- [Object-Oriented Programming](object-oriented-programming.md)
- [Namespaces](namespaces.md)
