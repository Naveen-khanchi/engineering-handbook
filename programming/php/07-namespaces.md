# Namespaces

## Overview

Namespaces organize PHP classes, functions, and constants and prevent naming conflicts.

## Production Example

```php
namespace App\Models;

class User
{
}
```

Another package can declare a class with the same short name in another namespace:

```php
namespace Vendor\Auth;

class User
{
}
```

Both classes can coexist because their fully qualified names differ.

## Interview Questions

- Why are namespaces used in PHP?
- How do namespaces prevent class-name conflicts?
- What is a fully qualified class name?

## Related Topics

- [Composer Autoloading](composer-autoloading.md)
