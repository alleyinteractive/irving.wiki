Irving comes with a handful of existing components that you can use in your application.

## Head

## Image

## Link

## Placeholder

## RawHTML

## Google Analytics
The Google Analytics is a bare-bones implementation. Pass this component as part of your default page context.

### Setting your Google Analytics tracking ID.

```php
// Customize or hook into default components.
add_filter(
	'wp_irving_component_set_google_analytics_tracking_id',
	function( $id ) {
		return get_option( 'analytics_settings' )['ga_id'] ?? '';
	}
);
```