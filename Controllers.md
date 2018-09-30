Controller refers to a function or class that implements it, as it controls the bound DOM element.

Each controller uses a namespace that's isolated for each element.

## Lifespan

A controller's lifespan consists of four stages:

```js
excellent.addController('myController', function(ctrl) {

    /*
        STAGE-1: Construction
                 - you can modify the element, via this.node
                 - you can use services, via excellent.services
                 - you can set up all the event handlers that you need
    */

    this.onInit = function() {
    /*
        STAGE-2: Initialization:
                 - explicitly-bound controllers are ready to communicate
                 - can extend other controllers here                   
    */
    };

    this.onReady = function() {
    /*
        STAGE-3: Post-initialization:
                 - controllers created through extension are ready to communicate
    */
    };

    this.onDestroy = function() {
    /*
        STAGE-4: Destruction. Our element has been removed from the DOM,
                 time to release all associated resources, if needed.
    */
    };

});
```

The same when using an ES6 class as a controller:

```js
class MyController extends EController {
    // If you want to use a constructor in your controller class,
    // then it must follow this exact construction signature below,
    // or else there will be a construction-related error thrown:
    constructor(name, node) {
        super(name, node); // this must be the first call

        /*
            STAGE-1: Construction
                     - you can modify the element, via this.node
                     - you can use services, via excellent.services
                     - you can set up all the event handlers that you need
        */
    }

    onInit() {
        /*
            STAGE-2: Initialization:
                     - explicitly-bound controllers are ready to communicate
                     - can extend other controllers here                   
        */
    }

    onReady() {
        /*
            STAGE-3: Post-initialization:
                     - controllers created through extension are ready to communicate
        */
    }

    onDestroy() {
        /*
            STAGE-4: Destruction. Our element has been removed from the DOM,
                     time to release all associated resources, if needed.
        */
    }
});

excellent.addController('myController', MyController);
```

See the API:

* [addController]
* [onInit]
* [onReady]
* [onDestroy]

[onInit]:https://vitaly-t.github.io/excellent/EController.html#.event:onInit
[onReady]:https://vitaly-t.github.io/excellent/EController.html#.event:onReady
[onDestroy]:https://vitaly-t.github.io/excellent/EController.html#.event:onDestroy
[addController]:https://vitaly-t.github.io/excellent/ERoot.html#addController
