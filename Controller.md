Controller refers to a function that implements it, as it controls the DOM element bound to it.

## Lifespan

A controller's lifespan consists of three stages:

```js
excellent.addController('myController', function(/* ctrl */) {

    // Stage 1: Initialization
    // We set up all the handlers that our controller needs.
    // And we can use 'excellent.services' here, if needed.

    // In case we need to receive data from other controllers:
    this.onReceive = function(data, sender) {
    };

    this.onInit = function() {
        // Stage 2: All controllers have finished their initialization,
        //          and now ready to communicate with each other.
    };

    this.onDestroy = function() {
        // Stage 3: Our element has been removed from the DOM,
        //          time to release all used resources.
    };

});
```