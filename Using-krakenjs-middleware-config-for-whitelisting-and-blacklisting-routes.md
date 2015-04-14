## Whitelisting

### Routes under a single namespace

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

## Blacklisting

The blacklist pattern relies on the way express builds its route-map, internally. Each route you define is converted to an equivalent RegExp by means of the [`path-to-regexp` module](https://github.com/pillarjs/path-to-regexp). We can exploit this fact to build a route with one or more negative lookaheads:

```js
"middleware": {
  "auth": {
    "priority": 119,
    "enabled": true,
    "route": "\/((?!$))((?!login))((?!logout))*", //run on every route EXCEPT /login and /logout
      "module": {
        "name": "path:./lib/auth"
      }
    },
```
### warning
If you use the blacklist pattern, verify the generated regex is what you want. You can generate the regex with [`path-to-regex@0.1.3`](https://github.com/pillarjs/path-to-regexp/tree/v0.1.3) and check it against a regex visualizer like [regulex](http://jex.im/regulex). **Don't forget about optional trailing slashes.**

### Try it yourself
Clone [middleware-patterns](https://github.com/jasisk/middleware-patterns) and run the [blacklist pattern](https://github.com/jasisk/middleware-patterns/blob/master/README.md#blacklist-pattern).


