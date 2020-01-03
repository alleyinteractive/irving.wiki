Irving comes with the [HTTP Proxy Middleware NPM package](https://www.npmjs.com/package/http-proxy-middleware) already included. Passthrough proxies can be easily configured using the `passthroughProxy` configuration key in your `irving.config.server.js`.

# Example Implementation
Set up the `proxyPassthrough` key in your `irving.config.server.js`. The value should be a function returning an array of your proxies. Below is an example of how you might allow wordpress to handle RSS feed requests, any request for a `.xml` file, and all Google AMP pages.
```javascript
module.exports = {
  proxyPassthrough: () => ([
    '/feed/',
    '*.xml',
    '*/amp/',
  ]),
};
```

## Include an `API_ORIGIN` environmental variable if necessary
By default, Irving will use the configured `API_ROOT_URL` as the root of all passthrough proxies. However, if you need all proxies to use a different root, we've provided an `API_ORIGIN` environmental variable for that purpose. For example, you might have:
```
API_ROOT_URL=https://my-content.com/wp-json/irving/v1/
API_ORIGIN=https://my-content.com/
```
This would point passthrough proxies to `https://my-content.com/`.
