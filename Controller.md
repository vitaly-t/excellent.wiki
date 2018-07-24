Controller refers to a function that implements it, as it controls the DOM element bound to it.

## Lifespan

A controller's lifespan consists of three stages:

```js
excellent.addController('myController', function(/* ctrl */) {

    // STAGE-1: Initialization

    // - We set up all the handlers that our controller needs;
    // - We can initialize controller inheritance here;
    // - We can modify the element already, via 'ctrl.node';
    // - We can use 'excellent.services' here, if needed.

    // In case we need to receive data from other controllers:
    this.onReceive = function(data, sender) {
    };

    this.onInit = function() {
        // STAGE-2: All controllers have finished their initialization,
        //          and are now ready to communicate with each other,
        //          i.e. only now you can use methods send and post.
    };

    this.onDestroy = function() {
        // STAGE-3: Our element has been removed from the DOM,
        //          time to release all associated resources.
    };

});
```