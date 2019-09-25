# Top level Directories
## [Actions](https://github.com/alleyinteractive/irving/tree/production/actions)
Contains [Redux actions](https://redux.js.org/basics/actions).
* [componentDataActions.js](https://github.com/alleyinteractive/irving/blob/production/actions/componentDataActions.js) - Actions for [Async Data Loading](Async-Data-Loading)
* [formActions.js](https://github.com/alleyinteractive/irving/blob/production/actions/formActions.js) - Actions for [Forms](Forms).
* [index.js](https://github.com/alleyinteractive/irving/blob/production/actions/index.js) - Actions for Components API, location changing, error handling and more.
* [playerActions.js](https://github.com/alleyinteractive/irving/blob/production/actions/playerActions.js) - Actions for the [persistent audio player](Persistent-Audio-Player).
* [types.js](https://github.com/alleyinteractive/irving/blob/production/actions/types.js) - Action types.

## Assets
Static assets such as svgs, fonts, and style mixins.

## Client


## Components
Core Irving components. Eventually set to be refactored into a standalone NPM package. Each component will have its' own documentation within the code.

Some noteworthy components to flag,

### [Connected Root](https://github.com/alleyinteractive/irving/tree/production/components/connectedRoot)
Responsible for collection root-level components from state, converting those components and their children into React Elements, and rendering the resulting component tree. Every component (including root components and their children) require three properties:
* **name:** hyphen-separated name of the component (could also be called a slug).
* **config:** arbitrary object of properties required for rendering the component.
* **children** array of child component configurations.

### [Error Boundary](https://github.com/alleyinteractive/irving/tree/production/components/errorBoundary)
React [ErrorBoundary](https://reactjs.org/docs/error-boundaries.html) for Irving. This will display the `<ErrorMessage />` component if an unknown error occurs.
### [Error Message](https://github.com/alleyinteractive/irving/tree/production/components/errorMessage)
### [Not Configured](https://github.com/alleyinteractive/irving/tree/production/components/notConfigure)
Default component that will display if a component `name` string is provided, but does not have a corresponding key/entry in `config/componentMap.js`.

```js
<NotConfigured name="component-name">Test</NotConfigured>
```

### [Placeholder](https://github.com/alleyinteractive/irving/tree/production/components/placeholder)
General-purpose placeholder element for use when a React component has not been built yet, but the API has that component configured. This component will display a representation of the name and config properties for the component, making it easy to get a sense of the component structure without the final product being built.

```js
<Placeholder
    componentName="component-name"
    testPropOne="this is a test prop that will appear in the config"
    testPropTwo="this is another test prop"
>
    <span>Parturient arcu habitasse hendrerit sociosqu</span>
</Placeholder>
````

### [Placeholder Loading](https://github.com/alleyinteractive/irving/tree/production/components/placeholderLoading)
Simple component intended to indicate to users that the page is in the process of loading. It is used in combination with the `withLoader` HOC to connect to redux state. Modify/update this component to indicate different loading states.

### [Root Providers](https://github.com/alleyinteractive/irving/tree/production/components/rootProviders)
TBD.


## Config
These files and folders store various configurations. Uses include tooling like styling, building, and testing, as well as exported helpers, such as HTML whitelists, system paths, and the component map.

* [css](https://github.com/alleyinteractive/irving/tree/production/config/css) - Various global CSS configurations. Exports CSS variables and mixins for animations, breakpoints, colors, fonts, layouts, and ui.
* [webpack](https://github.com/alleyinteractive/irving/tree/production/config/webpack) - Webpack configuration files, united by `webpack.config.js`.
* [componentMap.js](https://github.com/alleyinteractive/irving/blob/production/config/componentMap.js) - Maps api components to React components. See [Components API](Components-API) for more information.
* [constants.js](https://github.com/alleyinteractive/irving/blob/production/config/constants.js) - Components API context declarations.
* [html.js](https://github.com/alleyinteractive/irving/blob/production/config/html.js) - HTML tag and attribute whitelists for sanitization when using [rawHTML](https://github.com/alleyinteractive/irving/tree/production/components/rawHTML).
* [jest.setup.js](https://github.com/alleyinteractive/irving/blob/production/config/jest.setup.js) Jest config for testing.
* [paths.js](https://github.com/alleyinteractive/irving/blob/production/config/paths.js) - Exports various system paths for easy use.
* [postcss.config.js](https://github.com/alleyinteractive/irving/blob/production/config/postcss.config.js) - Post CSS config. See [CSS Styling](CSS-Styling) for more.
* [styleguide.config.js](https://github.com/alleyinteractive/irving/blob/production/config/styleguide.config.js) - 
[Styleguide](Styleguide) config.
* [stylelint.config.js](https://github.com/alleyinteractive/irving/blob/production/config/stylelint.config.js) - Stylelinter config. See [CSS Styling](CSS-Styling) for more.
* [webpack.config.js](https://github.com/alleyinteractive/irving/blob/production/config/webpack.config.js)

## Documentation
Former start of documentation. This wiki is replacing it.

## Hooks
Various React Hooks that can be helpful to development.

## Reducers


## Sagas


## Selectors


## Services
* [cacheService.js](https;//github.com/alleyinteractive/irving/blob/production/services/cacheService.js) - Service for [Caching].
* [createDebug.js](https;//github.com/alleyinteractive/irving/blob/production/services/createDebug.js) - Service for [Debugging].
* [fetchComponentData.js](https;//github.com/alleyinteractive/irving/blob/production/services/fetchComponentData.js) - Service to get data for [Async-Data-Loading].
* [fetchComponents.js](https;//github.com/alleyinteractive/irving/blob/production/services/fetchComponents.js) - Service for the [Components API].
* [fetchComponents.test.js](https;//github.com/alleyinteractive/irving/blob/production/services/fetchComponents.test.js) - Test for `fetchComponents.js`
* [monitorService.js](https;//github.com/alleyinteractive/irving/blob/production/services/monitorService.js) - Service for [New Relic].
* [submitForm.js](https;//github.com/alleyinteractive/irving/blob/production/services/submitForm.js) - Process for the [Form API].


## Styleguide
See [Styleguide](Styleguide).

## Utils
Misc utility functions.