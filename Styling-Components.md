# Styling options
Irving components can be styled in one of three ways:
* Vanilla CSS using CSS modules via [CSS Loader](https://github.com/webpack-contrib/css-loader)
* PostCSS + CSS Modules via [`@irvingjs/postcss`](https://www.npmjs.com/package/@irvingjs/postcss)
* Styled components via [`@irvings/styled`](https://www.npmjs.com/package/@irvingjs/postcss)

## Configuration
* PostCSS can be configured via the `postcssConfig` property in your project's `irving.config.server.js` file. See the [Configuration](https://github.com/alleyinteractive/irving/wiki/Configuration) docs for more information.
* Stylelint can be configured in a similar way via the `stylelintConfig` property.

## Server-side rendering
* When using PostCSS or core CSS, server-side CSS is collected and inserted into a `<script>` tag to be rendered alongside the rest of the server HTML payload. This is accomplished using [Critical Style Loader](https://github.com/alleyinteractive/critical-style-loader). The critical style loader requires usage of a higher-order component in order to collect server-side styles. Example:
```javascript
import React from 'react';
import { withStyles } from 'critical-style-loader/lib';

const MyComponent = () => { ... };

export default withStyles(styles)(Button);
```
* The `@irvingjs/styled` package will handle all server-side rendering needs for styled components.

# Component theming
All methods of styling offer the ability to theme your components. This is accomplished via importing `@components/hoc/withThemes` for vanilla or PostCSS styles, and `@irvingjs/styled/components/hoc/withThemes` for styled components. Below are examples of what a themed component might look like for each styling option. In both cases, themes are provided via an object in which each key is a theme name and each value is that theme's stylesheet. A `default` key should be provided to determine what theme should be used if none is specified.

PostCSS or vanilla CSS themes:
```javascript
import React from 'react';
import { withStyles } from 'critical-style-loader/lib';
import withThemes from 'components/hoc/withThemes';
import styles from './styles.css';
import theme1Styles from './theme1.css';
import theme2Styles from './theme2.css';

const ThemedComponent = (props) => {
  const {
    theme,
    children,
  } = props;

  return (
    <div className={theme.wrapper}>
      {children}
    </div>
  );
};

const wrapWithStyles = withStyles(styles);
const wrapWithThemes = withThemes('Button', 
  { 
    default: styles,
    theme1: theme1Styles,
    theme2: theme2Styles,
  }
);

export default wrapWithThemes(wrapWithStyles(Button));
```

Styled Components themes: