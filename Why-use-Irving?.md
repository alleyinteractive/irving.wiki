## Easy to get up and running
* Irving offloads as much as possible to what you know best: your CMS.
* Irving doesn't care about your routing—it passes a path back to your CMS so you can handle routing however you see fit.
* Irving is responsible for rendering components and not much else, meaning many of the peripheral packages that other frameworks require are not necessary.

## Easy to query and manage your app data
* You build and query your data in the way you (or your CMS) sees fit. No need to learn or host a new query language or interface, use the tools you know best: Irving only cares about the data.
* Irving has an opinionated but simple API. You don't have to do the extensive research and work to decide on how your data should be structured: you only need three fields (name, config, and children).

## Easy to extend
* Irving has a comparatively simple development experience. If you know Express, Webpack, and React you should be able to understand the structure of Irving without too much effort.
* Adding your own components is a snap—just create your component and add it to Irving's [Component Mapping](Component-Mapping).
* With a [library of standardized components](https://github.com/alleyinteractive/irving/tree/production/components) following atomic design principals, you can write code quicker following our opinionated approaches. You can mix-and-match core components with your own,  or opt to have total control and ignore them entirely.

## WordPress Integration
Irving is designed to work with any backend that can provide data in a JSON format, but our [WordPress integration](WordPress-Integration) is currently the most robust and well-tested. We have a library of helpful [WordPress components](https://github.com/alleyinteractive/wp-components/) that easily hook into Irving's React equivalents, allowing you to focus on building out the WordPress functionality you need and let Irving worry about efficient rendering. Some of what we've built already:
* Images
* Social links and sharing
* [Form handling](Forms)
* [Persistent Audio Player](Persistent-Audio-Player)
* Flexible and extensible methods for adding elements to your document `<head />`
* Starters for various third-party integrations, including GTM, GA, Parse.ly, and Disqus
* WordPress previews
* Gutenberg Blocks

## Performance
As an isomorphically-rendered app, Irving is not only [SEO](Search-Engine-Optimization-Considerations) friendly but highly performant. Users will get a snappy, app-like experience navigating around a site built with Irving. In addition, Irving will allow you to create highly complex yet performant and engaging UI features, such as a [persistent audio player](Persistent-Audio-Player).

## Frequently Asked Questions
> Why use node and express instead of a React SPA rendered in WordPress (or your CMS of choice)?

Rendering a React application on top of the core WordPress templating system has limitations. By hosting a node application Irving has a lot more flexibility. One of the highlights being [isomorphic/server side rendering](Isomorphic-Rendering).

> Why not Next.js or Gatsby?

Next.js and Gatsby are well-built, well-supported, and easy-to-use tools, but can offer too many options and require too high a learning curve for someone who a) wants to integrate with their existing CMS and b) is more familiar working with said CMS and its associated technology stack.

There are projects where Next.js or Gatsby are amazing solutions, however we found that Irving offers another approach and is more suitable to some projects.

> Why aren't you using GraphQL?

GraphQL is a powerful tool for structuring (and caching) complex queries. However, it's not a tool that makes sense for Irving currently for a few reasons:
* Irving is intentionally ignorant of as much as possible. When querying your CMS it will not have any knowledge of what components it needs, meaning it won't know what data to ask for.
* GraphQL is another layer between you and your CMS and, as such, requires research, learning, hosting ($$$), and configuration.

That said, we're keeping a close eye on GraphQL (especially on the WordPress side) to determine if/when it's an appropriate technology for the Irving ecosystem.

> Why use WordPress with a node app that could easily interface with a more modern backend?

WordPress remains the most widely-used CMS on the internet for good reason: the editorial interface is unparalleled in its ease of use and familiarity, and the community is large and supportive. However, the WordPress theming system lacks some capabilities where Irving can shine, namely: performance, isomorphic rendering, and  complex/persistent web interactives.

Let's face it: one of the clunkiest parts of WordPress is its frontend. Many modern web technologies we use today for efficiently structuring and rendering markup are not easily available to us through PHP templating.

Irving allows us to swap out that clunkiness for the speed and usability of React with relative ease. Irving is, for all intents and purposes, the same WordPress you know and love, just with a shiny new coat of paint.

> Aren't you sacrificing one of the best parts of WordPress—its enormous library of plugins—by using an app like Irving?

Yes and no. Many plugins that require rendering of markup may be left behind with Irving. However, we've already worked on supporting some of the biggest plugins out there. In addition, Irving can interface with any plugin implementing a programmatic interface or an API endpoint.


> What are these WordPress components (`wp-components`) and why would I use them? I like the way I structure my WordPress templates just fine, thank you.

WP Components are an optional part of your Irving setup, but we think they will make your life a lot easier. There are several advantages you get from componentizing your WordPress theme:
* **Higher reusability:** Any components you build now can be reused elsewhere on the site or in future sites you build.
* **Higher encapsulation:** functionality you write for a component will be more isolated and therefore easier to find and modify without worrying you'll affect other areas of the site.
* **Separation of concerns:** similar to the distinction between `react` and `react-dom`, `wp-components` is only concerned with data — it doesn't care about what you do with it. This means you have the option to render your components as JSON for use with Irving or feed a component's data to a PHP template.
* **Modernization:** if for some reason you choose _not_ to use Irving, you can still get many of the optimizations React offers. For example, if you use wp-components in addition to modularized stylesheets, you can know exactly what will be rendered on any give page before the rendering actually happens, allowing you to efficiently create a critical stylesheet on-the-fly.

