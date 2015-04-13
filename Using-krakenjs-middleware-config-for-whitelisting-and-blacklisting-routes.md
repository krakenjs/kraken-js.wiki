## Whitelisting

### All routes with same starting path

This pattern will require authentication for all routes namespaced under `/auth`.

Building from the kraken-js default of mounting routes from `/routes/index.js`:
* the `lib/auth` module ([see here](https://github.com/jasisk/middleware-patterns/blob/master/lib/auth.js)) will check authentication before the built-in router for all `/auth/*` routes.
* Any protected routes will be mounted via `/routes/auth.js` ([see here](https://github.com/jasisk/middleware-patterns/blob/master/routes/auth.js))

```js
{
  "middleware": {
    "auth": {
      "enabled": true,
      "priority": 119, // just before the built-in router
      "route": "/auth",
      "module": {
        "name": "path:./lib/auth",
        "arguments": [ "admin", "password" ]
      }
    },
    "auth-router": {
      "enabled": true,
      "priority": 121, // just after the build-in router
      "route": "/auth",
      "module": {
        "name": "express-enrouten",
        "arguments": [{ "index": "path:./routes/auth" }]
      }
    }
  }
}
```

Any routes defined under different namespaces will not require authentication per this configuration.

#### Try it yourself
Clone [middleware-patterns](https://github.com/jasisk/middleware-patterns) and run the [whitelist pattern](https://github.com/jasisk/middleware-patterns/blob/master/README.md#whitelist-pattern).