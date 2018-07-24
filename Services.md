A service simply shares its functionality within your app, or even across projects.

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

    // Registering every service implemented here:
    e.addService('myService', myService);

})(excellent);
```

Controllers and modules can access it via `excellent.services.myService`, at any point.

**Example**

```js
excellent.addController('myController', function() {

    var myService = excellent.services.myService;

    var msg = myService.getMessage();

});
```
