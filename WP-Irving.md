[WP-Irving is the companion WordPress plugin](https://github.com/alleyinteractive/wp-irving/) to Core Irving that makes extending and using WordPress as an Irving CMS easy.

# API
When enabled, WP-Irving registers a new endpoint namespace at `example.com/wp-json/irving/v1`

## Components Endpoint

The [components endpoint](https://github.com/alleyinteractive/wp-irving/blob/production/inc/endpoints/class-components-endpoint.php) is automatically setup and ready for you. It will return the default response out of the box, and is easily extendable with a number of filters.

# Components
New components can easily be created by extending the [`\WP_Irving\Component\Component`](https://github.com/alleyinteractive/wp-irving/blob/production/inc/components/class-component.php) class. This class will ensure that output always matches the correct shape needed for Irving to render it. Additionally, there's a number of helper functions to help you modify and construct components.