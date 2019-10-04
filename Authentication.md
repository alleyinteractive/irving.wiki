# Basic Authentication
Basic auth can be enabled by enabling two environment variables. They will automatically apply the Authorization header for requests to the app. This will prompt the user to enter the valid credentials to access the site.

* `BASIC_AUTH_USERNAME`
* `BASIC_AUTH_PASSWORD`

# Cookie Authentication
Component API requests pass cookies which can be used for auth.

# WordPress
See [WP-Irving documentation](https://github.com/alleyinteractive/wp-irving/wiki/Authentication) for more information.