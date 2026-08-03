# Composer Autoloading

## Overview

Composer autoloading loads PHP classes when they are needed, avoiding manual `require` or `include` calls. Composer creates an autoloader from namespace mappings in `composer.json`, commonly using PSR-4.

## Production Example

```json
{
  "autoload": {
    "psr-4": {
      "App\\": "app/"
    }
  }
}
```

After configuring the mapping, application code can reference a class by namespace:

```php
use App\Models\User;

$user = new User();
```

No file-level `require` statement is needed for the class.

## Interview Questions

- What is Composer autoloading?
- How does PSR-4 relate namespaces to directories?
- Why is autoloading preferable to manual includes?

## Related Topics

- [Namespaces](namespaces.md)
- [Composer Install vs. Update](composer-install-vs-update.md)
