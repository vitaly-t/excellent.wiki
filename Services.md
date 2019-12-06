A service is a singleton that shares its functionality with your app.

```js
(function (e) {
    'use strict';

    function myService(scope) {
        /*
         * this = scope;
         *
         * We initialize the service by declaring
         * all the methods it implements.
         */

        this.getMessage = function () {
            // can use other services here, via e.services

            return 'Hello World!';
        };
    }

    // Registering every service implemented here:
    e.addService('myService', myService);

})(excellent);
```

In an application that includes such service, controllers, modules, and other services can access it via `excellent.services.myService` at any point.

**Example**

```js
excellent.addController('myController', function(ctrl) {

    var srv = excellent.services.myService;

    var msg = srv.getMessage();

});
```

See also:

* [Modules]
* [Inheritance]
* [addService](https://vitaly-t.github.io/excellent/ERoot.html#addService)

[Modules]:https://github.com/vitaly-t/excellent/wiki/Modules
[Inheritance]:https://github.com/vitaly-t/excellent/wiki/Inheritance