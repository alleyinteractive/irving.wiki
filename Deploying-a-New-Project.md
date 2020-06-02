This document will guide you through the requirements of hosting an Irving application.

# Requirements
To deploy your Irving application, you'll need a host that meets the following criteria,
* Node 10+
* NPM 6+

# Deploying
Every host is different, but you'll want to deploy the application to your host's filesystem, ensure that your [environment variables](Environment-Variables) are set for both client-side and during the build, and run the [build script](NPM-Scripts).

Detailed Instructions for
* [AWS Lambda](Deploying-on-AWS-Lambda)
* [Google Cloud Functions](Deploying-on-Google-Cloud-Functions)
* [Heroku](Deploying-on-Heroku)
* [VIP Go](Deploying-on-VIP-Go)
* Docker (coming soon)

### Deploying to filesystem
This process will depend on your host, but first, you'll need to get your Irving Core project onto your host. This probably means cloning your repo to the proper location (AWS) or authorizing a connection via Github (Heroku).

### Setting Environment Variables
Similar to [setting up your local environment](Setting-up-a-New-Project-Locally#setting-up-environment-variables),  a `.env` is likely the easiest approach.

*Note: If you change your environment variables, you'll need to trigger a fresh build. This is because your bundled server-side application and the client-side hydrated application both need access to these values.*

### Build Application
Irving follows [Node best practices](https://docs.npmjs.com/cli/start.html) with `npm start` triggering a production build process.