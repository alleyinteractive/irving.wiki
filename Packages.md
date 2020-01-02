Irving only requires one npm package to work, but there are several other packages that modify and extend Irving's functionality to fit different use cases.

# Irving Packages

* **`@irvingjs/core`**: core Irving functionality. All other packages require this to be installed, and this is the only package required to get Irving up and running.
* **`@irvingjs/audio-player`**: Code necessary to add a persistent audio player to Irving. Includes base components. Further documentation can be found in the [package readme](https://github.com/alleyinteractive/irving/tree/master/packages/audio-player).
* **`@irvingjs/forms`**: Code necessary to add connected, controlled form functionality to Irving.
* **`@irvingjs/integrations`**: Integrations for various common third party tools, including Disqus, Google Analytics, Google Tag Manager, and Parse.ly
* **`@irvingjs/postcss`**: Process your Irving component CSS files with [PostCSS](https://github.com/postcss/postcss) plugins.
* **`@irvingjs/styled`**: Add support for [styled-components](https://www.styled-components.com/) to Irving.
* **`@irvingjs/styleguide`**: Add support for [React Styleguidist](https://react-styleguidist.js.org/) to Irving, including optional styleguide sections for Irving core components.
* **`@irvingjs/vip-go`**: Add support for [VIP Go's Node server package](https://github.com/Automattic/vip-go-node) to Irving if you plan to host your app on VIP Go.
* **`@irvingjs/babel-preset-irving`**: Babel preset for transpiling irving code. Mostly used internally, but if you like Irving's preset you can use it elsewhere as well!
