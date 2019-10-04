VIP Go's enterprise WordPress solutions serve some of the largest sites on the internet. VIP Go has tenative support for Node applications. This documentation will walk you through setting up an Irving application for use on their platform. This can be summazied as,

* [Setup the code base](Deploying-on-VIP-Go#project-setup)
* Setup the build using [Travis CI](Deploying-on-VIP-Go#using-travis) or Circle CI (coming soon).
* [Coordinate setup with VIP](Deploying-on-VIP-Go#coordinating-with-vip)

# Project Setup
Automattic engineers will setup two repos for you, a [WordPress repo](https://wpvip.com/documentation/vip-go/understanding-your-vip-go-codebase/), and an Irving repo. You can fork/push this repo to the Irving equivalent that they provide.

### Updating to use the VIP Go package
VIP has an [NPM package](https://www.npmjs.com/package/@automattic/vip-go) that offers some additional functionality that is required for Irving to work well with VIP's infrastructure. These will replace Irving's defaults.

**Modules**
* server: a server that wraps your request handler or express app behind an easy to use interface
* logger: a ready to use logger for your node applications with Kibana integration out of the box
* newrelic: New Relic integration for applications on VIP Go

*Note: While this work is currently manual, Irving 1.0 will have detailed instructions on setting this up using configs.*

# Integrating a Build Process
WordPress supports an [automated build and deploy process](https://wpvip.com/documentation/automated-build-and-deploy-on-vip-go/) using Circle or Travis CI. For Irving applications, we follow a similar pattern, with some tweaks.

## Using Travis

### Update `package.json` to trigger build scripts
You'll want to modify your NPM scripts to conditionally run for VIP. You'll want to make the following changes to package.json

*Remove the default `preinstall`, `postinstall`, and `build` scripts.*
```
"scripts": {
    "build": "webpack --config config/webpack.config.js --mode production",
    "preinstall": "npx check-node-version --package",
    "postinstall": "npm run build",
},
```

*Add the following scripts*
_These will conditionally run the webpack build for VIP._
```
"scripts": {
    "//": "Escape build script when in VIP Go context (built during CI)",
    "build": "if [ -z $VIP_GO_APP_ID ]; then npm run webpack; else exit 0; fi",
    "webpack": "webpack --config config/webpack.config.js --mode production",
},
```

### Update .travis.yml build file
To trigger the build process, we create a .travis.yml file. This follows VIP's conventions with some tweaks for Irving.

*Note: This is an example file only, your milage may vary.*
```
language: node_js
node_js:
  - 10

# This "ignore" directive prevents Travis from processing branches with
# a -built suffix, thus avoiding endless loops.
if: branch =~ ^.*(?<!-built)$

branches:
  only:
    - /^travis-.*$/
    - master
    - develop
    - preprod

cache:
  directories:
    - node_modules

# Ensure npm major version matches from package.json
before_script:
  - export TRAVIS_REPO_OWNER=${TRAVIS_REPO_SLUG%/*}
  - npm i -g npm@$(jq -r '.engines.npm' package.json | egrep -oe "[0-9]+" | head -n1)
  - npm --version

script:
  - |
      if [ "$TRAVIS_BRANCH" == "staging" ]; then
        export API_ROOT_URL=https://content-preprod.domain.com/wp-json/irving/v1
        export ROOT_URL=https://staging.domain.com
      elif [ "$TRAVIS_BRANCH" == "develop" ]; then
        export API_ROOT_URL=https://content-develop.domain.com/wp-json/irving/v1
        export ROOT_URL=https://develop.domain.com
      elif [ "$TRAVIS_BRANCH" == "preview" ]; then
        export API_ROOT_URL=https://content-preview.domain.com/wp-json/irving/v1
        export ROOT_URL=https://preview.domain.com
      elif [ "$TRAVIS_BRANCH" == "master" ]; then
        export API_ROOT_URL=https://content.domain.com/wp-json/irving/v1
        export ROOT_URL=https://domain.com
      fi
  - echo "Exported API_ROOT_URL $API_ROOT_URL, ROOT_URL $ROOT_URL for branch $TRAVIS_BRANCH"
  - npm install
  - npm run build

# Run the build.
# This will only happen on merges, not on PRs.
after_script:
  - bash -e bin/after-script.sh

notifications:
  email: false
```

### Ensure bin/after-script.sh exists
This script runs after Travis has passed. It will commit your built assets to a `branch-built` equivalent. You will need to ask VIP to update the built branch from `master` to `master-built` (and similar for other branches).

```
#!/bin/bash

set -e

# Bail early if this is a pull request.
if [[ $TRAVIS_PULL_REQUEST != "false" ]]; then
	exit 0
fi

# Only run deploys on VIP environments.
if [[ $TRAVIS_REPO_OWNER != "wpcomvip" ]]; then
	exit 0
fi

# Bail early if the script steps did not execute successfully (if any of the build steps failed).
if [[ $TRAVIS_TEST_RESULT != "0" ]]; then
	exit 1
fi

echo "Deploying the built branch ..."

# Perform the deploy.
bash <(curl -s "https://raw.githubusercontent.com/Automattic/vip-go-build/master/deploy-travis-prepare.sh") &&
bash <(curl -s "https://raw.githubusercontent.com/Automattic/vip-go-build/master/deploy.sh")
```

## Using Circle CI
Coming soon.

# Coordinating with VIP
After you've done the above, you can open a ticket with VIP to finish the setup process. This will require them to 
* Ensure Travis or Circle is setup and running on the repo.
* Your application is deploying from the `-built` branch.