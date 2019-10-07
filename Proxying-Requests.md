Irving comes with the [HTTP Proxy Middleware NPM package](https://www.npmjs.com/package/http-proxy-middleware) already included. This middleware can be used in [server/index.js](https://github.com/thriveglobal/thrive-global-irving/blob/production/server/index.js) to proxy requests. This is especially helpful for situations where you need to serve content directly from your CMS or other source.

# Example Implementation

In [server/index.js](https://github.com/thriveglobal/thrive-global-irving/blob/production/server/index.js), require the middleware.

`const proxy = require('http-proxy-middleware');`

Setup a reusable proxy,
```
const passthrough = proxy({
  changeOrigin: true,
  followRedirects: true,
  secure: true,
  target: https://yoursite.com,
});
```

Use the proxy for specific paths,

`app.use('/feed/', passthrough);`


## Putting it all together in server/index.js

```const http = require('http');
const https = require('https');
const express = require('express');
const proxy = require('http-proxy-middleware');
const { rootUrl } = require('../config/paths');

const {
  PORT = 3001,
  API_ROOT_URL,
  NODE_ENV,
  HTTPS_KEY_PATH,
  HTTPS_CERT_PATH,
} = process.env;
const app = express();

app.set('views', 'server/views');
app.set('view engine', 'ejs');

// Set up a reusable proxy for responses that should be served directly.
const passthrough = proxy({
  changeOrigin: true,
  followRedirects: true,
  secure: true,
  target: yoursite.com
});

 // Proxy RSS feed path
app.use('/feed/', passthrough);

// Proxy by file type
app.use('*.xml', passthrough);

// Proxy AMP urls
app.use('*/amp/', passthrough);
```