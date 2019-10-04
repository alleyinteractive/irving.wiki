Welcome to Irving. The goal of this documentation is to get someone who isn't familiar with Irving up and running with a new project locally. We suggest that you have basic experience with Node and WordPress (documentation for other data layers will be available soon).

# Your development environment
Irving is a node application, so you'll want to make sure [Node](https://nodejs.org/en/download/) and [NPM](https://www.npmjs.com/get-npm) (which should be installed with Node by default) are installed and ready to go. If you're using WordPress, you'll want a [local development environment](https://make.wordpress.org/core/handbook/tutorials/getting-started/#setting-up-your-development-environment) as well.

# Initializing a new Irving project

### Clone or fork Irving
Clone or fork this repo to your local environment. We recommend using a pattern like `project` and `project-irving` to differentiate between your data layer/CMS, and Irving core.

### Install and activate the [`wp-irving`](https://github.com/alleyinteractive/wp-irving) plugin
(For this section, we're assuming you already have a WordPress install setup and ready to act as your data layer/CMS for Irving; we recommend using [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV), [Docker](https://docs.docker.com/compose/wordpress/) or [Lando](https://github.com/lando/lando/tree/master/examples/wordpress) for local development.)

Download and install the [WP-Irving plugin](https://github.com/alleyinteractive/wp-irving). Once installed and activated, your WordPress install will have access to the [Irving APIs](https://github.com/alleyinteractive/wp-irving/wiki/Apis).

WP Irving has a filter which allows you to modify the endpoint output. Read more about getting started with the [Components API](https://github.com/alleyinteractive/wp-irving/wiki/Components-Api) and [routing documentation](https://github.com/alleyinteractive/wp-irving/wiki/Routing), and check out the [WP Irving Quick Start guide](https://github.com/alleyinteractive/wp-irving/wiki/Quick-Start).

### Setting up environment variables
[Full documentation about environment variables](Environment-Variables).

Irving needs to be pointed to the WP Irving endpoint. This can be done with environment variables. Create a new file `.env` in your root `project-irving` directory with the following values.

The following are required for Irving core to work,
* `ROOT_URL=http://localhost:3001` - URL where you're serving the Irving node application from. This is Irving's default, but may be different for your local environment.
* `API_ROOT_URL=http://my-local-wordpress.dev/wp-json/irving/v1` - URL to the WP Irving endpoint.

Debugging isn't required, but it is useful when developing.
* `DEBUG=render:*,server:*,services:*,components,sagas:*`

## Install Node, NPM, and Irving
Install [node LTS](https://nodejs.org/en/) and NPM (comes with node). Once ready, navigate to your cloned Irving directory and run `npm install`.

### Run Locally
Run `npm run dev` in your local Irving app. If you have Chrome installed, it should open automatically to the URL you've set to for the `ROOT_URL` environmental variable.

After running `npm run dev`, navigate to `http://localhost:3001` in your browser.

Environment variable values can be modified by creating a `.env` file in the root of the project.

## Package for Deployment
When you're ready to deploy your app, run `npm run build` locally to generate production-ready versions of Irving's scripts or instruct your CI/CD or deployment tool of choice to build your app for you.


### Setup
1. `npm install`


# More about local development
When Irving is run in dev mode a different set of Express.js middleware is loaded to help facilitate the expected development experience. The involved middleware are the same middleware that power webpack-dev-server.js.

## Default Irving commands
* `npm run build` - Build the app for a production environment.
* `npm run start` - Start the built app.
* `npm run dev` - Run the app in development with change watches and isomorphic hot module reloading.
* `npm run test` - Run test suite.
* `npm run test:watch` - Rerun test suit when files change.


## Dev Mode

### [webpack-dev-middleware.js](https://github.com/webpack/webpack-dev-middleware)
This middleware takes a Webpack.js instance with Irving's Webpack.js configuration as an argument. It will handle compiling assets for both server and browser bundles, as well as hosting the assets for the browser to request.

### [webpack-hot-middleware.js](https://github.com/webpack-contrib/webpack-hot-middleware)
This middleware creates a websocket connection to the browser and allows hot module replacement for React components and CSS modules.

### [webpack-hot-server-middleware.js](https://github.com/60frames/webpack-hot-server-middleware)
When a JS module changes the only traditional way to reload that change would be to restart the Node.js server. This is not a good experience, because whenever the server restarts the Express.js middleware that supports hosting assets and HMR for the client will be reset as well. This takes a considerable amount of time to execute as well as requiring a browser refresh. This middleware solves that problem by re-requiring the module that changed in Node.js. It does this by deleting the reference to the module in the module cache and then requiring it again.

### nodemon.json
In dev move the app is run within [Nodemon.js](https://github.com/remy/nodemon). There is a special Nodemon.js configuration that targets only files that are executed on the server. If one of those files change the entire server must restart, and that will be automatically handled for you.