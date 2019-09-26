## Why Cache?

## Components API Cache
Irving Core has support for caching Component API requests. Using Redis, Irving will store the result of a given api response, and serve that response instead of performing a full request.

### Setup
If the `REDIS_URL` is set, and the `ioredis` package is installed, caching will be enabled.

### Cache Busting