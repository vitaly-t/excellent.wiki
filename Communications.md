```js
excellent.addController('myController', function(ctrl) {

    this.onInit = function() {
        // onInit: means all controllers have finished initialization,
        //         and are now ready to communicate with each other.

        // Send data to every child controller of this controller
        // that has controller name "recipient":
        ctrl.findControllers('recipient').forEach(function(r) {
            var response = r.send('Good Day!'); // sending data synchronously
        });

        // And to find all controllers in the document, you can use:
        // excellent.findControllers(ctrlName)
    };

});
```

[Navigation]:https://github.com/vitaly-t/excellent/wiki/Navigation
