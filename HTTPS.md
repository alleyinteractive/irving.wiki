In production HTTPS will typically be handled by the load balancer of the hosting environment.

# Local Development
If you would like HTTPS for local development set the following environment variables.
* `PROXY_URL`
* `HTTPS_KEY_PATH`
* `HTTPS_CERT_PATH`


`NODE_TLS_REJECT_UNAUTHORIZED`