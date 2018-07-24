A service implements a set of reusable functions:

```js
(function (e) {
    'use strict';

    function myService(/* self */) {
       // this = self;

        this.getMessage = function () {
            return 'Hello World!';
        };
    }

    e.addService('myService', myService); // registering the service

})(excellent);
```