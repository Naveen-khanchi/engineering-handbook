# Exceptions vs. Errors

## Overview

Both exceptions and errors implement `Throwable`. Exceptions usually represent application-level problems that can be handled, such as payment failure or invalid input. Errors usually represent programming or runtime problems, such as an undefined method call or a type error.

## Production Example

Catch and handle expected application exceptions at an appropriate boundary, such as a request handler or job. Investigate and fix errors caused by invalid program behaviour rather than using exception handling to hide them.

## Interview Questions

- How do exceptions differ from errors in PHP?
- What interface do both implement?
- Give examples of an application exception and a programming error.

## Related Topics

- [Exceptions](exceptions.md)
