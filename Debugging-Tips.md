Debugging an App like Irving can sometimes seem complicated or opaque. This page is here to tell you it's probably simpler than you think. Below are some common problems you might encounter and how you might go about debugging them.

## Setting up debugging
Irving utilizes the [`debug` package](https://www.npmjs.com/package/debug) to allow us to log info on both the server and client side. This package categorizes its logs via namespaces that will be printed alongside your message in the console, giving you more context about where the log originated. 

In addition, these namespaces can be used to filter your debug logs. By default, debug will not display any logs. This means you'll need to add an environmental variable containing all the namespaces you wish to debug. We recommend including all of them locally, and modifying the list as bugs arise:

`DEBUG=render:*,server:*,services:*,components,sagas:*`

As you can see, namespaces can increase in specificity through the use of colons. More info on this can be found in the [package docs](https://www.npmjs.com/package/debug#usage)

## Common bugs
