Debugging an app like Irving can sometimes seem complicated or opaque. This page is here to tell you it's probably simpler than you think. Below are some common problems you might encounter and how you might go about debugging them.

## Setting up debugging
Irving utilizes the [`debug` package](https://www.npmjs.com/package/debug) to allow us to log info on both the server and client side. This package categorizes its logs via namespaces that will be printed alongside your message in the console, giving you more context about where the log originated.

In addition, these namespaces can be used to filter your debug logs. By default, debug will not display any logs. This means you'll need to add an environmental variable containing all the namespaces you wish to debug.

We recommend including all debug logs initially, and modifying the list as bugs arise:
`DEBUG=irving:*`

If you want to drill down to specific namespaces, it might look something like this:
`DEBUG=irving:server:*,irving:components:*`

As you can see, namespaces can increase in specificity through the use of colons. More info on this can be found in the [package docs](https://www.npmjs.com/package/debug#usage).

## Common bugs
- **Something Has Gone Wrong**
  - This can be one of the more confusing and difficult-to-diagnose errors in Irving. It indicates a fatal error has occurred on the server side of the app, so the first place you should look is in your terminal to see what debug messages or errors have been logged there.
  - If nothing jumps out at you, there's a high likelihood you encountered an error somewhere in your CMS or backend application. Check the relevant API endpoint for the failed request (should appear in your terminal) and check for errors.