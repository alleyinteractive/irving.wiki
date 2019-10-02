The purpose of this doc is to provide a 5-min setup guide for getting a new project started on Irving and WP-Irving.

## Clone or fork Irving
Clone or fork the Irving github repo.

## Setup a local WordPress install
We recommend using [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV), [Docker](https://docs.docker.com/compose/wordpress/) or [Lando](https://github.com/lando/lando/tree/master/examples/wordpress)

## Install and activate the [`wp-irving`](https://github.com/alleyinteractive/wp-irving) plugin
Once you've installed the plugin, you can pass some data to the Irving endpoint. Use the [`wp_irving_components_route`](https://github.com/alleyinteractive/wp-irving/blob/96d0871af576d4093593f43817eb7bd3e5a950f7/inc/endpoints/class-components-endpoint.php#L164) filter to set up a function that will route your app and pass along data to the Irving API endpoint. More docs about how this should be structured can be found in the [`wp-irving` wiki](https://github.com/alleyinteractive/wp-irving/wiki)

## Point Irving to your WordPress install
Setup environment vars and point them to your WordPress install. The main variables you will need are:
```
ROOT_URL=http://localhost:3001
API_ROOT_URL=http://my-local-wordpress.dev/wp-json/irving/v1
DEBUG=render:*,server:*,services:*,components,sagas:*
```
The last `DEBUG` variable isn't required, but is useful for debugging your app in development mode. Note the values of all these variables are for example purposes only.

## Install Node, NPM, and Irving
Install [node LTS](https://nodejs.org/en/) and NPM (comes with node). Once ready, navigate to your cloned Irving directory and run `npm install`.

## Run Locally
Run `npm run dev` in your local Irving app. If you have Chrome installed, it should open automatically to the URL you've set to for the `ROOT_URL` environmental variable.

## Package for Deployment
When you're ready to deploy your app, run `npm run build` locally to generate production-ready versions of Irving's scripts or instruct your CI/CD or deployment tool of choice to build your app for you.
