# What's Express.js?

Express is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications.

A lot of the Express features we use on Irving is Middlewares and the HTTP Server.

## Middlewares

We use Express middlewares to do some verifications before actually generating the APP.

Here is an example when generating an error:
```
// Default error handler
app.use((err, req, res, next) => {
  debug(err);

  if (res.headersSent) {
    return next(err);
  }

  return res.sendStatus(500);
});
```

## HTTP Server

Although you can start Express directly using `server.listen(PORT);`, Express comes with an `HTTP` module. Usually used to handle HTTPs and HTTP environments.

```
const http = require('http');

server = http.createServer(app);
```