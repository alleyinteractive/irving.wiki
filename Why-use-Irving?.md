## Easy to get up and running

* Irving offloads as much as possible to the CMS, it focuses on being a frontend rendering engine.
* Irving doesn't care about your routing; it passes a path back to your CMS and the CMS handles routing however it sees fit. This avoids having to maintain duplicate routing logic (on the frontend for requests and in the backend for generating permalinks).
* Irving is responsible for rendering components and not much else; its simplicity makes it performant and easy-to-maintain.

## Easy to query and manage app data

* You build and query your data in the way you and your CMS see fit.
* Irving expects a structured but simple API interface. The API only needs to provide three fields (name, config, and children).

## Easy to extend

* Irving has a relatively simple development experience. If you know Express, Webpack, and React you are fast on your way to working with Irving.
* Adding your own components is a snap—just create your component and add it to Irving's [Component Mapping](Component-Mapping).
* With a [library of standardized components](Core-Components) following atomic design principals, you can write code quicker following Irving's structured approaches. You can mix-and-match core components with your own, or opt to have total control and ignore them entirely.

## WordPress Integration

Irving is designed to work with any resource that can provide data in a JSON format, but our primary use case is WordPress, and our [WordPress integration](WordPress-Integration) is currently the most robust and well-tested. We have a library of helpful [WordPress components](https://github.com/alleyinteractive/wp-components/) that easily hook into Irving's React equivalents, allowing you to focus on building out the WordPress functionality you need and let Irving worry about efficient rendering. Some of what we've built already:

* Images
* Social links and sharing
* [Form handling](Forms)
* [Persistent Audio Player](Persistent-Audio-Player)
* Flexible and extensible methods for adding elements to your document `<head />`
* Starters for various third-party integrations, including GTM, GA, Parse.ly, and Disqus
* WordPress previews
* Gutenberg Blocks

## Performance

As an isomorphically-rendered app, Irving is not only [SEO-friendly](Search-Engine-Optimization-Considerations) but highly performant. Users will get a snappy, app-like experience navigating around a site built with Irving. In addition, Irving will allow you to create highly complex yet performant and engaging UI features, such as a [persistent audio player](Persistent-Audio-Player).

## Frequently Asked Questions

> Why use node and express instead of a React SPA rendered in WordPress (or some other CMS)?

There are a lot of configuration options in this space, each with its own advantages and disadvantages. Our primary goals were (native) [isomorphic/server side rendering](Isomorphic-Rendering), performance, and being able to work with any data source. We considered many setups and ultimately found this configuration to strike the right balance of meeting our goals with minimal drawbacks.

> Why not Next.js or Gatsby?

Depending on your needs, Next.js and Gatsby are amazing solutions, as are other libraries. Each solution is best aimed to resolve some specific problem or set of problems. When we built Irving, we didn't find them to be the right tools for our project goals, and would complicate supporting some of the dynamic features a CMS offers (like previews).

> Why aren't you using GraphQL?

We love GraphQL, it’s an awesome tool for the right job. Irving doesn’t require the intricate querying interface that GraphQL provides, so we opted to keep it as simple as possible and reduce the number of moving parts in the application.

> Aren't you sacrificing one of the best parts of WordPress &mdash; its enormous library of plugins &mdash; by using an app like Irving?

Yes and no. Many plugins that automatically add frontend markup may be left behind with Irving. We'll continue to work to support what plugins we can out-of-the-box. Supporting others that aren't on our radar may require some development work on your end.

> What are these WordPress components (`wp-components`) and why would I use them?

WP Components are an optional part of your Irving setup, but we think they will make your life a lot easier. There are several advantages you get from componentizing your WordPress theme:

* **Reusability:** Any components you build now can be reused elsewhere on the site or in future sites you build.
* **Encapsulation:** Functionality you write for a component will be more isolated and therefore easier to find and modify without having to worry that you'll affect other areas of the site.
* **Separation of concerns:** Similar to the distinction between `react` and `react-dom`, `wp-components` is only concerned with data; it doesn't care about what you do with it. This means you have the option to render your components as JSON for use with Irving or feed a component's data to a PHP template.
* **Modernization:** If for some reason you choose _not_ to use Irving, you can still get many of the optimizations React offers. For example, if you use wp-components in addition to modularized stylesheets, you can know exactly what will be rendered on any give page before the rendering actually happens, allowing you to efficiently create a critical stylesheet on-the-fly.
