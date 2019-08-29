What is Server-Side Rendering (SSR)?

The formal answer to this question is a code that can run in the browser and also on the server.

On Irving, we use React as our UI framework. React is a well regarded framework and it is used to build client-side applications. By default, React components produce and manipulate the DOM in the browser as output.

However, it is also possible to render the same React components into HTML strings on the server, Node.js, send them directly to the browser, finally "hydrate" the static markup into a fully interactive app on the client.

A server-rendered React app can also be considered "isomorphic" or "universal", in the sense that the majority of your app's code runs on both the server and the client.

We use this on Irving to provide really fast apps. The first request of an Irving app goes first to a Node server, which does what we just described.

After that, the Express and React, together, handle the subsequent requests for resources, updating the DOM with new information fetched from the server.