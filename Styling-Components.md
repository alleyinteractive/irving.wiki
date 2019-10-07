# PostCSS/CSS Modules
Out of the box, Irving supports [PostCSS](https://github.com/postcss/postcss) and CSS Modules.

## Configuration
CSS configs can be found in [/config/css/](https://github.com/alleyinteractive/irving/tree/production/config/css), and is tied together using the [postcss.config.js](https://github.com/alleyinteractive/irving/blob/production/config/postcss.config.js).

[More info](https://github.com/webpack-contrib/css-loader#modules).

## Critical style Loader
Dynamically generate critical path css by gathering all imported CSS modules used during a SSR request. Obtain the resulting CSS as a string to be rendered by your server application to avoid FOUC in the client.

Includes utilities to avoid duplicated styles in the browser by filtering any style-loader handled CSS that has been pre-rendered as critical CSS.

[Full docs](https://github.com/alleyinteractive/critical-style-loader)

# Styled Components
In the upcoming 1.0 refactoring of Irving into NPM packages, support for Styled Components will also be offered as an alternative to PostCSS + CSS modules.