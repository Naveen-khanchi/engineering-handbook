# Docker Cache

## Source Notes

- Docker rebuilds only changed layers.
- Example
- FROM php
- RUN apt install
- COPY .
- RUN composer install
- If only code changes,
- Docker reuses previous layers.
