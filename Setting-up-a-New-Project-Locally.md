The purpose of this doc is to provide a 5-min setup guide for getting a new project started on Irving and WP-Irving.

## Clone or fork Irving
Clone or fork this repo to your local environment. We recommend using a pattern like `project` and `project-irving` to differentiate between your data layer/CMS, and Irving core.

## Install and activate the [`wp-irving`](https://github.com/alleyinteractive/wp-irving) plugin
(For this section, we're assuming you already have a WordPress install setup and ready to act as your data layer/CMS for Irving; we recommend using [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV), [Docker](https://docs.docker.com/compose/wordpress/) or [Lando](https://github.com/lando/lando/tree/master/examples/wordpress) for local development.)

Download and install the [WP-Irving plugin](https://github.com/alleyinteractive/wp-irving). Once installed and activated, your WordPress install will have access to the [Irving APIs](https://github.com/alleyinteractive/wp-irving/wiki/Apis).

WP Irving has a filter which allows you to modify the endpoint output. Read more about getting started with the [Components API](https://github.com/alleyinteractive/wp-irving/wiki/Components-Api) and [routing documentation](https://github.com/alleyinteractive/wp-irving/wiki/Routing), and check out the [WP Irving Quick Start guide](https://github.com/alleyinteractive/wp-irving/wiki/Quick-Start).

## Setting up environment variables
[Full documentation about environment variables](Environment-Variables).

Irving needs to be pointed to the WP Irving endpoint. This can be done with environment variables. Create a new file `.env` in your root `project-irving` directory with the following values.

The following are required for Irving core to work,
* `ROOT_URL=http://localhost:3001` - URL where you're serving the Irving node application from. This is Irving's default, but may be different for your local environment.
* `API_ROOT_URL=http://my-local-wordpress.dev/wp-json/irving/v1` - URL to the WP Irving endpoint.

Debugging isn't required, but it is useful when developing.
* `DEBUG=render:*,server:*,services:*,components,sagas:*`

## Install Node, NPM, and Irving
Install [node LTS](https://nodejs.org/en/) and NPM (comes with node). Once ready, navigate to your cloned Irving directory and run `npm install`.

## Run Locally
Run `npm run dev` in your local Irving app. If you have Chrome installed, it should open automatically to the URL you've set to for the `ROOT_URL` environmental variable.

## Package for Deployment
When you're ready to deploy your app, run `npm run build` locally to generate production-ready versions of Irving's scripts or instruct your CI/CD or deployment tool of choice to build your app for you.


### Setup
1. `npm install`

### Development
After running `npm run dev`, navigate to `http://localhost:3001` in your browser.
Environment variable values can be modified by creating a `.env` file in the root of the project.

### All Commands
* `npm run build` - Build the app for a production environment.
* `npm run start` - Start the built app.
* `npm run dev` - Run the app in development with change watches and isomorphic hot module reloading.
* `npm run test` - Run test suite.
* `npm run test:watch` - Rerun test suit when files change.


