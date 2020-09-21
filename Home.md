Please refer to http://storybook.irvingjs.com/ for all documentation.

This wiki is in the process of be deprecated.


--------------------

# What is Irving Core?
Irving Core is a [React](https://reactjs.org) based, [isomorphically rendered](Isomorphic-Rendering), headless frontend application to be used with a content management system (CMS). Irving allows quick and easy development of headless/decoupled websites.

In order to support development and production, there are a number of Irving packages, design/development patterns, and libraries that work together to create a powerful ecosystem of development tools.

### Elevator Pitch
Irving takes a JSON string of components and hydrates React components. The frontend application makes a request to the API passing along the route details, which keeps the business logic in the backend/CMS layer. This allows for lightweight rendering and output without sacrificing any SPA functionality or foregoing and of React's advantages.

# WordPress Support
As one of the largest and most robust CMS solutions available, we've developed a collection of components, libraries, utilities, and development patterns that make using WordPress and Irving a no-brainer.

* [WP Irving](https://github.com/alleyinteractive/wp-irving) - Install this WordPress plugin to use WordPress as your API provider.
* [WP Components](https://github.com/alleyinteractive/wp-components) - A robust collection of opinionated components to make developing your site quick and easy.

# Begin Exploring Irving
1. [Why Irving?](Why-use-Irving%3F) - Pros/Cons of Irving, and frequently asked questions.
1. [Packages](Packages) - NPM packages available for you to install and extend Irving's functionality.
1. [Getting started with a new project](Setting-up-a-New-Project-Locally)
1. [Deploying a production project](Deploying-a-New-Project)

### Getting Technical
1. [Request Lifecycle](The-Irving-Request-Lifecycle)
1. [Code Structure](Understanding-Irving's-Code-Structure)
1. Irving APIs
	1. [Components API](Components-API) -This is the primary API used to render Irving components.
	1. [Data API](Data-API) - API used for the [async data loader](Async-Data-Loading).
	1. [Form API](Form-API) - This API is used for [form handling](Forms).
1. [Isomorphic Rendering](Isomorphic-Rendering)

### WordPress Support
We have a robust [WordPress integration](WordPress-Integration) for Irving.