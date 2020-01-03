Irving comes with an API for fetching and managing data external to the core Irving `components` endpoint. This is used by the [Async Data Loader](Async-Data-Loading), and is particularly useful for loading large amounts of data without sacrificing performance on initial page loads. Due to the async nature of this, the data API will only work client-side when JavaScript is enabled.

# Creating a new endpoint
When initializing the `withData` higher-order component, you'll be required to provide information about the endpoint from which the data will be retrieved. This can take one of three different formats:
* An endpoint specific to your current feature or component under a `/data` path at your `API_ROOT_URL` environmental variable. To use this format, you'd supply a string (containing no `/` characters) as the first parameter to `withData` Example:
```javascript
// Retrieves data from endpoint at https://irving.dev/wp-json/v1/data/my-component/
withData('my-component')(MyComponent);
```
* An arbitrary path of your choice beginning with your `API_ROOT_URL`. To use this format, supply a path as the first parameter to `withData`. Example:
```javascript
// Retrieves data from endpoint at https://irving.dev/wp-json/v1/my-endpoint/other-things
withData('/my-endpoint/other-things')(MyComponent);
```
* Any endpoint at all, external or otherwise. To use this format, pass in a fully-qualified URL as the first parameter of `withData`. Example:
```javascript
// Retrieves data from endpoint at https://jsonplaceholder.typicode.com/todos/1
withData('https://jsonplaceholder.typicode.com/todos/1')(MyComponent)
```

# API Response
If you are writing functionality for handling requests from the `withData` component yourself you'll need to know what sort of response the `withData` HoC is expecting. The requirements are very simple: there must be a `data` field, and that field should be an array. That array can contain whatever you choose!

# Loading the data
More about ingesting and using data loaded via the endpoint you provide to the `withData` can be found in the section on [Async Data Loading](https://github.com/alleyinteractive/irving/wiki/Async-Data-Loading)