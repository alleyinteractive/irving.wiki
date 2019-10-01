## Easy to get up and running
* Irving offloads as much as possible to what you know best: your CMS.
* Irving doesn't care about your routing—it passes a path back to your CMS so you can handle routing however you see fit.
* Irving is responsible for rendering components and not much else, meaning many of the peripheral packages that other frameworks require are not necessary.

## Easy to query and manage your app data.
* You build and query your data in the way you (or your CMS) sees fit. No need to learn or host a new query language or interface like GraphQL. Despite all the benefits of GraphQL, it can mean a significant cost in research and development overhead.
* Irving has an opinionated but simple API. You don't have to do the extensive research and work to decide on how your data should be structured—you only need three fields (name, config, and children).

## Easy to extend
* Irving has a comparatively simple development experience. If you know Express, Webpack, and React you should be able to understand the structure of Irving without too much effort.
* Adding your own components is a snap—just create your component and add it to Irving's internal mapping of API names to React Components.
* A library of standardized components meant to mimic atomic design. Easily reuse across projects, and the components library in Irving will continue to grow.

## WordPress Integration
Irving is designed to work with any backend that can provide data on a JSON format, but our WordPress integration is currently our most robust and well-tested.

### Performance

### Robust APIs
* Default components
* Form handling
* Persistent Audio Player

# Frequently Asked Questions
> Why use node and express instead of a React SPA rendered in WordPress (or your CMS of choice)?

Because we want server side rendering. [Docs](Isomorphic-Rendering)

> Tbd.

> Why not Next.js or Gatsby?
