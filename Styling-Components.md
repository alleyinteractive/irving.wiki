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

**PostCSS or vanilla CSS themes:**
```javascript
import React from 'react';
import { withStyles } from 'critical-style-loader/lib';
import withThemes from '@components/hoc/withThemes';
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

**Styled Components themes:**
```javascript
import React from 'react';
import withThemes from '@irvingjs/styled/components/hoc/withThemes';
import themeMap from './themeMap';

const ThemedComponent = (props) => {
  const {
    theme,
    children,
  } = props;
  const { ThemeWrapper } = theme;

  return (
    <ThemeWrapper>
      {children}
    </ThemeWrapper>
  );
};

export default withThemes(themeMap)(Button));
```

Where `themeMap` would look something like:
```javascript
import * as styles from './styles.js';
import * as theme1Styles from './theme1.js';
import * as theme2Styles from './theme2.js';

export default {
  default: styles,
  theme1: theme1Styles,
  theme2: theme2Styles,
};
```

As the above illustrates, the themeMap has one main requirement: each theme must be an object of styled components in which keys correspond to the name of that component. In this case, we are setting it up so each theme's is located in its own JS module that contains only named exports, meaning we can use a `* as ...` import to assign the theme's exports to an object for use in our `themeMap`.

You may be asking "Doesn't Styled Components already include theming functionality?" and, if so, you are correct! Styled Components does have a [setup for themes built in](https://styled-components.com/docs/advanced#theming). Styled components' theming setup relies on a special `theme` object in props that can be used in your styled component definitions to return different styles.

However, what if you have a _lot_ of styles that differ between themes? You might end up with very cluttered Styled Components definitions, with a lot of `background-color: ${props.theme.bgColor};` or similar. Irving's `withThemes` HOC addresses this issue by allowing users to completely override a given Styled Component with their own. In the above example, `ThemeWrapper` could have completely different styles between themes as they would be different Styled Components.

In short, Styled Components' built-in theming functionality and Irving's are complementary. However, the two should not be used together in the same component as they both require a `theme` prop that might clash if both were used.

## Theming core components
There are quite a few components that exist in Irving core for you to make use. However, what if you need to modify or overwrite Core's styles? We have higher-order components for that purpose in both core and the Styled Components package. All core components make use of this higher-order component already to create an additional named export in each component. This export is a function allowing you to pass in a custom theme object. Examples:

PostCSS or Vanilla CSS:
```javascript
// components/button.js
import { themeButton } from '@components/helpers/button';
import myCustomStyles from './styles.css';

export default themeButton({ myCustomTheme: myCustomStyles });
```

Styled Components:
```javascript
// components/image.js
import { themeImage } from '@irvingjs/styled/components/image';
import * as myCustomStyles from './styles.js';

export default themeImage({ myCustomTheme: myCustomStyles });
```

As you can see, in both cases we're importing a new named export titled `theme[componentName]`. We are then importing our custom styles, assigning them to an object key corresponding to our theme name, and passing it into the imported function.

**NOTE:** You may also assign your custom styles to the `default` key, in which case your custom styles will override any styles in core completely and be used as the default for that component.