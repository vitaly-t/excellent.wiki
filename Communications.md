```js
excellent.addController('myController', function(ctrl) {

    this.onInit = function() {
        // onInit: means all controllers have finished initialization,
        //         and are now ready to communicate with each other.

        // Find every controller with name "recipient" and call its method "myMethod":
        ctrl.find('recipient').forEach(function(c) {
            c.myMethod();
        });

        // And to find all controllers in the document, you can use:
        // excellent.find(ctrlName)
    };

});
```

For various methods of searching for controllers, see [Navigation].

[Navigation]:https://github.com/vitaly-t/excellent/wiki/Navigation
