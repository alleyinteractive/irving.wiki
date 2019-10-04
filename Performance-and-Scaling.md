# Understanding the Bundle
The size of the bundle is just part of the situation.

# Gotchas
Just as with any React-based application, there's a few issues to consider,

* Big bundle to download.
* Client's browser is going to matter.
* The markup you write + packages you rely on matter a lot for performance. bad package = bad performance. NPM is a double edged sword.

# Scaling
Scaling with Irving is similar to horizontal scaling for any Node application. We recommend a load balancer with caching that would distribute traffic amongst any number of node processes.

* A typical high traffic Irving application has ram requirements of less than 512mb.
* Typically you should run multiple node processes distributed behind a caching proxy (ex. Varnish).
	** Smaller environments could consider [PM2](http://pm2.keymetrics.io/) for running multiple node processes.
* Ensure that every node process shares a single caching instance (see [caching](Caching)).