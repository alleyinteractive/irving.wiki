# What is Server-Side Rendering (SSR)?

The formal answer to this question is a code that can run in the browser and also on the server.

## How do we use that on Irving?

On Irving, we use React as our UI framework. React is a well-regarded framework and it is used to build client-side applications. By default, React components produce and manipulate the DOM in the browser as output.

However, it is also possible to render the same React components into HTML strings on the server, using Node.js for example, send them directly to the browser, finally "hydrate" the static markup into a fully interactive app and sending to the visitor.

That's why a server-rendered React app can also be considered "isomorphic" or "universal", in the sense that the majority of your app's code runs on both the server and the client.

We use this on Irving to provide really fast apps. The first request of an Irving app goes first to a Node.js server, which does what we just described.

After that, Express and React, together, handle the subsequent requests for resources, updating the DOM with new information fetched from the server.

## Why SSR?

There are several advantages to using SSR. Some of those are:

* Better SEO, as the search engine crawlers will directly see the fully rendered page.

* Faster time-to-content, especially on slow internet or slow devices. Server-rendered markup doesn't need to wait until all JavaScript has been downloaded and executed to be displayed, so your user will see a fully-rendered page sooner. This generally results in better user experience, and can be critical for applications where time-to-content is directly associated with conversion rate.

* A single code base for the UI with a common rendering lifecycle. No duplication of efforts or blurring of the lines. This reduces the UI development costs, lowers bug counts, and allows you to ship features faster.

* Did I say speed? So yes, another advantage is that it delivers an optimized page load by rendering the first page on the server.

* And many more.