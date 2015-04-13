* Defining a factory function that returns a router 

``` js
//in path/to/controller
var express = require('express');

module.exports = function() {
  var router = express.Router();

  // path in `require`s below will be relative to this file
  router.get('/login', require('./path/to/loginMiddleware'));
  router.post('/login', require('./path/to/loginPostMiddleware'));
  router.get('/some/other/route', require('./path/to/otherRouteMiddleware'));

  return router;
}

```

* Including the factory on your middleware config in `<env>.json`

``` js
{
    "middleware": {
        "envRouter" : {
            "enabled" : true,
            "priority": 100 /*your appropriate priority*/,
            "module": {
                "name": "path:./path/to/controller"
            }
        }
    }
}

```

If you'd like to quickly run an example yourself, clone [middleware-patterns](https://github.com/jasisk/middleware-patterns) and run the [subapp pattern](https://github.com/jasisk/middleware-patterns#subapp-pattern).