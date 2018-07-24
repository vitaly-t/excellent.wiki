A service implements a set of reusable functions:

```js
(function (e) {
    'use strict';

    function myService(/* self */) {
       // this = self;

        this.getMessage = function () {
            // can use other services here, via e.services

            return 'Hello World!';
        };
    }

    e.addService('myService', myService); // registering the service

})(excellent);
```

All controllers and modules can use services via `excellent.services`, at any point of their lifespan.

**example**

```js
excellent.addController('myController', function() {

    var myService = excellent.services.myService;

    var msg = myService.getMessage();

});
```
