# Environment Variables
* `ROOT_URL` - The root url the app is served from. This value is required to
prevent webpack assets from 404ing when the app isn't served from the root of a
site.
* `PORT` - http port the server will serve from
* `HOSTNAME` - FQDN of the server host
* `NODE_TLS_REJECT_UNAUTHORIZED` - Only disable this when attempting to execute
http requests to development APIs with self signed certificates. Never disable
this in production.
* `REDIS_URL` - url of redis instance using `redis://` protocol.
* `CACHE_DURATION` - time in seconds redis entries will persist before being
automatically deleted, defaults to 5 minutes
* `BASIC_AUTH_USERNAME`
* `BASIC_AUTH_PASSWORD`
* `DEBUG` - https://github.com/visionmedia/debug#environment-variables
* `NEW_RELIC_APP_NAME` - Your New Relic license key.
* `NEW_RELIC_LICENSE_KEY` - The name of this application, for reporting to New Relic's servers. This value can be also be a comma-delimited list of names.
* `PROXY_URL` - URL to proxy all local development server requests through.
* `HTTPS_KEY_PATH` - Path to tls key relative to current home directory. 
* `HTTPS_CERT_PATH` - Path to tls cert relative to current home directory.
* `CONFIG_FORCE_TRAILING_SLASHES` - Redirects any server-side rendered url that is missing a trailing slash to a url that includes one and adds a trailing slash to all internal links on the client side.

#### Extra Query Params
* Any environment variable that is prefixed with `API_QUERY_PARAM_`, for example `API_QUERY_PARAM_MARKET=india`, will be mapped to a query param with the prefix stripped out and the parameter name transformed to lowercase. This will allow you to add extra query parameters to all components requests.
* Any environmental variable that is prefixed with `CONFIG_`, for example `CONFIG_FORCE_TRAILING_SLASHES`, will be included in `process.env` on the server side or `__window__.ENV` on the client side. These variables should be used as feature flags and reserved for opting in or out of specific functionality.