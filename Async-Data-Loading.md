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