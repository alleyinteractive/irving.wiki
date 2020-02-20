## Overview
Irving core has a caching service which caches all endpoint requests. Out of the box, this service uses Redis, and only supports the initial server side render.

## Why Cache?
By serving the initial load from a cache local to the node application, we can save ourselves a full request to the cms. This allows first-time, server-rendered requests (usually the slowest of all Irving requests to process) to load much more quickly.

### Setup
If the `REDIS_URL` environmental variable is set in your `.env` file, and the `ioredis` package is installed, caching will be enabled. In addition, you can set the `CACHE_EXPIRE` environmental variable to determine how long each entry will persist, in seconds. After setting up caching, your `.env` file might look like this:

```
REDIS_URL=192.168.50.8:6000
CACHE_EXPIRE=600
```

### VIP Go Setup

### Cache Busting
Irving's Redis cache can be busted in several ways:
- Hit the `/bust-entire-cache` endpoint to clear all of Redis
- Hit the `/bust-endpoint-cache` endpoint with a particular path as a query param to bust the cache for a particular page/request.

Coming soon,
- Send a `PURGE` request to a specific path to clear the cache for that path.
- Ability to supply the Cache-Control headers from the endpoint.