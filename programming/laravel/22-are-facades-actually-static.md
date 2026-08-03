# Are Facades actually static

## Source Notes

### Facades

- No. They look like static methods, but internally they resolve objects from the Service Container and call methods on those objects.
