Asynchronous, client-side data loading is a feature that ships with Irving core. This is a feature separate from requests made to the core Irving components endpoint, which is also asynchronous. It's intended for use with external endpoints or endpoints that may take a long time to load and/or respond.

## Basic usage
To use Irving's async, client-side data loading functionality requires setup of a higher-order react component called `withData`. Example:
```javascript
const MyComponent = (props) => {
  const { data } = props;
  
  return (
    <div>{JSON.stringify(data)}</div>
  );
};

withData('https://jsonplaceholder.typicode.com/todos/1')(MyComponent)
```

## Supplying your endpoint
There are several options for supplying and formatting the endpoint from which you want to receive data (the first parameter of the `withData` HoC). More about how this works can be found in the [Data API section](https://github.com/alleyinteractive/irving/wiki/Data-API).

## Managing data
Any data returned from your endpoint will be provided to your component via the `withData` hoc as a prop called `data`. This prop can be of any type supported by JSON.

Keep in mind the `data` prop will be empty when your component is initially rendered. Be sure to test your component and handle cases in which `data` is empty. In order to properly do this, you may want to set up `useEffect` and `useState` hooks to handle any changes in the contents of the `data` prop. Example:

```javascript
const MyComponent = (props) => {
  const { data } = props;
  const [items, setItems] = useState([]);

  useEffect(() => {
    setItems(data);
  }, [data]);

  return (
    <div>
      {items.map((item) => (
        <Item data={item} />
      ))}
    </div>
  );
};

export default withData('myComponent')(MyComponent));
```
In addition, the `withData` HoC will supply your component with a `refresh` prop. This prop is a function that, if called, will trigger another fetch for your endpoint data. This is useful if you need to refresh your data periodically or when a user triggers a particular action. Example:
```javascript
const MyComponent = (props) => {
  const { data, refresh } = props;
  const [items, setItems] = useState([]);

  useEffect(() => {
    setItems(data);
  }, [data]);

  return (
    <div>
      <button onClick={() => refresh()}>Click me!</button>
      {items.map((item) => (
        <Item data={item} />
      ))}
    </div>
  );
};

export default withData('myComponent')(MyComponent));
```

## Other options
The `withData` HoC offers several other options for more advanced configuration.
- **`loading`**: React component for displaying a loading state while your data is being fetched.
- **`error`**: React component for displaying an error state if there was a problem fetching your data.
- **`refreshOnMount`**: New data will always be fetched if the component data is empty in global state. However, if a user has already visited the page containing this component (or the data is cached in some other way) the data will intentionally _not_ be reloaded when the user navigates back. Setting this option to `true` will force the data to reload when the user revisits.
