This document will guide you through the requirements of hosting an Irving application

# Requirements
To deploy your Irving application, you'll need a host that meets the following criteria,
* Node 10+
* NPM 6+

# Deploying
In order to build your application, you must ensure that your environment variables are set for both client-side and during the build.

Irving follows [Node best practices](https://docs.npmjs.com/cli/start.html) with `npm start` triggering a production build process.

*Note: If you change your environment variables, you'll need to trigger a fresh build. This is because your bundled server-side application, and the client-side hydrated application both need access to these values.*