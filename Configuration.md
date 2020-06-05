Irving core allows for customization of its functionality beyond the [component map](Component-Mapping.md) through an optional configuration file. Below is documentation on each available config field, how Irving uses that field internally, and how you might use it to customize an Irving app or plugin.

Due to Irving being an isomorphically-rendered app, configuration is split into two files: `irving.config.js` for files included in the webpack build, and `irving.config.server.js` for server-side only files that are not included in the build. The documentation below includes notes about which fields are available in which config file.

# Config Fields

## name
Name of your app or plugin.

Example `irving.config.js`
```js
const config = {
  name: 'irving-app',
};
```

Example `irving.config.server.js`
``js
const config = {
  name: 'irving-dev-app',
  packages: [
    styledComponentsConfig,
  ],
};

module.exports = config;
```

## babelConfig
(`irving.config.server.js`): Modify Irving's core babel configuration object. Expects a function that receives Irving's core Babel configuration object and returns a valid Babel configuration containing your modifications. You might use this config field to add babel plugins and transforms for use in your app or modify Irving's core configuration to better suit your needs. Example:
```javascript
module.exports = (config) => {
  const { plugins } = config;

  config.plugins = plugins.concat(
    require.resolve('babel-plugin-styled-components')
  );

  return config;
};

```

## basicAuth
(irving.config.js): This field, combined with the `BASIC_AUTH_USER` and `BASIC_AUTH_PASSWORD`, will add a basic authentication layer on top of your entire Irving site. This config field expects a boolean.

## cacheService
(both configs): Customize service used for caching component endpoint responses. Default service is [Redis](Caching.md), configuration for which can be added via environmental variables. This config field can only be modified once and expects a function that returns an object containing caching methods (see cache service docs). NOTE: if you create your own cache service, you _must_ include it in both `irving.config.js` and `irving.config.server.js` or the core cache service will be used as a fallback in some places.

## cacheClient
(both configs): Customize creation of cache client. Currently we only support Redis for this config field. If you'd like to replace the client with something other than Redis you will need to use the `cacheService` config. This config field can only be modified once and expects a function returning your cache client (see cache service docs). NOTE: if you create your own cache client, you _must_ include it in both `irving.config.js` and `irving.config.server.js` or the core cache service will be used as a fallback in some places.

## customizeServer
(`irving.config.server.js`): Customize Irving's express server. Expects a function that will receive the express `app` for you to modify. Example:
```javascript
module.exports = function customizeServer(app) {
  app.get('/my-fun-route', routeHandler);
}
```

## customizeRedirect
(`irving.config.server.js`): Add custom redirect using the [Express Naked Redirect](https://www.npmjs.com/package/express-naked-redirect) package. You can pass the same config keys that the package accepts via the Irving `customizeRedirect` config key and Irving will use it to set up the redirect. Here is an example of how you would set it up in the `irving.config.server.js`:
```javascript
module.exports = {
  name: 'irving-dev-app',
  customizeRedirect: () => ({
    subDomain: 'cool',
    protocol: 'https',
  }),
};
```
The above config would set up the site to redirect from `http://interesting.site` into `https://cool.interesting.site`. It is important that the redirect is set up before activating this or you can run into issues.

## customizeDevServer
(`irving.config.server.js`): Customize Irving's development express server that will run when using the `irving dev` command. Expects a function that will receive the express `app` for you to modify.

## customizeProdServer
(`irving.config.server.js`): Customize Irving's production express server that will run when using the `irving start` command. Expects a function that will receive the express `app` for you to modify.

## defaultState
(`irving.config.js`): Customize Irving's default redux state. Expects a function that returns an object containing default state fields that will be merged into Irving's defaults. Example:
```javascript
const getDefaultState = () => ({
  form: {
    submitting: false,
    submitted: false,
    failed: false,
    validation: {},
    redirect: '',
  },
});

export default getDefaultState;

```

## envAllowlist
(`irving.config.server.js`): Customize the allowlist of environmental variables that are passed to Irving's client-side javascript bundle. Expects a function that receives an array of strings corresponding to Irving's default allowlisted env vars and returns an array containing any new env vars you need to add.
```javascript
const getEnvAllowlist = () => ([
  'MY_NEW_ENV_VAR',
]);

export default getEnvAllowlist;
```

## forceTrailingSlashes
 Boolean for determining whether or not to add a trailing slash to any internal (same host) URL that doesn't currently have one.

## getAppTemplateVars
(`irving.config.js`): Customize template variables that are passed to Irving's server-rendered `app.ejs` file. Expects a function that receives an object of template variables and returns and object of your customized template variables that will be merged into Irving's defaults. Irving will pass in two template vars for you to use/modify as necessary: `Wrapper` and `irvingHead`.
** `Wrapper` is the App wrapper component that will be rendered to a string.
** `irvingHead` is a string containing the necessary `<script>`, `<link>`, etc. tags necessary for Irving to render. Overwrite this variable at your own risk, but feel free to add to it.
Example:
```javascript
import React from 'react';
import { ServerStyleSheet } from 'styled-components';

export default function getAppTemplateVars(templateVars) {
  const sheet = new ServerStyleSheet();
  const {
    irvingHead,
    Wrapper: AppWrapper,
  } = templateVars;

  return {
    Wrapper: () => sheet.collectStyles(
      <AppWrapper />
    ),
    irvingHead: () => `${irvingHead}${sheet.getStyleTags()}`,
  };
}
```

