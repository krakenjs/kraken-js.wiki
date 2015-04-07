* Defining a factory that returns a router 

``` js
//in path/to/app
var express = require('express');

module.exports = function() {
  var app = express();

  //setup anything app specific

   // view engine

   // view paths

   // routes

   app.get('/login', require('./path/to/loginMiddleware'));
   app.post('/login', require('./path/to/loginPostMiddleware'));
   app.get('/some/other/route', require('./path/to/otherRouteMiddleware'));

   return app;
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
                "name": "path:./path/to/app"
            }
        }
    }
}

```