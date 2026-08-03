# Composer Install vs. Update

## Overview

`composer install` installs dependencies exactly according to `composer.lock`. It is used for production deployments and setting up an existing project.

`composer update` resolves dependencies according to `composer.json` and updates `composer.lock`. It is used when updating packages or upgrading versions.

## Production Example

Use `composer install` in CI and deployment environments to reproduce the locked dependency set. Run `composer update` deliberately during dependency maintenance, review the changed lockfile, and test the application before deployment.

## Interview Questions

- What is the difference between `composer install` and `composer update`?
- Which command should a production deployment use, and why?
- Which files are read or changed by each command?

## Related Topics

- [Composer Autoloading](composer-autoloading.md)
