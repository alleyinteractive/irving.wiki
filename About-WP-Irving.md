WP-Irving is the companion [WordPress plugin](https://github.com/alleyinteractive/wp-irving/) to Core Irving that makes extending and using WordPress as an Irving CMS easy.

# API
When enabled, WP-Irving creates new endpoints at example.com/wp-json/irving/v1

The [components API](https://github.com/alleyinteractive/irving/wiki/What-is-Irving#components-api) is automatically setup and ready for you.

# Components
New components can easily be created by extending the [`\WP_Irving\Component\Component`](https://github.com/alleyinteractive/wp-irving/blob/production/inc/components/class-component.php) class. This class will ensure that output always matches the correct shape needed for Irving to render it. Additionally, there's a number of helper functions to help you modify and construct components.