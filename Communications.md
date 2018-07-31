Using any of the principles explained in the [Navigation], you can find the controller of interest,
and either call one of its methods directly (when the type is known), or use a more generic and safe approach 
explained below.

Controller methods [send] and [post] are there to safely send data, which will be handled, if the controller
implements `onReceive(data, sender)`, or else nothing will happen.

```js
excellent.addController('recipient', function() {
 
    this.onReceive = function(data, sender) {
        // data = the data that was sent
        // sender = controller object that sent it
    
        // you can return a response here, if needed
    };
});
```

Example of sending data:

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

[send]:https://vitaly-t.github.io/excellent/EController.html#send
[post]:https://vitaly-t.github.io/excellent/EController.html#post
[Navigation]:https://github.com/vitaly-t/excellent/wiki/Navigation