## getErrorTemplateVars
(`irving.config.js`): Customize template variables that are passed to Irving's server-rendered `error.ejs` file. Expects a function that receives an object of template variables and returns and object of your customized template variables that will be merged into Irving's defaults. This variables passed to this function are the same as `getAppTemplateVars`: `Wrapper` and `irvingHead`.

## logService
(`irving.config.server.js`): Customize service used for logging messages and debugging code. Default service uses the [debug package](https://www.npmjs.com/package/debug). This config field can only be modified once and expects a function that receives a debug namespace and returns an object containing functions for each log level (see the log service docs).
NOTE: if you create your own log service, you _must_ include it in both `irving.config.js` and `irving.config.server.js` or the core log service will be used as a fallback in some places.

## monitorService
(`irving.config.server.js`): Customize service used for sending data to a monitoring tool. Default service uses the [newrelic](https://www.npmjs.com/package/newrelic) and can be configured using environmental variables. This config field can only be modified once and expects a function that returns an object containing monitoring methods (see monitor service docs).
NOTE: if you create your own monitor service, you _must_ include it in both `irving.config.js` and `irving.config.server.js` or the core monitor service will be used as a fallback in some places.

## packages
(both configs): Array of configurations pulled from irving packages. Package configurations can contain the same configuration keys listed here (with the exception of the `packages` key itself). Depending on the package, you may need to add a package to both your `irving.config.js` and `irving.config.server.js`.
Example:
```javascript
// irving.config.js
import styledComponentsConfig from '@irvingjs/styled';

const irvingConfig = {
  name: 'irving-test',
  packages: [
    styledComponentsConfig,
  ],
};

export default irvingConfig;

// irving.config.server.js
const styledComponentsConfig = require('@irvingjs/styled');

module.exports = {
  name: 'irving-test',
  packages: [
    styledComponentsConfig,
  ],
};
```

## postcssConfig
(`irving.config.server.js`): Customize the `postcss` configuration provided by the `@irvingjs/postcss` package. Example:
```javascript
const colorFunction = require('postcss-color-function');

module.exports = (config) => ({
  ...config,
  plugins: [
    ...config.plugins,
    colorFunction(),
  ]
});
```

## proxyPassthrough
(`irving.config.server.js`): Customize the list of passthrough proxies. Expects a function that returns an array of strings corresponding to the proxies you wish to configure. These strings can be glob patterns. See examples in [`http-proxy-middleware`](https://github.com/chimurai/http-proxy-middleware#example), the package underlying this functionality. Any URL that matches one of these proxy patterns will be handled by your CMS backend. This can be good for functionality like `robots.txt` or RSS feeds.

## reducers
(`irving.config.js`): Customize Irving's core reducers, used in combination with the `defaultState` config field. Expects a function that receives an object of reducers and returns an object containing new/customized reducers in which the object keys correspond to a top-level state slice and the object values are the reducers themselves. Example:
```javascript
import playerReducer from './playerReducer';
import player from './defaultState';

export default function getReducers() {
  return {
    player: playerReducer,
  };
}
```

## webpackConfig
(`irving.config.server.js`): Customize Irving's internal webpack config. Expects a function that receives Irving's core webpack config as its first parameter and the current `mode` (`production` or `development`) as its second parameter. This function should return your modified webpack config. Example:
```javascript
// in config/getWebpackConfig.js
module.exports = (configs) => (
  // Map through both server and client configs.
  configs.map((config) => {
    config.module.rules.push({
      test: /\.scss$/,
      use: [
          'css-loader',
          'sass-loader',
      ],
    },);

    return config;
  })
);
```

## sagas
(`irving.config.js`): Customize Irving's core sagas. Expects a function that receives Irving's core sagas and returns an updated array of sagas. Example:
```javascript
// in /sagas/index.js
import { takeLatest } from 'redux-saga/effects';
import { MY_ACTION } from 'actions/types';
import watchMyAction from './formSaga';

export default function getSagas() {
  return [
    takeLatest(MY_ACTION, watchMyAction),
  ];
}

// in irving.config.js
import getSagas from 'sagas';

export default {
  sagas: getSagas,
};
```

## startServer
(`irving.config.server.js`): Customize functionality for starting Irving's express server. This config field can only be modified once, and expects a function receiving Irving's core express `app` object.
  ## Notes**:
    * If your `startServer` function returns a falsey value, Irving will fall back to its default logic for starting the express server.
    * This may seem like a good place to modify or add functionality to the express app (like additional routing). However, it may not work as expected in this function. Use the `customizeServer` property to globally modify the express app or the environment-specific `customizeDevServer` and/or `customizeProdServer`.

Example: 
```javascript
const { server } = require('@automattic/vip-go');

module.exports = function startServer(app) {
  let vipServer;

  if ('development' !== NODE_ENV) {
    vipServer = server(app, { PORT });
    vipServer.listen();
  }

  return vipServer;
};
```

## stylelintConfig
(`irving.config.server.js`): Customize Irving's core configuration for stylelint `css` linting. Expects a function that receives Irving's core stylelint configuration and returns an object containing your updated configuration.

## styleguideConfig
(`irving.config.server.js`): Customize Irving's core configuration for `react-styleguidist` provided via the `@irvingjs/styleguide` package. Expects a function that receives Irving's core styleguide configuration and returns an object containing your updated configuration.

## trailingSlashDenylist
Provide an array of URLs or path strings (partial or complete) for which trailing slashes should not be automatically added. This config field only applies if `forceTrailingSlashes` is set to `true`. Expects an array that will be merged with the arrays for the same config field added via packages.
