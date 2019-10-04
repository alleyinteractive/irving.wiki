VIP Go's enterprise WordPress solutions serve some of the largest sites on the internet.

# Project Setup
Automattic engineers will setup two repos for you, a [WordPress repo](https://wpvip.com/documentation/vip-go/understanding-your-vip-go-codebase/), and an Irving repo. You can fork/push this repo to the Irving equivalent that they provide.

## Updating to use the VIP Go package
VIP has an [NPM package](https://www.npmjs.com/package/@automattic/vip-go) that offers some additional functionality that is required for Irving to work well with VIP's infrastructure. These will replace Irving's defaults.

### Modules
* server: a server that wraps your request handler or express app behind an easy to use interface
* logger: a ready to use logger for your node applications with Kibana integration out of the box
* newrelic: New Relic integration for applications on VIP Go

*Note: While this work is currently manual, Irving 1.0 will have detailed instructions on setting this up using configs.*


# Integrating a Build Process
https://wpvip.com/documentation/automated-build-and-deploy-on-vip-go/

## Setting Environment Variables

### With Travis CI

